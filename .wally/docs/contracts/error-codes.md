---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [src/octop_browser/cdp/client.py, src/octop_browser/actions/interact.py, src/octop_browser/record/daemon.py, src/octop_browser/tool_interface.py, src/octop_browser/record/replay.py, src/octop_browser/mcp_server.py]
symbols: [CDPSessionError, _error_result, _is_disconnected_error, dispatch, _run_verification]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md]
---

# 错误码、异常传播与降级标识字典

本仓无数值型错误码枚举，错误一律以**自定义异常 + 文本字面量 + `ok`/`status`/`success` 布尔包络**表达；下表只登记源码真实存在的字面量，不虚构编号。

## 1. 异常捕获与协议状态映射规则

| 边界位置 | 捕获的内部异常 | 映射后的对外结构 | 是否阻断 |
|---|---|---|---|
| `src/octop_browser/tool_interface.py:167` | 任意 `Exception`（建会话） | `ToolResult(success=False, error="Failed to create session: ...")` | 阻断本次动作 |
| `src/octop_browser/tool_interface.py:183` | `TypeError`（动作参数） | `Invalid parameters for '...': ...` | 阻断本次动作 |
| `src/octop_browser/tool_interface.py:186-210` | 断连型 `CDPSessionError` | 丢弃会话重建并重试一次；二次失败 `str(retry_exc)` | 只重试一次 |
| `src/octop_browser/cli.py:527-529` | 任意 `Exception`（最终兜底） | `ERROR: ...` 写 stderr，退出码 1 | 阻断 |
| `src/octop_browser/cli.py:604-605`、`:620-621` | 任意 `Exception` | `{"ok": False, "error": str(exc)}` 或 `{"status":"failed","error":...}` | 阻断 |
| `src/octop_browser/record/daemon.py:32-33` | 任意 `Exception` | `{"ok": False, "error": str(exc)}` | 仅本次请求 |
| `src/octop_browser/record/replay.py:292-295` | 任意 `Exception` | 报告 `status="failed"`、`error`、`endedAt` | 终止回放并落报告 |
| `src/octop_browser/hooks.py:48-53` | 回调异常 | 只 `logger.exception`，不向外抛 | 不阻断 |

## 2. 对外接口与领域层错误全表

| 错误 / 异常字面量 | 类型 | 产出锚点 | 精确触发条件 | 处置动作 |
|---|---|---|---|---|
| `CDPSessionError("Not connected")` | 异常 | `src/octop_browser/cdp/client.py:84` | `self._ws is None` 时调用 `send` | 由断连判定决定是否重连 |
| `Timeout waiting for response to {method}` | 异常 | `src/octop_browser/cdp/client.py:100-104` | `asyncio.wait_for` 抛 `TimeoutError` | 增大 `BROWSER_USE_CDP_TIMEOUT` |
| `CDP send failed for {method}: ...` | 异常 | `src/octop_browser/cdp/client.py:109` | WebSocket `send` 抛异常 | 检查连接与端口 |
| `CDP error for {method}: ...` | 异常 | `src/octop_browser/cdp/client.py:113-114` | 下游响应含 `error` 键 | 按 CDP 错误文本排查 |
| `Connection lost: ...` | 异常 | `src/octop_browser/cdp/client.py:172-177` | `_recv_loop` 异常，置给所有 pending Future | 触发 `browser_tool` 一次重连 |
| `Unknown action '...'. Valid: [...]` | 文本 | `src/octop_browser/tool_interface.py:120-123` | `action not in _KNOWN_ACTIONS` | 用 [`api/python-api.md`](api/python-api.md) 的 20 个动作校正 |
| `Unknown tool: ...` | 文本 | `src/octop_browser/mcp_server.py:459-461` | `_ACTION_MAP` 与专用分支均未命中 | 核对 25 个工具名 |
| `Invalid parameters for 'close_session': [...]` | 文本 | `src/octop_browser/tool_interface.py:127-131` | `close_session` 传入多余 kwargs | 只传 `kill` |
| `Invalid browser mode ...` | 异常 | `src/octop_browser/mode.py:36-39` | 非 `auto/headed/headless` | 修正枚举 |
| `Unknown event ...` | 异常 | `src/octop_browser/hooks.py:36-37` | 非 `_VALID_EVENTS` 四事件 | 改用合法事件名 |
| `Unknown DOM level: ...` | 异常 | `src/octop_browser/dom/builder.py:184` | 非四档 DOMLevel | 改用 `minimal/interactive/full/structured` |
| `Ref '...' not found. Call dom_tree() first.` | 异常 | `src/octop_browser/actions/interact.py:44`、`:150`、`:238`；`src/octop_browser/actions/capture.py:133` | `RefCache.lookup` 返回 None | 先取一次 `dom_tree` 刷新 ref |
| `Selector '...' matched no elements.` | 异常 | `src/octop_browser/actions/interact.py:55` | `DOM.querySelector` 返回 `nodeId=0` | 换选择器 |
| `Must provide ref, selector, or (x, y)` / `Must provide ref or selector` | 异常 | `src/octop_browser/actions/interact.py:60`、`:270` | 三者皆空 | 补定位参数 |
| `Timeout waiting for condition` | 文本 | `src/octop_browser/session.py:501` | `wait` 超过 `timeout_ms` 期限 | 增大 `timeout_ms` 或修正条件 |
| `Navigation failed for {url}: {errorText}` | 文本 | `src/octop_browser/actions/navigate.py:38-45` | `Page.navigate` 返回 `errorText` | 检查 URL 与网络 |
| `Page.captureScreenshot returned empty data` | 文本 | `src/octop_browser/actions/capture.py:173-183` | `result.data` 为空 | 检查 CDP 帧大小上限 |
| `Cannot switch tabs when connected via BROWSER_USE_CDP_WS_URL` | 异常 | `src/octop_browser/session.py:107-110` | 直连模式下切页 | 改为本地启动或去掉切页 |
| `No page target found for tab ...` | 异常 | `src/octop_browser/session.py:134` | `/json` 未找到指定 target id | 刷新 `list_tabs` |
| `No open page found in Chrome` | 异常 | `src/octop_browser/cdp/launcher.py:649` | 无 page target 且 `/json/new` 创建失败 | 重启 Chrome |
| `Chrome did not start on ... after N attempts.` | 异常 | `src/octop_browser/cdp/launcher.py:395-398` | 20 次轮询未拿到 `/json/version` | 附 stderr 尾部定位 |
| `Chrome exited immediately (returncode=...)` | 异常 | `src/octop_browser/cdp/launcher.py:377-380` | `process.poll()` 非 None | 读 stderr 尾部 |
| `Cannot launch Chrome on remote host ...` | 异常 | `src/octop_browser/cdp/launcher.py:518-523` | `cdp_host` 非本地 | 手工启动或设 `BROWSER_USE_CDP_WS_URL` |
| `Chrome/Chromium not found. Install Google Chrome or Chromium.` | 异常 | `src/octop_browser/cdp/launcher.py:526-531` | `find_chrome()` 返回 None | 执行 `install-browser` |
| `Chromium binary not found` / `Chromium verification timed out` / `Chromium binary exists but cannot start ...` | 诊断文本 | `src/octop_browser/install.py:239`、`:248`、`:264-267` | `verify_chromium` 各失败分支 | 按 `manual_hint()` 装系统库 |

