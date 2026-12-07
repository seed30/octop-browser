---
kind: api-contract
scope: mcp-tools
status: draft
origin: generated
source_paths: [src/octop_browser/mcp_server.py, src/octop_browser/tool_interface.py, src/octop_browser/record/daemon.py]
symbols: [_TOOLS, list_tools, call_tool, _ACTION_MAP, _handle_install_browser, send_request]
upstream: [contracts/api-reference.md, architecture/api-service.md]
downstream: [contracts/error-codes.md, integrations/downstream/record-daemon.md]
---

# MCP 工具入向契约（25 个 Tool 全量字典）

`src/octop_browser/mcp_server.py:24-347` 的 `_TOOLS` 是 25 个 `mcp.types.Tool` 的静态清单，`list_tools()`（`:367-369`）原样返回；`call_tool`（`:391-479`）按名称分流。下表逐项列出 `inputSchema.properties`、`required`、默认值与执行落点，不省略任何工具。

## 1. 浏览器动作工具（14 个，经 `_ACTION_MAP`）

| Tool 名 | `properties` 精确键（类型） | `required` | 默认值 | 分发动作 / 落点 |
|---|---|---|---|---|
| `browser_navigate` | `url`(string)、`profile`(string) | `url` | `profile="default"` | `navigate` → `src/octop_browser/mcp_server.py:26-36` |
| `browser_dom_tree` | `level`(string, enum `minimal/interactive/full/structured`)、`profile`(string) | 无 | `level="interactive"`, `profile="default"` | `dom_tree` → `:37-51` |
| `browser_screenshot` | `profile`(string)、`element_ref`(string)、`full_page`(boolean)、`path`(string) | 无 | `profile="default"`, `full_page=False` | `screenshot` → `:52-75` |
| `browser_click` | `ref`(string)、`selector`(string)、`x`(integer)、`y`(integer)、`profile`(string) | 无 | `profile="default"` | `click` → `:76-89` |
| `browser_type` | `text`(string)、`ref`(string)、`selector`(string)、`profile`(string) | `text` | `profile="default"` | `type` → `:90-103` |
| `browser_eval_js` | `expression`(string)、`profile`(string) | `expression` | `profile="default"` | `eval_js` → `:104-115` |
| `browser_fill` | `text`(string)、`ref`(string)、`selector`(string)、`profile`(string) | `text` | `profile="default"` | `fill` → `:116-129` |
| `browser_press` | `key`(string)、`profile`(string) | `key` | `profile="default"` | `press` → `:130-142` |
| `browser_wait` | `url_contains`(string)、`text`(string)、`selector`(string)、`timeout_ms`(integer)、`profile`(string) | 无 | `timeout_ms=10000`, `profile="default"` | `wait` → `:143-155` |
| `browser_new_tab` | `url`(string)、`profile`(string) | 无 | `profile="default"` | `new_tab` → `:241-251` |
| `browser_switch_tab` | `tab_id`(string)、`profile`(string) | `tab_id` | `profile="default"` | `switch_tab` → `:252-263` |
| `browser_close_tab` | `tab_id`(string)、`profile`(string) | 无 | `profile="default"` | `close_tab` → `:264-274` |
| `browser_list_tabs` | `profile`(string) | 无 | `profile="default"` | `list_tabs` → `:275-284` |
| `browser_close_session` | `profile`(string)、`kill`(boolean) | 无 | `profile="default"`, `kill=False` | `close_session` → `:285-303` |

`_ACTION_MAP`（`src/octop_browser/mcp_server.py:349-364`）把这 14 个工具名映射为 `browser_tool` 的 action；`call_tool` 末段以 `await browser_tool(action=action, **arguments)` 调用（`:475`），响应转成 `TextContent`；失败时文本格式为 `ERROR: {result.error}`（`:477-478`）。

## 2. 多标签打开工具（1 个）

