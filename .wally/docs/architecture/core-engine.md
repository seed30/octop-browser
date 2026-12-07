---
kind: component
scope: browser-session-core
status: draft
origin: generated
source_paths: [src/octop_browser/session.py, src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/actions/interact.py, src/octop_browser/dom/builder.py]
symbols: [BrowserSession, _InternalCDPSession, CDPClient, launch_or_attach, get_page_ws_url, DOMBuilder, _resolve_coords, _make_ref]
upstream: [architecture/api-service.md, contracts/api/python-api.md]
downstream: [integrations/downstream/chromium-cdp.md, operations/pitfalls-and-adr.md]
---

# 浏览器会话核心引擎（CDP 驱动内核）

`src/octop_browser/session.py:174` 的 `BrowserSession` 是唯一公开异步 API，混入 `HooksMixin`；`_InternalCDPSession`（`src/octop_browser/session.py:33`）为每个页面持有一个 `CDPClient` 与一个 `RefCache`。引擎不依赖 Playwright/Selenium，全部控制经 CDP 命令字典下发。

## 1. 引擎核心不变量

1. **每页一个 WebSocket 连接**：`src/octop_browser/cdp/client.py:56` 的 `connect` 用 `asyncio.create_task(self._recv_loop())`（`:72`）启动单接收协程；`send`（`:75`）以自增 `_id` 建 `Future` 放入 `_pending`，按 id 在 `_recv_loop`（`:159-162`）回填。
2. **导航即失效 ref 缓存**：`src/octop_browser/actions/navigate.py:28`、`:63`、`:73`、`:83` 四个导航动作均先 `ref_cache.invalidate()`；`switch_to_target`（`src/octop_browser/session.py:141`）切页也清空缓存。
3. **直连模式禁用切页**：`src/octop_browser/session.py:107-110` 在 `cfg.cdp_ws_url` 存在时抛 `RuntimeError("Cannot switch tabs when connected via BROWSER_USE_CDP_WS_URL")`。
4. **失败包络统一**：`send` 未连接抛 `CDPSessionError("Not connected")`（`src/octop_browser/cdp/client.py:84`），超时抛 `Timeout waiting for response to ...`（`:100-104`），响应含 `error` 键抛 `CDP error for ...`（`:113-114`）。

## 2. 核心类型与状态职责表

| 核心符号 | 源码锚点 | 持有的关键状态 | 生命周期 |
|---|---|---|---|
| `BrowserSession` | `src/octop_browser/session.py:174-197` | `_action_count`、`_total_duration_ms`、`_total_tokens`、`_errors` | 每 profile 一个，注册表 `_registry` 复用 |
| `_InternalCDPSession` | `src/octop_browser/session.py:36-47` | `_client`、`_ref_cache`、`_connected`、`_idle_controller` | 随 `BrowserSession` 创建，`close()` 释放 |
| `CDPClient` | `src/octop_browser/cdp/client.py:42-54` | `_ws`、`_pending`、`_listeners`、`_recv_task`、`_id` | 切页时整体替换（`:137`） |
| `DOMBuilder` | `src/octop_browser/dom/builder.py:137-159` | `_dom`、`_url`、`_title`、`_ref_cache` | 每次 `dom_tree` 新建 |

`create`（`src/octop_browser/session.py:199-250`）的模式优先级是 `headless` 显式布尔 > `mode` 参数 > `cfg.browser_mode`（`:231-235`）；随后 `_InternalCDPSession.connect`（`:49-72`）依次执行：有 `cdp_ws_url` 直连，否则 `launch_or_attach` + `get_page_ws_url`，再 `enable_domain("Page"/"DOM"/"Runtime")` 与 `_apply_viewport`（`:74-96`，`Emulation.setDeviceMetricsOverride` 固定 `deviceScaleFactor=1`、`mobile=False`）。`Input` 域无 `enable` 方法，注释明确不启用（`src/octop_browser/session.py:67-68`）。

## 3. 处理管线与关键阈值

```text
BrowserSession.create (src/octop_browser/session.py:199)
  ├─ [Stage 1] ProfileManager.get_or_create -> cdp_port
  ├─ [Stage 2] resolve_headless -> launch_or_attach (src/octop_browser/cdp/launcher.py:497)
  │    └─ [guard] :517 非 localhost/127.0.0.1 直接抛 RuntimeError 拒绝远程启动
  ├─ [Stage 3] get_page_ws_url (src/octop_browser/cdp/launcher.py:618) 黏滞 target_id
  ├─ [Stage 4] CDPClient.connect + enable_domain x3 + _apply_viewport
  └─ [Stage 5] urls 时首个 navigate、其余 new_tab(force_new=True) (session.py:240-248)
```

| 常量 / 阈值 | 代码值 | 源码位置 | 作用 |
|---|---|---|---|
| `_LOAD_EVENT_TIMEOUT_SECONDS` | `5.0` | `src/octop_browser/actions/navigate.py:13` | 等待 `Page.loadEventFired` 超时则忽略继续 |
| `_timeout` | `settings.cdp_timeout`（默认 30.0） | `src/octop_browser/cdp/client.py:48` | `asyncio.wait_for(future, timeout=...)` 上限 |
| `_REUSABLE_BLANK_URLS` | `about:blank` 等 3 个 | `src/octop_browser/session.py:30` | `new_tab` 复用空白标签判定 |
| `_switch_to_target_with_retry` | `attempts=3, delay=0.1` | `src/octop_browser/session.py:693-711` | 新建标签后切页重试 |
| token 估算 | `len(content) // 4` | `src/octop_browser/session.py:327` | `dom_tree` 的 `estimated_tokens` |

`_resolve_coords`（`src/octop_browser/actions/interact.py:32-60`）的优先级是 `ref` → `selector` → `(x, y)`；ref 未命中抛 `Ref '...' not found. Call dom_tree() first.`（`:44`），selector 用 `DOM.querySelector` 返回 `nodeId==0` 时抛 `matched no elements`（`:55`），三者皆无为 `ValueError("Must provide ref, selector, or (x, y)")`（`:60`）。`DOMBuilder._walk`（`src/octop_browser/dom/builder.py:190-297`）按 `_INTERACTIVE_TAGS`、`_INTERACTIVE_ROLES` 判定交互元素，a 标签无 `href` 强制降级为不交互（`:225-226`），`_make_ref`（`:124-134`）按标签前缀发 `inp_0`/`btn_0` 等稳定 ref。

## 4. 共变耦合与扩展清单（Agent Co-Change Playbook）

- 新增 `BrowserSession` 动作必须同步：`_KNOWN_ACTIONS`（[`api-service.md`](api-service.md)）、`_ACTION_MAP`、CLI `_action_kwargs`、[`../contracts/api/python-api.md`](../contracts/api/python-api.md) 与 `tests/unit/test_tool_interface.py`。
- 任何导航类新动作都要在动作体内调 `ref_cache.invalidate()`，否则 [`../operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) 记录的过期 nodeId 回归会复现。
- 修改 CDP 命令字典键时对照 [`../integrations/downstream/chromium-cdp.md`](../integrations/downstream/chromium-cdp.md) 的出向字典表，并跑 `uv run pytest tests/unit/test_launcher.py tests/unit/test_dom_builder.py -q`。