## 3. 下游错误码 → 本仓翻译矩阵

| 下游 | 原始条件 | 拦截位置 | 翻译结果 |
|---|---|---|---|
| Chromium CDP | 响应含 `error` 键 | `src/octop_browser/cdp/client.py:113` | `CDPSessionError(f"CDP error for {method}: ...")` |
| Chromium CDP | WebSocket 关闭码 1009 | `src/octop_browser/cdp/client.py:59-70`（注释 + `max_size`） | 由 `BROWSER_USE_CDP_MAX_MESSAGE_SIZE` 规避，无文本翻译 |
| Chromium HTTP | `resp.status >= 400`（`/json/new`） | `src/octop_browser/cdp/launcher.py:705-706` | `continue` 换下一种 HTTP 方法 |
| 录制守护进程 | `OSError` / `asyncio.TimeoutError` | `src/octop_browser/record/daemon.py:152-159` | `Record daemon is not running. Start it with ...` |
| Playwright 安装器 | `--version` 返回 127 或 `shared libraries` | `src/octop_browser/install.py:256-267` | 附 `.so` 行与 `manual_hint()` 的诊断文本 |
| CDN 探针 | `HTTPError` code >= 500 | `src/octop_browser/playwright_download.py:103-104` | 抛异常 → 该候选不参与排名 |

## 4. 布尔失败包络与 `degraded` 类标识表

本仓无 `degraded` 字符串字面量；等价的降级/跳过标识全部为布尔包络与状态字面量，逐一列出：

| 标识字面量 | 产出位置 | 触发条件 | 系统兜底行为 |
|---|---|---|---|
| `ok=False` + `A recording is already active` | `src/octop_browser/record/daemon.py:46-49` | 重复 `start` | 附 `active` 信息，不覆盖在途录制 |
| `ok=False` + `No active recording` | `src/octop_browser/record/daemon.py:66` | 无活跃录制时 `stop` | 无副作用 |
| `ok=False` + `Unknown command: ...` | `src/octop_browser/record/daemon.py:91` | 未知 socket 命令 | 连接正常关闭 |
| `ok=False` + `Daemon did not start` | `src/octop_browser/record/daemon.py:198` | 30×0.1s ping 失败 | 回传 pid 与 socket 路径 |
| `status="skipped"` + `transient_auth_or_risk_redirect` | `src/octop_browser/record/replay.py:210-219` | 风控重定向 URL | 不导航，继续后续步骤 |
| `status="skipped"` + `Unsupported verification: ...` | `src/octop_browser/record/replay.py:412-415` | 未知验证类型 | 不判失败，记录 error |
| `matchedBy="not-found"` | `src/octop_browser/record/matcher.py:62` | 目标评分 < 45 | 触发降级 JS/坐标匹配 |
| `done/success=False` + `Chromium download failed` | `src/octop_browser/install.py:600-602` | 全部下载候选失败 | 安装流终止 |
| `redacted=True` | `src/octop_browser/record/privacy.py:80` | 敏感输入命中脱敏 | `value` 置 `{{sensitive_value}}` |

详细排障路径见 [`../operations/runbook-and-observability.md`](../operations/runbook-and-observability.md)；配置开关见 [`configuration.md`](configuration.md)。