| Tool 名 | `properties` | `required` | 默认值 | 特殊执行链 |
|---|---|---|---|---|
| `browser_open` | `urls`(array of string)、`profile`(string)、`mode`(string, enum `auto/headed/headless`) | `urls` | `profile="default"`, `mode="auto"` | `src/octop_browser/mcp_server.py:464-473` 改写为 `browser_tool(action="list_tabs", profile=..., urls=..., mode=...)` |

## 3. 录制与回放工具（9 个）

| Tool 名 | `properties` | `required` | 默认值 | 执行分支 |
|---|---|---|---|---|
| `browser_record_doctor` | `profile`(string) | 无 | `profile="default"` | `RecordController().doctor`（`src/octop_browser/mcp_server.py:395-399`） |
| `browser_record_start` | `profile`(string)、`name`(string)、`privacy`(string) | 无 | `profile="default"`, `privacy="mask-sensitive"` | `ensure_daemon` 后发 `command=start`（`:400-414`） |
| `browser_record_stop` | `recording_id`(string)、`name`(string)、`generate_steps`(boolean) | 无 | `generate_steps=True` | 发 `command=stop`（`:415-424`） |
| `browser_record_status` | 空 `properties` | 无 | — | 发 `command=status`（`:425-427`） |
| `browser_record_list` | 空 `properties` | 无 | — | `RecordingStore().list_recordings()` 后按别名序列化（`:428-436`） |
| `browser_record_show` | `recording_id`(string) | `recording_id` | — | `RecordingStore().recording_summary(...)`（`:437-442`） |
| `browser_record_generate_steps` | `recording_id`(string) | `recording_id` | — | `RecordController().generate_steps(...)`（`:443-445`） |
| `browser_record_generate_skill` | `recording_id`(string)、`name`(string) | `recording_id` | — | `RecordController().generate_skill(...)`（`:446-450`） |
| `browser_replay_run` | `recording_id`(string)、`profile`(string)、`inputs`(object) | `recording_id` | `profile="default"`, `inputs={}` | `ReplayRunner().run(...)`（`:451-457`） |

这 9 个工具均返回 `TextContent(type="text", text=str(data))`，即 Python 字典的字符串化形式，不是 JSON 字符串；`browser_record_start` 在守护进程 `ok=False` 时直接回显该失败字典（`:402-413`）。

## 4. 安装工具（1 个）

| Tool 名 | `properties` | `required` | 执行链 | 出参结构 |
|---|---|---|---|---|
| `install_browser` | 空 `properties` | 无 | `_handle_install_browser`（`src/octop_browser/mcp_server.py:372-388`）消费 `install_chromium_stream()` | 首行 `OK` 或 `FAILED: <error>`，随后聚合的安装日志行 |

## 5. 守护进程与分发边界协议


- `call_tool` 的 `send_request` 分支最终落到 `src/octop_browser/record/daemon.py:39` 的 `RecordDaemon.dispatch`，其 `command` 字面量集合为 `ping/start/stop/status/shutdown`（`src/octop_browser/record/daemon.py:41-91`）。
- 动作分支落到 `src/octop_browser/tool_interface.py:91` 的 `browser_tool`；`src/octop_browser/tool_interface.py:120` 的白名单校验是第二道准入。


- 服务实例名 `octop-browser`（`src/octop_browser/mcp_server.py:22`）；`call_tool` 未命中任何名称时返回 `Unknown tool: <name>`（`:459-461`）。
- 无鉴权、无租户字段；`profile` 既是会话键也是 Chrome user-data-dir 名，见 [`../../business/domain-models/tool-result-and-settings.md`](../../business/domain-models/tool-result-and-settings.md)。
- 守护进程相关错误字典见 [`../../integrations/downstream/record-daemon.md`](../../integrations/downstream/record-daemon.md)；全量错误字面量见 [`../error-codes.md`](../error-codes.md)。
## 6. 公共协议与错误分支

- 新增工具需同步 `_TOOLS`、`_ACTION_MAP`（若复用动作）、CLI 命令树与 [`../api-reference.md`](../api-reference.md) 的总表，回归 `tests/unit/test_mcp_server.py`。
