---
kind: component
scope: mcp-and-tool-interface
status: draft
origin: generated
source_paths: [src/octop_browser/mcp_server.py, src/octop_browser/tool_interface.py, src/octop_browser/models.py]
symbols: [app, _TOOLS, _ACTION_MAP, call_tool, browser_tool, _KNOWN_ACTIONS, _registry, ToolResult]
upstream: [contracts/api-reference.md, contracts/api/mcp-tools.md]
downstream: [architecture/core-engine.md, integrations/topology-and-mapping.md]
---

# MCP 与无状态工具接入组件（协议接入层）

`src/octop_browser/mcp_server.py:22` 以 `Server("octop-browser")` 建立 stdio/SSE 的 MCP 服务，`src/octop_browser/tool_interface.py:91` 的 `browser_tool` 是无状态 Python 分发入口；二者共用 `src/octop_browser/models.py:20` 的 `ToolResult` 包络，不直接操作 CDP 套接字。

## 1. 请求处理洋葱链与分发模型

```text
MCP tools/call -> src/octop_browser/mcp_server.py:391 call_tool(name, arguments)
  ├─ [1. 特殊命令] src/octop_browser/mcp_server.py:393 install_browser / record_* / replay_run 分流
  ├─ [2. 名称映射] src/octop_browser/mcp_server.py:459 _ACTION_MAP.get(name) -> None 时返回 Unknown tool 文本
  ├─ [3. 会话选择] src/octop_browser/tool_interface.py:120 校验 _KNOWN_ACTIONS；:63 按 profile 复用 _registry
  ├─ [4. 动态分发] src/octop_browser/tool_interface.py:180 getattr(sess, action)(**kwargs)
  └─ [5. 错误包络] src/octop_browser/tool_interface.py:46 _error_result(...) 或 src/octop_browser/mcp_server.py:477 ERROR 文本
```

`_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20-43`）是 20 个动作的白名单；MCP 侧 `_ACTION_MAP`（`src/octop_browser/mcp_server.py:349-364`）只映射 14 个浏览器动作，其余 11 个工具在 `call_tool` 前半段专用分支或 `browser_open` 分支处理。`browser_open` 被特殊处理为 `action="list_tabs"` 并附带 `urls`（`src/octop_browser/mcp_server.py:464-473`），与 CLI 的 `open` 命令语义对齐。

## 2. 路由分组与并发执行模型

| 工具组 | 工具/动作数 | 鉴权与校验 | 执行模型 | 下游模块 |
|---|---|---|---|---|
| 浏览器动作 `_ACTION_MAP` | 14 | 无鉴权；`_KNOWN_ACTIONS` 白名单 + `TypeError` 参数校验 | asyncio 协程直出，`getattr` 动态分发 | [`core-engine.md`](core-engine.md) |
| `browser_open` | 1 | `urls` 必填（`mcp_server.py:329`） | 首 URL `navigate`、其余 `new_tab(force_new=True)` | [`core-engine.md`](core-engine.md) |
| 录制/回放工具 | 9（8 个录制 + `browser_replay_run`） | 由 `record.daemon` 返回 `ok` 包络 | unix socket 一问一答，超时 5s | [`../integrations/downstream/record-daemon.md`](../integrations/downstream/record-daemon.md) |
| `install_browser` | 1 | 无入参 | 异步生成器流式消费安装日志 | [`../integrations/downstream/playwright-installer.md`](../integrations/downstream/playwright-installer.md) |

MCP 服务有两种传输：`src/octop_browser/mcp_server.py:491` 读取 `MCP_PORT`，未设置时走 `stdio_server()`（`:527`），设置后用 `SseServerTransport("/messages/")` 挂 `/sse` 与 `/messages/` 两条路由（`:501-518`），监听 `MCP_HOST` 默认 `0.0.0.0`。

## 3. 断线重连与错误收口边界

- `_is_disconnected_error`（`src/octop_browser/tool_interface.py:83-88`）只对 `CDPSessionError` 且消息含 `not connected` 或 `connection lost` 返回真。
- 命中后 `_drop_session`（`:71`）弹出 `_registry` 并 `await sess.close()`，再由 `_get_or_create_session` 重建并**仅重试一次**（`:185-210`）；二次失败以 `_error_result` 返回，不无限重连。
- `close_session` 有独立短路分支（`:125-161`）：`kill=True` 且无注册表会话且 `settings.cdp_ws_url` 为空时，才延迟导入 `terminate_browser` 结束 Chrome 进程。
- `_global_hooks`（`src/octop_browser/tool_interface.py:18`）已定义但全仓无写入点，属于预留状态；钩子的真实实现在 [`core-engine.md`](core-engine.md) 的 `HooksMixin`。

## 4. 共变耦合与新增接口清单（Co-Change Playbook）

1. 在 `src/octop_browser/mcp_server.py:24` 的 `_TOOLS` 追加 `Tool(name=..., inputSchema=...)`，并同步 [`../contracts/api/mcp-tools.md`](../contracts/api/mcp-tools.md) 与 [`../contracts/api-reference.md`](../contracts/api-reference.md) 的总表。
2. 若新工具复用动作分发，需同步 `_ACTION_MAP`（`:349`）与 `_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20`）；`browser_tool` 未登记的动作会在 `:120` 直接返回 `Unknown action`。
3. 参数变更后用 `tests/unit/test_mcp_server.py` 与 `tests/unit/test_tool_interface.py` 回归 `call_tool` 分支与 `ToolResult` 序列化，命令见 [`../operations/dev-and-test.md`](../operations/dev-and-test.md)。
4. 修改 `ToolResult` 字段必须同时检查 `src/octop_browser/models.py:20-33` 与 CLI 的 `_format_result`（`src/octop_browser/cli.py:502`），否则 `--json` 输出结构会漂移。
