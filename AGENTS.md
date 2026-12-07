# CODEBUDDY.md

This file provides guidance to CodeBuddy Code when working with code in this repository.

## Commands

All targets run through `uv` and the Makefile:

```bash
make all       # ship bar: format + lint + typecheck + test — what pre-commit runs
make format    # ruff check --fix + ruff format on src/ tests/ (rewrites files)
make lint      # ruff check + ruff format --check on src/ tests/
make typecheck # mypy strict on src/
make test      # full suite with coverage (uv run pytest --cov=octop_browser)
make build     # uv build → wheel + sdist
make mcp       # launch the MCP stdio server (python -m octop_browser.mcp_server)
make publish   # local uv publish (prefer /publish skill + Actions; do not use for public releases)
make clean     # remove dist/, .coverage, .mypy_cache/, .ruff_cache/
```

**Git hooks (required before committing):** run **`make install-hooks`** once per clone. It sets `core.hooksPath=.githooks`, so every `git commit` first runs **`make all`** (`format` rewrites files, then lint / typecheck / test). Staged files rewritten by `format` are re-added automatically, so the commit contains the formatted content. This replaces the `pre-commit install` route — `core.hooksPath` overrides `.git/hooks/`, and `make all` is a superset of `.pre-commit-config.yaml` (ruff + ruff-format + mypy, plus tests). Bypass only in emergencies: `SKIP_PRECOMMIT=1 git commit …` or `git commit --no-verify`; never skip hooks to land a red suite.

Useful narrower invocations:

```bash
# Unit tests only — no Chrome required
uv run pytest tests/unit/ -q

# A single test file or test
uv run pytest tests/unit/test_mode.py -q
uv run pytest tests/unit/test_settings.py::test_env_override_browser_mode -q

# Integration tests — auto-skipped when Chrome/Chromium is not on the host
uv run pytest tests/integration/ -v

# Type-check or lint just one path
uv run mypy src/octop_browser/session.py
uv run ruff check src/octop_browser/cdp/

# Install dev extras + enable the commit gate
uv sync --extra dev
make install-hooks
```

`pytest-asyncio` runs in `asyncio_mode = "auto"` (set in `pyproject.toml`) — async test functions need no decorator. `tests/integration/conftest.py` skips the whole integration suite when `find_chrome()` returns None, so unit work on machines without Chrome stays green.

## Architecture

This package wraps Chrome over **pure CDP** (WebSocket, no Playwright) and exposes it three ways: an async Python API, a stateless `browser_tool()` for AI frameworks, and an MCP server. Understanding the call chain matters when changing anything in the launch / connect / DOM path.

### Layered call chain

```
browser_tool()  ──► BrowserSession ──► _InternalCDPSession ──► CDPClient (websockets) ──► Chrome
mcp_server.py   ──┘                          │
                                             └─► launcher.launch_or_attach + get_page_ws_url
```

- `tool_interface.browser_tool(action, profile=..., mode=...)` — stateless dispatch keyed by `profile`. Maintains a `_registry: dict[str, BrowserSession]`; first call per profile creates a session, subsequent calls reuse it. Action names map directly to `BrowserSession` methods via `getattr`.
- `session.BrowserSession` — public async API. Mixes in `HooksMixin` (events: `before_action`, `after_action`, `action_error`; `page_navigated` is reserved and never fired) and accumulates running totals in `metrics_summary()`.
- `session._InternalCDPSession` — owns one `CDPClient` + one `RefCache` per page. Honors `cfg.cdp_ws_url`: if set, **bypasses the launcher entirely** and connects directly to the given WebSocket (used for remote/Docker Chrome).
- `cdp.client.CDPClient` — minimal CDP framing over `websockets.asyncio.client`. `send(method, params)` returns the result; `enable_domain()` enables `Page` / `DOM` / `Runtime` / `Input` after connect.
- `cdp.launcher` — `find_chrome()`, `launch_or_attach()` (re-attach if port is already serving CDP), `_get_ws_url()` polls `http://{cdp_host}:{port}/json/version`, `get_page_ws_url()` picks the first `type==page` target. All HTTP probes go through `aiohttp` and **always read `cdp_host` from settings** — never hardcode `localhost`.

### Configuration: OctopSettings (single source of truth)

`settings.OctopSettings` is a `dataclass` whose every field uses `field(default_factory=lambda: _env_*(...))`. This means **each instantiation re-reads env vars**, which is what `monkeypatch.setenv` in tests relies on. The module-level `settings` singleton (read at import time) is the default everywhere; tests should construct a fresh `OctopSettings()` rather than mutating it.

Env vars (all optional):

