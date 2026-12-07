---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [Makefile, pyproject.toml, tests/unit/conftest.py, tests/integration/conftest.py, .github/workflows/ci.yml, .githooks/pre-commit]
symbols: [_isolate_octop_env, pytest_collection_modifyitems, find_chrome, make_all]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md]
---

# 构建启动与单测验证手册

运行要求 Python >= 3.11、推荐 `uv`；`make all` 是 ship bar（format + lint + typecheck + test），由 `.githooks/pre-commit` 强制，CI 在 3.11/3.12 矩阵执行 lint/typecheck/test。

## 1. 环境前置与可执行命令速查

| 动作 | 精确命令 | 配置来源 | 备注 |
|---|---|---|---|
| 安装开发依赖 | `make install`（`uv sync --extra dev` 或 `pip install -e ".[dev]"`） | `Makefile:156-163` | dev extras 见 `pyproject.toml:33-42` |
| 启用提交门禁 | `make install-hooks` → `git config core.hooksPath .githooks` | `Makefile:148-154` | `.githooks/pre-commit:23-24` 执行 `make all` |
| 启动 CLI | `octop-browser <command>` 或 `make run` | `pyproject.toml:49-50`、`Makefile:110-112` | 入口 `octop_browser.cli:main` |
| 启动 MCP | `make mcp`（`python -m octop_browser.mcp_server`） | `Makefile:114-116` | `MCP_PORT` 置位切 SSE |
| 全量格式化与检查 | `make all` | `Makefile:120-121` | format → lint → typecheck → test |
| lint / typecheck | `make lint` / `make typecheck` | `Makefile:123-139` | ruff `line-length=88`；mypy `strict` |
| 全量测试 | `make test`（`pytest --cov=octop_browser --cov-report=term-missing`） | `Makefile:141-144` | `asyncio_mode="auto"`、`testpaths=["tests"]` |
| 单文件/单用例 | `uv run pytest tests/unit/test_mode.py -q` | `pyproject.toml:78-83` | 见第 2 节映射 |
| 构建产物 | `make build`（`uv build --out-dir dist .`） | `Makefile:64-77` | wheel + sdist，wheel 仅含 `src/octop_browser` |
| 清理 | `make clean` | `Makefile:170-180` | 删 dist、缓存、`.coverage` |

`pyproject.toml:55-62` 定义 ruff `select = ["E","F","I","N","W"]` 与按文件忽略 E501 的 8 个文件；`pyproject.toml:73-83` 定义 mypy `strict`、`python_version=3.11`、`files=["src/octop_browser"]` 与 pytest `markers = ["integration"]`。CI 在 `make install` 后先 `sudo apt-get install -y chromium-browser` 再 lint/typecheck/test（`.github/workflows/ci.yml:31-44`）。

## 2. 源码模块 → 必跑回归测试映射表

