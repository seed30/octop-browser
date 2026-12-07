---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py, src/octop_browser/install.py]
symbols: [browser_tool, BrowserSession.create, RecordController.start_in_process, ReplayRunner.run, install_chromium_stream]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

提炼贯穿全仓的 4 条主干链路（动作同步链、录制采集链、回放链、安装后台链），以符号级条件调用树与跨进程桥接表供 Agent 快速追踪执行流。

## 1. 主干链路索引

| 链路 ID | 名称 | 模式 | 起点符号 | 终点落点 | 业务页 |
|---|---|---|---|---|---|
| `CC-01` | 浏览器动作链 | 同步 asyncio 请求 | `browser_tool`（`src/octop_browser/tool_interface.py:91`） | Chromium CDP WebSocket / PNG 文件 | [`../business/browser-action-flow.md`](../business/browser-action-flow.md) |
| `CC-02` | 录制采集链 | 跨进程 + 事件回流 | `RecordController.start_in_process`（`src/octop_browser/record/recorder.py:350`） | `events.jsonl`、`manifest.json` | [`../business/record-capture-flow.md`](../business/record-capture-flow.md) |
| `CC-03` | 回放链 | 同步逐步编排 | `ReplayRunner.run`（`src/octop_browser/record/replay.py:25`） | `replay_<时间>.json` 与失败产物目录 | [`../business/replay-flow.md`](../business/replay-flow.md) |
| `CC-04` | 安装与自愈链 | 异步子进程流 | `install_chromium_stream`（`src/octop_browser/install.py:486`） | Playwright 缓存中的 Chromium 二进制 | [`../business/chromium-install-flow.md`](../business/chromium-install-flow.md) |

## 2. 符号级条件调用树

## `CC-01`：浏览器动作链

```text
browser_tool(action, profile, mode, **kwargs) -> src/octop_browser/tool_interface.py:91
  ├─ [guard: 白名单] :120 action not in _KNOWN_ACTIONS -> _error_result
  ├─ [if close_session] :125 sess.close(kill=...) / terminate_browser -> 成功包络
  ├─ [session] :164 _get_or_create_session -> :64 BrowserSession.create
  │    ├─ [mode] src/octop_browser/session.py:231-235 优先级判定
  │    ├─ [connect] src/octop_browser/session.py:55-70 cdp_ws_url 直连或 launch_or_attach
  │    └─ [viewport] src/octop_browser/session.py:74-96 Emulation.setDeviceMetricsOverride
  ├─ [dispatch] :180 getattr(sess, action)(**kwargs) -> action 层 CDP 字典
  ├─ [hook] src/octop_browser/session.py:263 before_action -> 动作体 -> _record (:895)
  └─ [err] :186 断连型 CDPSessionError -> _drop_session -> 一次重试 / _error_result
```

## `CC-02`：录制采集链（跨进程桥接）

```text
CLI/MCP -> ensure_daemon (src/octop_browser/record/daemon.py:190)
  └─ [Subprocess] start_daemon_process (:176) -> python -m octop_browser.record.daemon
       └─ RecordDaemon.run (:107) -> asyncio.start_unix_server
            └─ dispatch("start") (:43) -> RecordController.start_in_process
                 ├─ [attach] src/octop_browser/record/recorder.py:331 _attach
                 ├─ [store] :378 store.create -> manifest.json + events.jsonl
                 └─ [inject] :165 _install_on_client -> Page.addScriptToEvaluateOnNewDocument
页面事件 -> Runtime.bindingCalled -> _on_binding_called (:256) -> _append (:240)
  └─ [out] redact_event -> store.append_event -> manifest.stats.events += 1
```

## `CC-03`：回放链

```text
ReplayRunner.run -> src/octop_browser/record/replay.py:25
  ├─ [1] :31 store.read_steps -> 空则 RuntimeError
  ├─ [2] :47 逐步分派：open/navigate/new_tab → browser_tool("navigate"/"new_tab")
  ├─ [3] :112 browser_tool("dom_tree", level="structured") -> :117 match_target
  │    ├─ [if ref] :120-145 对应动作
  │    └─ [else] :155 _fallback_dom_action -> _selector_xpath_js / bbox 坐标
  ├─ [4] :285 _run_verification -> 六类验证条件
  └─ [5] :296 _write_report -> replay-reports/replay_*.json
```

## `CC-04`：安装与自愈链

```text
install_chromium_stream -> src/octop_browser/install.py:486
  ├─ [fast path] :512 chromium_executable + verify_chromium -> done/success=True
  ├─ [1. pip] :537 _playwright_available 为假 -> _stream_subprocess(pip cmd)
  ├─ [2. race] :575 asyncio.to_thread(race_download_sources, ...)
  ├─ [3. download] :585 _stream_subprocess(_playwright_install_cmd(), env_for_candidate)
  ├─ [4. deps] :607 _stream_install_deps -> build_install_steps -> 包管理器子进程
  └─ [5. verify] :614 asyncio.to_thread(verify_chromium) -> done/success
```

## 5. 跨线程 / 队列 / 子进程 / 协议桥接表

| 投递方符号 | 桥接机制 | 实际接收执行入口 | 载荷结构 |
|---|---|---|---|
| `start_daemon_process`（`src/octop_browser/record/daemon.py:176`） | `subprocess.Popen` 独立进程 + unix socket | `RecordDaemon.run`（`:107`）→ `dispatch`（`:39`） | 单行 JSON 请求字典 |
| `send_request`（`src/octop_browser/record/daemon.py:140`） | `asyncio.open_unix_connection` | `RecordDaemon.handle`（`:25`） | `{"command": ..., ...}` + 换行 |
| `RecordSession._install_on_client`（`src/octop_browser/record/recorder.py:165`） | `Page.addScriptToEvaluateOnNewDocument` + `Runtime.bindingCalled` | `_on_binding_called`（`:256`） | `{"nonce","event",...}` JSON |
| `CDPClient.connect`（`src/octop_browser/cdp/client.py:56`） | `asyncio.create_task` 接收循环 | `_recv_loop`（`:152`） | CDP 响应/事件帧 |
| `BrowserIdleController.start`（`src/octop_browser/idle.py:43`） | asyncio Task 周期轮询 | `_run`/`_check_once`（`:111`、`:98`） | 无载荷，基于时间单调钟 |
| `RecordSession.start`（`src/octop_browser/record/recorder.py:99`） | asyncio Task 0.5s 轮询 | `_poll_targets`（`:220`） | `/json` 的 target 列表 |
| `browser_tool`（`src/octop_browser/tool_interface.py:180`） | `getattr` 动态分发 | `BrowserSession.<action>` 方法 | `**kwargs` |
| `_stream_subprocess`（`src/octop_browser/install.py:377`） | `asyncio.create_subprocess_exec` | 子进程 stdout 行 → `InstallEvent` | `{"log"}` / `{"done","success"}` |
| `launch_or_attach`（`src/octop_browser/cdp/launcher.py:578`） | `subprocess.Popen` + `aiohttp` 轮询 | `_get_ws_url`（`:350`） | Chrome argv 与 `/json/version` 响应 |

字段级映射见 [`../integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)；异常短路出口见 [`../contracts/error-codes.md`](../contracts/error-codes.md)。
