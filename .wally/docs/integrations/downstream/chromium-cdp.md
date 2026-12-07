---
kind: downstream-contract
scope: chromium-cdp
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/actions/interact.py, src/octop_browser/actions/capture.py]
symbols: [CDPClient.send, enable_domain, _recv_loop, get_page_ws_url, _list_page_targets, _create_blank_page_target, terminate_browser, screenshot]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Chromium CDP（HTTP 探测 + WebSocket）

Chromium 的 DevTools 端点是本仓唯一浏览器下游：`src/octop_browser/cdp/client.py:75` 的 `CDPClient.send` 组装 JSON-RPC 命令字典，`src/octop_browser/cdp/launcher.py:618` 的 `get_page_ws_url` 通过 HTTP `/json` 系列解包 target 字典；服务端实现为外部黑盒，本仓不含 Chrome 源码。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 业务封装文件 | `src/octop_browser/cdp/client.py`（命令字典）+ `src/octop_browser/cdp/launcher.py`（HTTP 端点） | `src/octop_browser/cdp/client.py:30` |
| 底层传输 | `websockets.connect(..., max_size=_settings.cdp_max_message_size)`；HTTP 用 `aiohttp` | `src/octop_browser/cdp/client.py:67-70` |
| 端点构造 | `http://{cdp_host}:{port}/json/version`、`/json`、`/json/new?about:blank` | `src/octop_browser/cdp/launcher.py:369`、`:677`、`:695` |
| 公共请求信封 | `{"id": msg_id, "method": method, "params": params or {}}` | `src/octop_browser/cdp/client.py:91-93` |
| 成功判定 | 响应含 `id` 回填 Future；`error` 键存在即抛 `CDPSessionError`；取 `result` 字段（缺省 `{}`） | `src/octop_browser/cdp/client.py:113-116` |
| 超时与消息上限 | `asyncio.wait_for(future, timeout=self._timeout)`；`max_size` 默认 33554432 字节 | `src/octop_browser/cdp/client.py:99`、`:69` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `CDPClient.send` | `BrowserSession.dom_tree` / `wait` / `new_tab` / `list_tabs` | [`../../business/browser-action-flow.md`](../../business/browser-action-flow.md) | `src/octop_browser/session.py:306` |
| `CDPClient.send` | `actions.navigate.navigate` 等四个导航动作 | [`../../business/browser-action-flow.md`](../../business/browser-action-flow.md) | `src/octop_browser/actions/navigate.py:37` |
| `CDPClient.send` | `actions.capture.screenshot` | [`../../business/browser-action-flow.md`](../../business/browser-action-flow.md) | `src/octop_browser/actions/capture.py:170` |
| `get_page_ws_url` | `_InternalCDPSession.connect` | [`../../overview/callchain-panorama.md`](../../overview/callchain-panorama.md) | `src/octop_browser/session.py:60` |
| `terminate_browser` | `BrowserIdleController.reap_now` / `browser_tool(close_session, kill=True)` | [`../../architecture/async-job-worker.md`](../../architecture/async-job-worker.md) | `src/octop_browser/idle.py:80` |

## 3. 逐方法请求字典与响应解包契约

### 3.1 `CDPClient.send` → JSON-RPC（`src/octop_browser/cdp/client.py:75-116`）

#### A. 发往下游的组装字典表

```json
{"id": 7, "method": "Page.navigate", "params": {"url": "https://example.com"}}
```

| 字典键 | 类型 | 必填条件 | 默认值 | 值来源与转换 | 组装行号 |
|---|---|---|---|---|---|
| `id` | `int` | 必填 | 自增 `self._id += 1` | 单连接内单调递增 | `src/octop_browser/cdp/client.py:89-90` |
| `method` | `str` | 必填 | — | 调用方传入的 CDP 命令名，如 `Page.navigate`、`DOM.getDocument` | `src/octop_browser/cdp/client.py:92` |
| `params` | `dict` | 必填 | `{}` | `params or {}`；由各动作层组装 | `src/octop_browser/cdp/client.py:92` |

#### B. 响应字典与解包规则表

| 返回键 | 类型 | 提取与兜底规则 | 解包行号 |
|---|---|---|---|
| `id` | `int` | 从 `_pending` 弹出对应 Future 并 `set_result(msg)` | `src/octop_browser/cdp/client.py:159-162` |
| `method` | `str` | 事件帧走 `_listeners` 分发，注入 `__client` 键后回调 | `src/octop_browser/cdp/client.py:163-171` |
| `error` | `any` | 存在即抛 `CDPSessionError(f"CDP error for {method}: ...")` | `src/octop_browser/cdp/client.py:113-114` |
| `result` | `dict` | `result.get("result", {})`；下游消费键见下表 | `src/octop_browser/cdp/client.py:115-116` |

#### C. 主要 `params` 字典键全集