| 被修改的源码 | 必跑测试文件 | 覆盖契约点 | 精确命令 |
|---|---|---|---|
| `src/octop_browser/tool_interface.py` | `tests/unit/test_tool_interface.py` | 20 个动作分发、断连重试、`close_session` | `uv run pytest tests/unit/test_tool_interface.py -q` |
| `src/octop_browser/cli.py` | `tests/unit/test_cli.py` | 命令别名、参数转换、退出码 | `uv run pytest tests/unit/test_cli.py -q` |
| `src/octop_browser/mcp_server.py` | `tests/unit/test_mcp_server.py` | 25 个工具与 `call_tool` 分支 | `uv run pytest tests/unit/test_mcp_server.py -q` |
| `src/octop_browser/settings.py` / `mode.py` | `tests/unit/test_settings.py`、`tests/unit/test_mode.py` | 环境变量覆盖优先级、三态模式 | `uv run pytest tests/unit/test_settings.py tests/unit/test_mode.py -q` |
| `src/octop_browser/cdp/launcher.py` / `launch_prep.py` | `tests/unit/test_launcher.py`、`tests/unit/test_launch_prep.py` | 端口探测、标志拼装、锁清理与目录迁移 | `uv run pytest tests/unit/test_launcher.py tests/unit/test_launch_prep.py -q` |
| `src/octop_browser/dom/builder.py` / `dom/refs.py` | `tests/unit/test_dom_builder.py`、`tests/unit/test_refs.py` | 四档 DOM 输出、ref 生成与失效 | `uv run pytest tests/unit/test_dom_builder.py tests/unit/test_refs.py -q` |
| `src/octop_browser/actions/*` | `tests/unit/test_capture.py`、`test_navigate_actions.py` | 截图字典、导航失效 ref | `uv run pytest tests/unit/test_capture.py tests/unit/test_navigate_actions.py -q` |
| `src/octop_browser/record/semantic.py` | `tests/unit/test_record_replay_semantic.py` | 事件白名单、变量推断、期望合并 | `uv run pytest tests/unit/test_record_replay_semantic.py -q` |
| `src/octop_browser/record/replay.py` | `tests/unit/test_record_replay_replay_runner.py` | 步骤执行、验证与失败产物 | `uv run pytest tests/unit/test_record_replay_replay_runner.py -q` |
| `src/octop_browser/record/store.py` / `skill_generator.py` | `tests/unit/test_record_replay_store_skill.py` | 原子写、技能模板 | `uv run pytest tests/unit/test_record_replay_store_skill.py -q` |
| `src/octop_browser/record/daemon.py` / `idle.py` | `tests/unit/test_record_daemon_client.py`、`test_idle.py` | socket 包络、空闲回收 | `uv run pytest tests/unit/test_record_daemon_client.py tests/unit/test_idle.py -q` |
| `src/octop_browser/install.py` / `linux_deps.py` / `playwright_download.py` | `tests/unit/test_install.py`、`test_linux_deps.py`、`test_playwright_download.py` | 安装管线、包管理器、CDN 竞速 | `uv run pytest tests/unit/test_install.py tests/unit/test_linux_deps.py tests/unit/test_playwright_download.py -q` |
| `src/octop_browser/session.py` / `hooks.py` | `tests/integration/test_session.py`、`tests/unit/test_hooks.py` | 真实浏览器会话与钩子 | `uv run pytest tests/integration/test_session.py -v` |
| 录制回放端到端 | `tests/integration/test_record_replay_e2e.py` | 录制→步骤→回放闭环 | `uv run pytest tests/integration/test_record_replay_e2e.py -v` |

## 3. 测试环境隔离与 Mock 规范

1. **环境变量隔离**：`tests/unit/conftest.py:23-35` 的 autouse fixture 删除所有 `BROWSER_USE_` 前缀变量，再用 `OctopSettings()` 的字段逐一 `monkeypatch.setattr` 重置模块级 `settings` 单例；作用域仅 `tests/unit`。
2. **集成测试自动跳过**：`tests/integration/conftest.py:6-12` 的 `pytest_collection_modifyitems` 在 `find_chrome()` 返回 None 时给路径含 `integration` 的用例打 skip 标记，因此无 Chrome 的机器 `make test` 仍绿。
3. **注入式隔离**：`BrowserSession.create(settings=..., profile_manager=...)`（`src/octop_browser/session.py:205-206`）与 `RecordController(store=..., settings=..., profile_manager=...)`（`src/octop_browser/record/recorder.py:305-329`）是标准 Mock 注入点；`scripts/record_replay_smoke.py:142` 另用独立 `cdp_port_start` 与 `TemporaryDirectory`。
4. **提交禁令**：不提交测试生成的临时数据库、日志、向量快照或会话记录；`make clean` 清理 `.coverage`、`htmlcov` 与缓存目录。

## 4. 门禁与发布链对账

| 门禁 | 触发条件 | 执行命令 | 证据 |
|---|---|---|---|
| 本地提交钩子 | `.githooks/pre-commit` 启用后每次提交 | `make all` | `.githooks/pre-commit:23-24` |
| CI 质量矩阵 | `pull_request` 且非同步分支 | `make install` → lint → typecheck → test | `.github/workflows/ci.yml:18-44` |
| 发布构建 | `v*` 标签或 dispatch | `make test` → `make build` → PyPI | `.github/workflows/release.yml:22-55` |
| CodeQL | push/PR 到 main 及周一定时 | `github/codeql-action` | `.github/workflows/codeql.yml:3-20` |

`make all` 的 `format` 会改写文件，钩子随后用 `git add --` 重新暂存已改写的已暂存路径（`.githooks/pre-commit:16-38`）；紧急绕过方式为 `SKIP_PRECOMMIT=1`。

完整命令与门禁要求见 [`../architecture/api-service.md`](../architecture/api-service.md) 的共变清单；排障入口见 [`runbook-and-observability.md`](runbook-and-observability.md)。
