---
kind: component
scope: cli
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/install.py, scripts/record_replay_smoke.py]
symbols: [_build_parser, _ACTION_ALIAS, _action_kwargs, _format_result, _run_action, _run_record, _run_replay, main]
upstream: [INDEX.md, contracts/api/cli-commands.md]
downstream: [architecture/api-service.md, architecture/record-engine.md]
---

# CLI 交互组件（argparse 命令树）

`src/octop_browser/cli.py:96` 的 `_build_parser` 定义 `octop-browser` 全部子命令；`main`（`src/octop_browser/cli.py:631`）负责 `logging.basicConfig` 后按 `args.command` 三路分发，动作类命令统一收敛到 `browser_tool`，不自建 CDP 连接。

## 1. 命令分发表与退出码契约

| 命令组 | 构造位置 | 分发函数 | 成功/失败判定 | 输出形态 |
|---|---|---|---|---|
| 浏览器动作（含 `open`、`close-session`） | `src/octop_browser/cli.py:141-318` | `_run_action`（`:514`） | `ToolResult.success` → `0` / `1`（`:534`） | 文本或 `--json` 全量 `ToolResult` |
| `install-browser` | `src/octop_browser/cli.py:125-138` | `main`（`:637`） | `ensure_chromium` 布尔值 | 已装时打印二进制路径 |
| `record` 二级子命令（10 个） | `src/octop_browser/cli.py:320-388` | `_run_record`（`:537`） | `data["ok"]`（`:607`） | `json.dumps(..., indent=2/None)` |
| `replay run` | `src/octop_browser/cli.py:391-402` | `_run_replay`（`:610`） | `data["status"] == "passed"`（`:623`） | JSON 报告字典 |

`_ACTION_ALIAS`（`src/octop_browser/cli.py:413-423`）把连字符命令名映射为下划线动作名；`open` 命令在 `_run_action`（`:520-521`）被强制改写为 `list_tabs`，并借 `urls=` 让 `browser_tool` 在会话创建期打开多标签。`_action_kwargs`（`:426-499`）只把真实解析到的参数塞进 `kwargs`，未设置的选项不传，避免 `TypeError` 误判为非法参数。

## 2. 参数共享与模式开关

- `_add_common_args`（`src/octop_browser/cli.py:55-68`）给每个动作挂 `--profile`（默认 `default`）与 `--json`（`dest="as_json"`）。
- `_add_mode_args`（`:70-94`）是互斥组 `--headed` / `--headless` / `--auto`，仅在某 profile 首次创建会话时生效（`:517` 传给 `browser_tool(mode=...)`）。
- `_format_result`（`:502-511`）在 `--json` 时输出 `result.model_dump(mode="json")`；非 JSON 且失败时输出 `ERROR: ...` 并写入 stderr（`:532`），成功时 `content` 为字符串直出、其余 `json.dumps`。
- `record start --duration > 0` 走进程内 `RecordController.start_in_process` 后 `asyncio.sleep(args.duration)` 再 `session.stop(generate_steps=True)`（`src/octop_browser/cli.py:557-571`），不经过守护进程；`--duration` 为 0 才 `ensure_daemon()` + `send_request({"command": "start", ...})`。

## 3. 相关边界与脚本

`install-browser` 幂等性来自 `src/octop_browser/install.py:94` 的 `chromium_executable()`：命中即打印路径并 `return 0`（`src/octop_browser/cli.py:637-643`），否则调用 `ensure_chromium(quiet=args.quiet)`；完整安装管线详见 [`../business/chromium-install-flow.md`](../business/chromium-install-flow.md)。`scripts/record_replay_smoke.py:142` 以 `BROWSER_USE_CDP_PORT_START`（默认 `19550`）隔离冒烟脚本的调试端口，是 CLI 之外唯一带 `argparse` 的独立可执行脚本，用 `TemporaryDirectory` 与自定义 `OctopSettings` 避免污染用户状态目录。

## 4. 共变耦合与修改清单（Co-Change Playbook）

1. 新增动作命令：在 `_build_parser` 注册 → 检查是否需要 `_ACTION_ALIAS` → 在 `_action_kwargs` 增加参数转换 → 确认 `_KNOWN_ACTIONS`（[`api-service.md`](api-service.md)）已登记该动作。
2. 新增 `record` / `replay` 子命令：`_run_record` / `_run_replay` 分支、`_TOOLS` 的 MCP 同名工具、[`../contracts/api/cli-commands.md`](../contracts/api/cli-commands.md) 三处同步。
3. 修改输出包络必须回归 `tests/unit/test_cli.py`；命令名与 `--profile` 语义变化还需同步 `skills/octop-browser/SKILL.md` 与 `README.md` 的 CLI 参考章节。
4. 必跑命令：`uv run pytest tests/unit/test_cli.py -q`，详见 [`../operations/dev-and-test.md`](../operations/dev-and-test.md)。
