---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/record/daemon.py]
symbols: [_action_kwargs, _ACTION_MAP, call_tool, browser_tool, RecordDaemon.dispatch, _get_or_create_session]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/chromium-cdp.md, integrations/downstream/record-daemon.md, integrations/downstream/playwright-installer.md]
---

# 上下游参数组装与字段映射矩阵

追踪三类入向参数（CLI 选项、MCP `arguments`、`browser_tool` kwargs）经中间转换函数变成下游请求字典键或 `BrowserSession` 方法参数的完整变形链；外部字典逐键契约见 [index.md](index.md) 登记的四个下游专页。

## 1. 上游入口 → 下游扇出编排顺序表

| 上游入口 | 主编排函数 | 按序调用链（含条件分支） | 短路 / 聚合规则 |
|---|---|---|---|
| CLI 动作命令 | `_run_action`（`src/octop_browser/cli.py:514`） | `_action_kwargs` → `browser_tool` → `_get_or_create_session` → `getattr(sess, action)` | 未知动作由 `_KNOWN_ACTIONS` 拦截；`open` 被改写成 `list_tabs` + `urls` |
| MCP `tools/call` | `call_tool`（`src/octop_browser/mcp_server.py:391`） | 特殊工具分支 → `_ACTION_MAP` → `browser_tool` → 会话方法 | `_ACTION_MAP.get(name)` 返回 None 即 `Unknown tool` |
| `browser_open` | `call_tool`（`src/octop_browser/mcp_server.py:464`） | `urls` → `browser_tool(action="list_tabs", urls=...)` → 首 URL `navigate`、其余 `new_tab(force_new=True)` | 已有会话时重复打开新标签（`src/octop_browser/tool_interface.py:172-177`） |
| `record start` | `_run_record`（`src/octop_browser/cli.py:557`） | `--privacy` → `PrivacySettings` → `start_in_process`，或 `ensure_daemon` → `send_request({"command":"start"})` | `duration > 0` 走进程内分支，不经过 socket |
| `install_browser` | `_handle_install_browser`（`src/octop_browser/mcp_server.py:372`） | `install_chromium_stream()` 事件流 → `log_lines` 聚合 → `TextContent` | 只在 `done` 事件读取 `success`/`error` |

## 2. 核心场景字段级映射矩阵

## 3. 场景 A：动作参数 → CDP 命令字典

#### A. 入向字段 → 中间 kwargs → 下游字典键

| 上游入参字段 | 转换 / 默认值 | 中间函数 | 下游请求字典精确键（类型） | 组装锚点 |
|---|---|---|---|---|
| CLI `--level` (`minimal/interactive/full/structured`) | 默认 `interactive` | `_action_kwargs`（`src/octop_browser/cli.py:435-436`） | `DOM.getDocument` 的 `depth=-1`；`DOMLevel` 决定四种渲染 | `src/octop_browser/session.py:306`、`:326` |
| CLI `--ref` / `--selector` / `--xy` | 三者互斥组，`xy` 拆成 `x`,`y` | `_action_kwargs`（`src/octop_browser/cli.py:444-450`） | `DOM.getBoxModel.nodeId`，最终 `Input.dispatchMouseEvent.x/y` | `src/octop_browser/actions/interact.py:41-59`、`:75-84` |
| CLI `--full-page` / `--element-ref` / `--path` | 全为可选，仅在出现时写入 kwargs | `_action_kwargs`（`src/octop_browser/cli.py:437-443`） | `Page.captureScreenshot` 的 `clip`、`captureBeyondViewport`；`path` 不进入 CDP 字典 | `src/octop_browser/actions/capture.py:125-168` |
| MCP `profile` | 默认 `default` | `call_tool`（`src/octop_browser/mcp_server.py:475`） | `browser_tool` 的 `_registry` 键 → `ProfileManager.get_or_create` | `src/octop_browser/tool_interface.py:63` |
| `browser_tool(urls=...)` | 首 URL `navigate`；其余 `new_tab(force_new=True)` | `_get_or_create_session` | `Page.navigate.url` / `Target.createTarget.url` | `src/octop_browser/session.py:241-248` |
| MCP `mode` (`auto/headed/headless`) | 仅首次创建会话生效 | `browser_tool(mode=...)` | `BrowserSession.create` → `resolve_headless` → `--headless=new` 标志 | `src/octop_browser/session.py:231-235` |