| Variable | Default | Used in |
|---|---|---|
| `BROWSER_USE_PROFILES_DIR` | `~/.octop-browser/profiles` | `ProfileManager.__init__` |
| `BROWSER_USE_CDP_HOST` | `localhost` | `launcher._get_ws_url`, `_port_in_use`, `get_page_ws_url`, `session.list_tabs`; also drives `--remote-debugging-address` when non-loopback |
| `BROWSER_USE_CDP_PORT_START` | `9222` | `ProfileManager` port assignment |
| `BROWSER_USE_MODE` | `auto` | resolved via `mode.resolve_headless()` |
| `BROWSER_USE_CHROME_BIN` | auto-detect | `launcher.find_chrome` (checked before path search) |
| `BROWSER_USE_CDP_TIMEOUT` | `30.0` | `CDPClient` send timeout |
| `BROWSER_USE_LAUNCH_RETRIES` / `BROWSER_USE_LAUNCH_DELAY` | `20` / `0.25` | launcher polling |
| `BROWSER_USE_CDP_WS_URL` | — | `_InternalCDPSession.connect` direct-connect path |
| `BROWSER_USE_IDLE_TIMEOUT_MINUTES` | `0` | local profile idle reaper; real CDP commands refresh the deadline |

The MCP server has no per-tool `inputSchema` field for these — they are passed via the standard `mcpServers.<name>.env` block in client config. Do not add them to the tool schema.

### Browser mode resolution (octop_browser/mode.py)

Three modes — `auto` / `headed` / `headless`. Resolution priority in `BrowserSession.create()`:

1. Explicit `headless=True/False` argument (legacy escape hatch, wins outright)
2. Explicit `mode=` argument
3. `cfg.browser_mode` (from `OctopSettings`, which reads `BROWSER_USE_MODE`)

`auto` calls `has_desktop_environment()`: True on macOS/Windows always; on Linux requires `$DISPLAY` or `$WAYLAND_DISPLAY`. The result is fed to `resolve_headless()`. `_build_flags` only appends `--headless=new` when the resolved bool is True.

### DOM output: 4 levels and the ref system

- `dom.builder.DOMBuilder` produces `minimal` (~50 tok) / `interactive` (~200–500 tok) / `full` (~1000–3000 tok) / `structured` (JSON) views from a CDP `DOM.getDocument` snapshot.
- `dom.refs.RefCache` issues stable refs like `btn_2`, `inp_search` mapping `ref → CDP nodeId`. **Refs are invalidated on navigation** — `nav_actions.navigate` / `go_back` / `go_forward` / `reload` clear the cache. Any new navigation-class action MUST do the same or you'll hand the agent stale node IDs.
- Token estimate is `len(content) // 4` — keep this when adding new actions that build text content.

### Profiles and login persistence

`profile.ProfileManager` allocates one `Chrome --user-data-dir` per profile name under `cfg.profiles_dir`, with `cdp_port = cfg.cdp_port_start + index`. This is the entire login-persistence story: same profile name → same data dir → cookies and storage reused. Don't add ad-hoc paths for cookies/auth — go through `Profile`.

### Hooks and metrics

`HooksMixin` is what `BrowserSession` mixes in. Every action goes:

```
_fire("before_action", {...}) → action body → _record(result)
                                                  └─► _fire("after_action", metrics)  (or "action_error")
```

`ActionMetrics` (`models.py`) carries `duration_ms`, `dom_nodes_scanned`, `estimated_tokens`, `screenshot_size_kb`. `BrowserSession.metrics_summary()` aggregates totals across the session.

### Skill files (Claude Code / agent-facing)

Live at `skills/octop-browser/SKILL.md` (English) and `skills/octop-browser-zh/SKILL.md` (Chinese). They use the standard YAML-frontmatter format (`name`, `description`, `allowed-tools`) and are designed to be `cp -r`'d into other agent projects. Keep these in sync when the public surface (env vars, modes, action list) changes.

## Project conventions

