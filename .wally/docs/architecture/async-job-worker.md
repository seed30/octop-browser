---
kind: component
scope: daemon-idle-install-workers
status: draft
origin: generated
source_paths: [src/octop_browser/record/daemon.py, src/octop_browser/idle.py, src/octop_browser/install.py]
symbols: [RecordDaemon, send_request, ensure_daemon, BrowserIdleController, idle_controller_for, install_chromium_stream, _stream_subprocess]
upstream: [architecture/ui-and-cli.md, contracts/configuration.md]
downstream: [integrations/downstream/record-daemon.md, business/record-capture-flow.md]
---

# 守护进程、空闲回收与安装流 Worker 组件

`src/octop_browser/record/daemon.py:18` 的 `RecordDaemon` 是独立 Python 进程的 unix socket 服务，`src/octop_browser/idle.py:22` 的 `BrowserIdleController` 是 asyncio 后台回收任务，`src/octop_browser/install.py:486` 的 `install_chromium_stream` 是异步子进程日志流；三者均为「投递点 → 实际执行入口」静态断链处。

## 1. 后台任务类型全集

| 任务标识 | 触发源 | 间隔 / 超时 | 执行主函数 | 产物落点 |
|---|---|---|---|---|
| `record daemon` | `ensure_daemon()`（`src/octop_browser/record/daemon.py:190`） | 30 次 × 0.1s 就绪轮询；请求超时 5.0s（`:140`） | `RecordDaemon.run`（`:107`） | `daemon.sock`、`daemon.pid` |
| `idle reaper` | `_InternalCDPSession.connect` 后 `start()` | `_CHECK_INTERVAL_SECONDS=60.0`（`src/octop_browser/idle.py:17`） | `BrowserIdleController._run`（`:111`） | 终止本地 Chrome 并注销控制器 |
| `targets poll` | `RecordSession.start`（`src/octop_browser/record/recorder.py:99`） | `asyncio.sleep(0.5)` | `_poll_targets`（`src/octop_browser/record/recorder.py:220`） | 新标签 CDP 客户端与 `page_opened` 事件 |
| `install stream` | `install_browser` MCP 工具 / `make mcp` | 子进程 `verify_chromium` 超时 10s（`src/octop_browser/install.py:245`） | `_stream_subprocess`（`:377`） | `InstallEvent` 日志流 |

## 2. 执行流与并发控制调用树

```text
ensure_daemon (src/octop_browser/record/daemon.py:190)
  ├─ [ping] send_request({"command":"ping"}, timeout=1.0) -> ok 则 alreadyRunning
  └─ [spawn] start_daemon_process (:176) -> Popen([sys.executable,"-m","octop_browser.record.daemon"])
       └─ RecordDaemon.run (:107) -> asyncio.start_unix_server(self.handle, path=daemon.sock)
            └─ handle (:25) 读一行 JSON -> dispatch (:39) -> 写一行 JSON 后关闭连接
RecordDaemon.dispatch "start" (:43)
  ├─ [guard] self.active is not None -> {"ok": False, "error": "A recording is already active"}
  └─ controller.start_in_process(...)-> self.active = session
```

`dispatch` 支持 `ping` / `start` / `stop` / `status` / `shutdown` 五种 `command`（`src/octop_browser/record/daemon.py:41-91`），未知返回 `Unknown command: ...`。`shutdown` 会先 `active.stop(generate_steps=True)` 再 `call_soon(self._close_server)`（`:84-90`），`run` 的 `finally` 清理 socket 与 pid 文件（`:121-129`）。

## 3. 空闲状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> tracking
    tracking --> reaping: idle_for >= timeout_seconds 且 active_commands == 0
    reaping --> retired: terminate_browser 成功
    reaping --> tracking: 停止失败，按 retry_delay 重试
    tracking --> [*]: session close 或进程退出
```

| 状态与机制 | 实现细节 | 源码锚点 |
|---|---|---|
| 控制器共享键 | `(data_dir.resolve(), cdp_host, cdp_port)` 映射 `_controllers` | `src/octop_browser/idle.py:141-150` |
| 活动计数 | `activity_started` / `activity_finished` 增减 `_active_commands` 并刷新 `_last_activity` | `src/octop_browser/idle.py:50-60` |
| 关闭条件 | `idle_timeout_minutes <= 0`、设置 `cdp_ws_url`、或 `cdp_host` 非本地集合时返回 `None` | `src/octop_browser/idle.py:137-139` |
| 立即回收 | `reap_now` 先 `_drop_session` 再 `terminate_browser`，失败设置重试用 `_last_activity` | `src/octop_browser/idle.py:70-96` |

`send_request`（`src/octop_browser/record/daemon.py:140-165`）在 socket 不可达时返回标准 `{"ok": False, "error": "Record daemon is not running. Start it with ..."}`，不泄漏 `[Errno 2]`；`_stream_subprocess`（`src/octop_browser/install.py:377-420`）在 `is_disconnected` 为真时 `proc.kill()` 并终止日志流。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增 daemon `command` 必须同步 `dispatch`（`src/octop_browser/record/daemon.py:39`）、CLI `_run_record`（[`ui-and-cli.md`](ui-and-cli.md)）、MCP `call_tool` 专用分支，以及 [`../integrations/downstream/record-daemon.md`](../integrations/downstream/record-daemon.md) 的请求字典表。
- 修改空闲阈值或本地主机集合要同步 `src/octop_browser/idle.py:17-19`、`src/octop_browser/settings.py:162` 与 [`../contracts/configuration.md`](../contracts/configuration.md)，并跑 `tests/unit/test_idle.py`。
- 独立运行守护进程时 socket/pid 路径来自 `RecordReplaySettings.base_dir`，见 [`data-and-adapter.md`](data-and-adapter.md)；冒烟验证用 `tests/unit/test_record_daemon_client.py`。