#### B. 下游返回 → 本仓对象 / 上游出参回填

| 下游返回键 | 解包与兜底 | 回填目标 | 解包锚点 |
|---|---|---|---|
| `DOM.getDocument.root` | 直接取 `doc["root"]` | `DOMBuilder(dom=root, ...)` → `ToolResult.content` 字符串 | `src/octop_browser/session.py:307`、`:320-326` |
| `Runtime.evaluate.result.value` | `json.loads(...)`，缺省 `"{}"` | `page_info.url` / `title` 注入 `DOMBuilder` | `src/octop_browser/session.py:317-319` |
| `Page.captureScreenshot.data` | 空则失败包络；否则 `base64.b64decode` | `ToolResult.content`=路径，`metadata` 8 键 | `src/octop_browser/actions/capture.py:170-187`、`:206-215` |
| `Target.createTarget.targetId` | `str(cdp_result.get("targetId",""))` | `ToolResult.metadata.target_id` | `src/octop_browser/session.py:597`、`:611-613` |
| `/json` 的 `id,url,title,type` | 只留 `type=="page"` 且 `id` 为 str | `TabInfo` 列表 → `metadata.tabs` 4 键 | `src/octop_browser/session.py:811-856` |

## 4. 场景 B：录制参数 → 守护进程与磁盘字典

| 入向字段 | 转换逻辑 | 目标字典键 | 组装锚点 |
|---|---|---|---|
| CLI `--privacy` | 三选一带入 `PrivacySettings.input_policy` | `start` 请求的 `privacy`；服务端再映射到 `input_policy` | `src/octop_browser/cli.py:361-365`、`src/octop_browser/record/daemon.py:50-54` |
| CLI `--no-generate-steps` | 取反得 `generate_steps` | `stop` 请求的 `generate_steps` | `src/octop_browser/cli.py:553` |
| `PrivacySettings` | `model_dump(mode="json", by_alias=True)` | `manifest.json` 的 `schemaVersion`、`recordingId`、`createdAt` 等别名键 | `src/octop_browser/record/store.py:64-76` |
| 录制事件 | `redact_event` 后追加 `seq`、`recordingId`、`receivedAt` | `events.jsonl` 每行 JSON | `src/octop_browser/record/recorder.py:240-254` |

## 5. 通用字典拼装模式与共变修改清单

- **CDP 公共信封构造器**：`CDPClient.send`（`src/octop_browser/cdp/client.py:75`）固定 `{"id": int, "method": str, "params": dict}`；`enable_domain`（`:124-126`）把域名拼成 `"{domain}.enable"`。
- **会话注册表**：`_registry: dict[str, BrowserSession]`（`src/octop_browser/tool_interface.py:17`）以 profile 为键，是跨调用复用的唯一状态容器。
- **新增透传字段标准改动链**：
  1. 入向 Schema / argparse 选项（`src/octop_browser/cli.py:96`、`src/octop_browser/mcp_server.py:24`）。
  2. 中间转换（`_action_kwargs`、`_ACTION_MAP`、`call_tool` 专用分支）。
  3. 下游字典拼装（[`downstream/chromium-cdp.md`](downstream/chromium-cdp.md)、[`downstream/record-daemon.md`](downstream/record-daemon.md)）。
  4. 响应序列化（`src/octop_browser/models.py:20`、`src/octop_browser/cli.py:502`）。
  5. 更新 [`../operations/dev-and-test.md`](../operations/dev-and-test.md) 的模块→单测映射并跑 `tests/unit/test_cli.py`、`tests/unit/test_mcp_server.py`。