- **Commit gate**: `make install-hooks` once per clone; `make all` must be green before every commit (the hook enforces it). See [Commands](#commands).
- **Docs language**: README is bilingual (`README.md` canonical English + `README_CN.md`); `CHANGELOG.md` and `CONTRIBUTING.md` are Chinese-only by deliberate choice.
- **ruff**: `line-length = 88`, lint selects `E F I N W`. Do not raise the line length to dodge wraps.
- **mypy**: `strict = true`, `python_version = "3.11"`. New code must type-check under strict mode; reach for `from __future__ import annotations` (already used everywhere) before adding `# type: ignore`.
- **No Playwright, no Selenium**: the dependency story is just `websockets`, `aiohttp`, `pydantic`, `mcp`. Don't add browser drivers.
- **`localhost` is never hardcoded** — always go through `cfg.cdp_host`. A dedicated regression hazard if you forget.
- **Repository URL** in docs is `https://github.com/TencentCloud/octop-browser.git`.

## Branching & release

Follow Octop-style flow documented in `CONTRIBUTING.md`:

```
feature/* ──PR──► develop ──► release/x.y.z ──PR──► main ──tag v*──► publish
```

Agent publish: `.cursor/skills/publish` (`/publish <version>`). Never push directly to `main`/`develop`.



<!-- wally-init:entry:start -->
## 先判断是否属于开发任务

- **必须走 SOP**：实现功能、修复缺陷、重构、性能优化，以及改变程序行为的接口、配置、脚本、Agent 规则/Skill 修改（含配套方案与文档）。
- **直接处理（不建 SOP）**：问题咨询、原理解释、只读分析/独立审阅、状态查询、纯文档措辞整理，以及暂存/提交已有改动（仍须遵守既有任务的门禁与授权）。
- 是否走 SOP 取决于工作性质，不取决于问句形式或改动行数；咨询转为开发修改时再进入 SOP。

## 开发任务启动检查

确认属于开发任务后，在探索方案或编辑业务文件前：
1. 读取 `.wally/core/entry.md` 并运行 `python3 .wally/scripts/sop_context.py` 按当前分支定位任务（无任务时在非默认分支直接建任务，在 `main`/`master`/`HEAD` 自动 `git checkout -b <新分支>` 后运行 `create_task.py` 并进入 `01 Clarify`）。
2. 首次工作说明报告：实际分支、任务目录、当前阶段与下一步。
3. **按阶段自包含加载**：启动/恢复时读一次 `.wally/core/`；进入第 N 步后只读 `.wally/stages/0N-<stage>/` 下的 `README.md`、非空 `standard.md`、用户自定义 `*.md` 与 `skills/`，无需跨阶段串读。压缩上下文、切分支或委派子 Agent 后重新定位。

## 六阶段闭环

- 01 Clarify: 澄清需求与验收条件，记录当前阶段和下一步。
- 02 Plan: 制定方案与实施计划，写明设计依据。
- 03 Implement: 编码实现，并在验证后做知识回写。
- 04 Build: 构建产物并准备部署。
- 05 IT: 做集成测试与验收验证，再进入评审。
- 06 Commit: 审查证据后提交，并报告当前阶段与下一步。
- 知识回写: 把已验证结论更新到 `.wally/docs/INDEX.md`，完成知识沉淀。
- 阶段裁剪: 仅当 Build 或 IT 的 command 与 guide 都为空且 readiness 不是 pending 时才允许跳过；跳过原因必须写入 Review，不得把跳过当成通过。
- 上下文恢复: 压缩上下文、切分支或委派后，重新读取 `.wally/core/entry.md` 按当前阶段续接。

### 阶段依赖速查

> 启动或恢复 SOP 时读一次 `.wally/core/`；进入任一阶段后，只加载该阶段目录（`.wally/stages/0N-xxx/` 下的非空规则与专属 `skills/`）及对应检查点。

| 阶段 | 阶段目录（默认规则 + 项目规范 + 专属 Skill） | 工具 / 检查点 |
|---|---|---|
| 01 Clarify | `.wally/stages/01-clarify/` | `sop_context.py`、`create_task.py`、`date` |
| 02 Plan | `.wally/stages/02-plan/` | `.wally/docs/INDEX.md`、`date` |
| 03 Implement | `.wally/stages/03-implement/` | `sop_context.py --checkpoint implement`、UT/覆盖率 |
| 04 Build | `.wally/stages/04-build/` | `sop_context.py --checkpoint build`、`config.json`（可选 `wally-open-cli`） |
| 05 IT | `.wally/stages/05-it/` | `sop_context.py --checkpoint it`、`config.json`（可选 `wally-open-cli`） |
| 06 Commit | `.wally/stages/06-commit/` | `token_report.py`、`git`、`date` |

- 开始 Implement / Build / IT 前若仓库存在 `.wally/scripts/sop_context.py` 则运行对应 `--checkpoint`；仅当脚本实际返回退出码 `3` 时等待用户确认，在回复正文原样展示原因与脚本输出的 12 位十六进制口令 `CONFIRM SOP <12位hex>` 并等待用户明确回复（不得自行确认、修改 `.wally/local/sop-confirmations.json`，**无脚本或未返回退出码 `3` 时严禁自行编造如 `CONFIRM SOP 3` 的口令**）。
- Build / IT 仅在 `.wally/config.json` 中对应 `command` 与 `guide` 均为空且非 `readiness: pending` 时自动 `SKIPPED`。用户明确允许跳过已配置但受阻的 Build / IT 时，改为 `[SKIPPED: user authorized; not verified]`，不得继续标 BLOCKED，也不得写成未配置。跳过不等于通过，必须在 Review 中披露。

## 客户端目录软链

受管客户端配置位于 `.wally/.{codex,cursor,codebuddy,claude,windsurf,github,agent}`；若仓库根缺少当前客户端目录，创建指向 `.wally/.<client>` 的相对软链（Copilot 仅软链缺失文件），不覆盖已有用户文件。Hook 仅对已识别业务编辑触发 SOP 确认，普通 Shell/Git 不拦截；已有客户端权限与用户授权边界继续生效。
<!-- wally-init:entry:end -->