| CDP `method` | `params` 精确键 | 组装位置 |
|---|---|---|
| `Page.navigate` | `url` | `src/octop_browser/actions/navigate.py:37` |
| `Page.reload` | `ignoreCache` (False) | `src/octop_browser/actions/navigate.py:84` |
| `Page.captureScreenshot` | `format`="png"；条件 `clip`={x,y,width,height,scale}；条件 `captureBeyondViewport`=True | `src/octop_browser/actions/capture.py:125-168` |
| `Emulation.setDeviceMetricsOverride` | `width`,`height`,`deviceScaleFactor`=1,`mobile`=False | `src/octop_browser/session.py:86-94` |
| `DOM.getDocument` | `depth`=-1 或 0 | `src/octop_browser/session.py:306`；`src/octop_browser/actions/interact.py:48` |
| `DOM.querySelector` / `DOM.getBoxModel` / `DOM.resolveNode` | `nodeId`（+ `selector`） | `src/octop_browser/actions/interact.py:50`、`:23`、`:239` |
| `Runtime.evaluate` | `expression`,`returnByValue`=True（+ `awaitPromise`=True） | `src/octop_browser/session.py:310-315`；`src/octop_browser/actions/js_eval.py:19-26` |
| `Runtime.callFunctionOn` | `objectId`,`functionDeclaration`,`arguments`=[{value:...}],`returnByValue`=True | `src/octop_browser/actions/interact.py:249-257` |
| `Input.dispatchMouseEvent` | `type`,`x`,`y`,`button`,`clickCount` 或 `deltaX`,`deltaY` | `src/octop_browser/actions/interact.py:75-84`、`:124-133` |
| `Input.dispatchKeyEvent` | `type`,`text` 或 `key`,`code`,`modifiers` | `src/octop_browser/actions/interact.py:104`、`:180-198` |
| `Target.createTarget` / `Target.closeTarget` / `Target.activateTarget` | `url` 或 `targetId` | `src/octop_browser/session.py:594-596`、`:665-667`、`:113-115` |
| `Browser.close` | 无 params（通过 `ws.send_json` 直发 id=1） | `src/octop_browser/cdp/launcher.py:471` |

#### D. 主要 `result` 解包键

| 返回键路径 | 消费方与转换 | 解包行号 |
|---|---|---|
| `result.data` | 截图 base64 → `base64.b64decode` → PNG 落盘 | `src/octop_browser/actions/capture.py:171-187` |
| `result.root` / `result.root.nodeId` | `DOMBuilder` 输入 / selector 查询根 | `src/octop_browser/session.py:307`；`src/octop_browser/actions/interact.py:49` |
| `result.result.value` | `json.loads` 得页面 url/title 或等待条件数据 | `src/octop_browser/session.py:317`、`:519` |
| `result.model.content` | 8 个坐标点求中心 `(content[0]+content[4])/2` | `src/octop_browser/actions/interact.py:23-29` |
| `result.errorText` | 非空即导航失败包络 | `src/octop_browser/actions/navigate.py:38-45` |
| `result.cssContentSize` / `contentSize` | 全页截图宽高，缺失回退 `{}` | `src/octop_browser/actions/capture.py:157-159` |
| `result.targetId` | 新标签 id 与 metadata 回传 | `src/octop_browser/session.py:597` |
| `result.object.objectId` | `Runtime.callFunctionOn` 的 this 绑定 | `src/octop_browser/actions/interact.py:240` |

### 3.2 HTTP 端点解包（`src/octop_browser/cdp/launcher.py:618-712`）

| 端点 / 方法 | 请求要点 | 返回解包键 | 判定与降级 |
|---|---|---|---|
| `GET /json/version` | `ClientTimeout(total=2)`（`:384`） | `webSocketDebuggerUrl` | 缺失即继续重试；`_retries` 用尽抛 `Chrome did not start ... after N attempts.`（`:395`） |
| `GET /json` | `ClientTimeout(total=5)`（`:678`） | `id`, `type`, `url`, `title`, `webSocketDebuggerUrl` | 只留 `type == "page"`；非 list 返回空列表 |
| `PUT/GET /json/new?about:blank` | PUT 优先，GET 兜底（`:697-711`） | `type == "page"` 的 target 字典 | `resp.status >= 400` 或异常均 `continue` |
| `GET /json/version`（就绪探测） | `ClientTimeout(total=1)`（`:426`） | `resp.status == 200` | 异常返回 False |
| `ws.send_json({"id":1,"method":"Browser.close"})` | browser 级 WebSocket（`:470-471`） | 无 | 3 秒内端口仍占用则 `pkill_chrome_profile` 兜底（`:479-494`） |

`get_page_ws_url` 的选页优先级是 `profile.load_target()` 黏滞 id → 首个非 `about:blank` 页面 → 任意页面（`:651-664`），选中后 `profile.save_target(target_id)`（`:666-669`）；无页面时先 `_create_blank_page_target`。

## 4. 错误码拦截与翻译

| 下游条件 | 本仓拦截位置 | 翻译结果 |
|---|---|---|
| WebSocket 关闭码 1009（message too big） | `src/octop_browser/cdp/client.py:59-65` 注释说明提高 `max_size` 规避 | 由 `BROWSER_USE_CDP_MAX_MESSAGE_SIZE` 控制，无运行时翻译 |
| 接收循环异常 | `src/octop_browser/cdp/client.py:172-177` | 所有 pending Future 置 `CDPSessionError("Connection lost: ...")`，触发 [`../../architecture/api-service.md`](../../architecture/api-service.md) 的一次重连 |
| Chrome 启动即退出 | `src/octop_browser/cdp/launcher.py:374-380` | 抛 `RuntimeError` 且附 `_tail_stderr` 的 stderr 尾部（最多 4096 字节） |
| 退出码 21 / ProcessSingleton | `src/octop_browser/cdp/launcher.py:583-600` | `recover_profile` 迁目录后重启一次 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 新增 CDP 命令：在动作层组装 `params` → 核对本页 3.1 的键表 → 更新 [`../topology-and-mapping.md`](../topology-and-mapping.md) → 补 `tests/unit/test_tool_interface.py` 或对应动作单测。
- 修改 `/json` 目标筛选或端口探测 host，必须同步 `src/octop_browser/session.py:805-829` 的 `list_tabs` 与 [`../../contracts/configuration.md`](../../contracts/configuration.md) 的 `BROWSER_USE_CDP_HOST` 说明。
- 特殊协议陷阱：`Input` 域无 `enable` 方法；`--remote-debugging-address` 只在 `cdp_host` 非 `localhost`/`127.0.0.1` 时追加（`src/octop_browser/cdp/launcher.py:219-220`）。
