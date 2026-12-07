---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [src/octop_browser/mcp_server.py, src/octop_browser/cli.py, src/octop_browser/tool_interface.py, src/octop_browser/__init__.py]
symbols: [list_tools, call_tool, _TOOLS, _ACTION_MAP, main, _build_parser, _KNOWN_ACTIONS, browser_tool, __all__]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 入向接口契约全集（MCP / CLI / Python SDK）

本仓对外暴露三类入向接口：MCP stdio/SSE 的 25 个 Tool、argparse CLI 的 35 个命令（含二级子命令）、Python 包的 12 个公共导出与 20 个 `browser_tool` 动作。无 HTTP REST 路由、无 gRPC、无 RPC Action 注册；因接口总数超过 20，逐项参数字典拆至 [`api/mcp-tools.md`](api/mcp-tools.md)、[`api/cli-commands.md`](api/cli-commands.md)、[`api/python-api.md`](api/python-api.md)。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点 |
|---|---|---|
| MCP 传输 | 默认 stdio（`stdio_server()`）；`MCP_PORT` 置位时 SSE：`GET /sse`、`POST /messages/`，`MCP_HOST` 默认 `0.0.0.0` | `src/octop_browser/mcp_server.py:482-530` |
| MCP 注册 | `@app.list_tools()` 返回 `_TOOLS`；`@app.call_tool()` 统一分发 `call_tool(name, arguments)` | `src/octop_browser/mcp_server.py:367-369`、`:391-392` |
| CLI 入口 | `[project.scripts] octop-browser = octop_browser.cli:main`，`main(argv)` 用 `_build_parser().parse_args(argv)` | `pyproject.toml:49-50`、`src/octop_browser/cli.py:631-635` |
| 鉴权 | 全仓无认证/租户校验；隔离粒度为 `profile` 名（对应独立 Chrome user-data-dir） | `src/octop_browser/tool_interface.py:17` |
| 成功包络 | MCP 返回 `list[TextContent(type="text")]`；CLI 打印文本或 `--json` 的 `ToolResult.model_dump(mode="json")`；Python 返回 `ToolResult` | `src/octop_browser/mcp_server.py:479`、`src/octop_browser/cli.py:502-511` |
| 错误包络 | MCP 文本 `ERROR: ...` 或 `Unknown tool: ...`；CLI `ERROR: ...` 写 stderr 且退出码 1；Python `ToolResult(success=False, error=...)` | `src/octop_browser/mcp_server.py:477-478`、`:461`、`src/octop_browser/cli.py:532-534`、`src/octop_browser/tool_interface.py:46-54` |
| 配置注入 | 环境变量通过 MCP 客户端 `mcpServers` 配置块的 `env` 传入，不进入 `inputSchema` | `src/octop_browser/settings.py:1-55` |

## 2. 全量入向接口路由总表

| 分组 | 协议 / 形式 | 精确数量 | Handler 与锚点 | 展开页 |
|---|---|---|---|---|
| MCP 浏览器动作工具 | `tools/call` | 14（经 `_ACTION_MAP`） | `src/octop_browser/mcp_server.py:349-364` | [api/mcp-tools.md](api/mcp-tools.md) |
| MCP 录制/回放/安装工具 | `tools/call` 专用分支 | 10 | `src/octop_browser/mcp_server.py:393-457` | [api/mcp-tools.md](api/mcp-tools.md) |
| CLI 动作命令 | argparse 子命令 | 24 个顶层（含 `record`/`replay` 组） | `src/octop_browser/cli.py:96-404` | [api/cli-commands.md](api/cli-commands.md) |
| CLI 二级子命令 | `record` / `replay` 子解析器 | 10 + 1 | `src/octop_browser/cli.py:320-402` | [api/cli-commands.md](api/cli-commands.md) |
| Python 公共导出 | `octop_browser.__all__` | 12 | `src/octop_browser/__init__.py:15-28` | [api/python-api.md](api/python-api.md) |
| `browser_tool` 动作 | 字符串 action 白名单 | 20 | `src/octop_browser/tool_interface.py:20-43` | [api/python-api.md](api/python-api.md) |

全部 25 个 MCP 工具名以 `browser_` 开头（`install_browser` 亦属前缀族）；`_ACTION_MAP` 的 14 项与 `_KNOWN_ACTIONS` 的 20 项差集恰为 `select`、`scroll`、`hover`、`go_back`、`go_forward`、`reload` 六个动作，它们只能由 CLI 与 Python SDK 触达，详见 [api/cli-commands.md](api/cli-commands.md)。

## 3. 逐组执行模式与错误分支

| 分组 | 执行模式 | 同步/异步 | 主要失败分支 |
|---|---|---|---|
| `_ACTION_MAP` 动作 | `await browser_tool(action=action, **arguments)`（`src/octop_browser/mcp_server.py:475`） | asyncio 同步等待 | 未知动作、参数 `TypeError`、CDP 断连重试一次 |
| `browser_open` | `action="list_tabs"` + `urls` + `mode`（`:464-473`） | 同步 | 同 `_ACTION_MAP`，且首次创建会话才应用 mode |
| 录制工具 | `ensure_daemon` / `send_request` / `RecordController` 专用分支（`:395-450`） | 同步等待 socket 5s | `ok=False` 的字典文本 |
| `install_browser` | 异步生成器 `install_chromium_stream`（`:372-388`） | 流式日志聚合 | 汇总 `FAILED: <error>` 文本 |
| CLI 动作 | `_run_action` → `asyncio.run`（`src/octop_browser/cli.py:649`） | 同步 | 退出码 1 |
| CLI 录制/回放 | `_run_record` / `_run_replay`（`:645-647`） | 同步 | `data["ok"]` / `data["status"]` 判定退出码 |

## 4. 接口分组覆盖对账

| 校验项 | 结果 | 证据 |
|---|---|---|
| MCP 工具数 | 25 = 14 个 `_ACTION_MAP` 动作 + 1 个 `browser_open` + 8 个录制工具 + 1 个 `browser_replay_run` + 1 个 `install_browser` | `src/octop_browser/mcp_server.py:24-347` |
| CLI 命令数 | 35 = 24 个顶层子命令 + 10 个 `record` 子命令 + 1 个 `replay run` | `src/octop_browser/cli.py:96-404` |
| Python 动作数 | 20（与 `_KNOWN_ACTIONS` 一一对应） | `src/octop_browser/tool_interface.py:20-43` |
| 入向 HTTP REST / gRPC / RPC Action | 未找到注册实现；仅 `MCP_PORT` 下的 `/sse` 与 `/messages/` 两条 SSE 路由 | `src/octop_browser/mcp_server.py:501-518` |

全量字段字典、必填项与默认值不在此页省略，逐项展开于三个分组页；错误字面量全集见 [`error-codes.md`](error-codes.md)，配置来源见 [`configuration.md`](configuration.md)。
