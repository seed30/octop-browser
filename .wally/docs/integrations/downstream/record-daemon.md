---
kind: downstream-contract
scope: record-daemon-unix-socket
status: draft
origin: generated
source_paths: [src/octop_browser/record/daemon.py, src/octop_browser/cli.py, src/octop_browser/mcp_server.py]
symbols: [send_request, is_running, ensure_daemon, RecordDaemon.dispatch, RecordDaemon.handle, _active_info]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：录制守护进程（Unix Socket JSON 行协议）

`src/octop_browser/record/daemon.py:140` 的 `send_request` 是 CLI 与 MCP 侧唯一的守护进程客户端；`RecordDaemon.handle`（`:25`）按「一行 JSON 请求 → 一行 JSON 响应」工作，服务端在本仓内（`python -m octop_browser.record.daemon`），但属于**独立进程**，静态调用图在此断链。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 客户端封装 | `asyncio.open_unix_connection(str(socket_path()))` | `src/octop_browser/record/daemon.py:149-151` |
| socket / pid 路径 | `settings.base_dir / "daemon.sock"` / `"daemon.pid"` | `src/octop_browser/record/daemon.py:132-137` |
| 请求/响应帧 | `json.dumps(..., ensure_ascii=False) + "\n"`；`reader.readline()` 读一行 | `src/octop_browser/record/daemon.py:160-165`、`:29-34` |
| 超时 | `send_request(timeout=5.0)`；`is_running` 用 `timeout=1.0` | `src/octop_browser/record/daemon.py:140`、`:170` |
| 公共成功判定 | 响应字典 `ok` 为真；失败包络 `{"ok": False, "error": str}` | `src/octop_browser/record/daemon.py:33`、`:91` |
| 进程启动 | `Popen([sys.executable, "-m", "octop_browser.record.daemon"], start_new_session=True)` | `src/octop_browser/record/daemon.py:176-187` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用点 | 所属流程 | 调用点锚点 |
|---|---|---|---|
| `send_request({"command":"stop"})` | CLI `_run_record` 的 `stop` / `daemon-stop` 分支 | [`../../business/record-capture-flow.md`](../../business/record-capture-flow.md) | `src/octop_browser/cli.py:545-556` |
| `send_request({"command":"status"})` | CLI `record status`、MCP `browser_record_status` | [`../../business/record-capture-flow.md`](../../business/record-capture-flow.md) | `src/octop_browser/cli.py:547` |
| `ensure_daemon` + `start` | CLI `record start`（无 duration）、MCP `browser_record_start` | [`../../business/record-capture-flow.md`](../../business/record-capture-flow.md) | `src/octop_browser/cli.py:573-585` |
| `send_request({"command":"shutdown"})` | CLI `record daemon-stop` | [`../../architecture/async-job-worker.md`](../../architecture/async-job-worker.md) | `src/octop_browser/cli.py:545` |
| `send_request` 间接 | MCP `call_tool` 的 `browser_record_stop` | [`../../contracts/api/mcp-tools.md`](../../contracts/api/mcp-tools.md) | `src/octop_browser/mcp_server.py:416` |

## 3. 逐命令请求字典与响应解包契约

### 3.1 `ping` → `{"command": "ping"}`

| 请求键 | 类型 | 必填 | 默认值 | 组装位置 |
|---|---|---|---|---|
| `command` | `str` | 是 | `ping` | `src/octop_browser/record/daemon.py:170` |

| 响应键 | 类型 | 解包规则 | 解包行号 |
|---|---|---|---|
| `ok` | `bool` | `is_running` 取 `bool(response.get("ok"))` | `src/octop_browser/record/daemon.py:171` |
| `active` | `dict`/`null` | `_active_info()` 的 5 键结构 | `src/octop_browser/record/daemon.py:42`、`:93-101` |

### 3.2 `start` → 完整请求字典（`src/octop_browser/record/daemon.py:43-63`）

```json
{"command": "start", "profile": "default", "name": "demo", "privacy": "mask-sensitive", "screenshots": "off"}
```

| 请求键 | 类型 | 必填 | 默认值 / 固定值 | 值来源与转换 | 组装行号 |
|---|---|---|---|---|---|
| `command` | `str` | 是 | `start` | CLI 常量 | `src/octop_browser/cli.py:579` |
| `profile` | `str` | 否 | `default` | `request.get("profile", "default")` | `src/octop_browser/record/daemon.py:56` |
| `name` | `str`/null | 否 | `None` | `request.get("name")`；CLI `--name` | `src/octop_browser/cli.py:581` |
| `privacy` | `str` | 否 | `mask-sensitive` | CLI `--privacy` choices `none/mask-sensitive/mask-all`；转成 `PrivacySettings.input_policy` | `src/octop_browser/record/daemon.py:50-54` |
| `screenshots` | `str` | 否 | `off` | CLI 固定传 `"off"`，转成 `screenshot_policy` | `src/octop_browser/cli.py:583` |
| `url_query_policy` | `str` | 固定 | `mask-sensitive` | 服务端硬编码，不接受上游传入 | `src/octop_browser/record/daemon.py:52` |

| 响应键 | 类型 | 解包与消费规则 | 解包行号 |
|---|---|---|---|
| `ok` | `bool` | `start_in_process` 返回字典含 `ok` | `src/octop_browser/record/recorder.py:389-395` |
| `recordingId` | `str` | CLI/MCP 直接回显给用户 | `src/octop_browser/cli.py:606` |
| `store` | `str` | 录制目录绝对路径 | `src/octop_browser/record/recorder.py:392` |
| `startUrl` | `str` | manifest 的 `target.start_url` | `src/octop_browser/record/recorder.py:393` |
| `daemon` | `bool` | 服务端固定追加 `True` | `src/octop_browser/record/daemon.py:62` |

### 3.3 `stop` → 完整请求字典（`src/octop_browser/record/daemon.py:64-81`）

| 请求键 | 类型 | 必填 | 默认值 | 值来源 | 组装行号 |
|---|---|---|---|---|---|
| `command` | `str` | 是 | `stop` | 常量 | `src/octop_browser/cli.py:551` |
| `recording_id` | `str`/null | 否 | `None` | CLI `--recording-id`；服务端与 `active.manifest.recording_id` 比对 | `src/octop_browser/cli.py:552` |
| `generate_steps` | `bool` | 否 | `True` | CLI `not args.no_generate_steps`；MCP `arguments.get("generate_steps", True)` | `src/octop_browser/cli.py:553` |
| `name` | `str`/null | 否 | `self.active_name` | CLI `--name` 或服务端回退 | `src/octop_browser/record/daemon.py:75` |

| 响应键 | 类型 | 解包规则 | 解包行号 |
|---|---|---|---|
| `ok` | `bool` | 服务端固定覆写 `True` | `src/octop_browser/record/daemon.py:80` |
| `recordingId`, `events`, `steps`, `stepsPath`, `skillDraft` | `str`/`int` | `RecordSession.stop` 的结果字典合并 | `src/octop_browser/record/recorder.py:113-133` |

### 3.4 `status` / `shutdown` 与错误字典

| 命令 | 请求键 | 响应键 | 触发条件 | 行号 |
|---|---|---|---|---|
| `status` | `command` | `ok`, `active` | 始终 `ok=True` | `src/octop_browser/record/daemon.py:82-83` |
| `shutdown` | `command` | `ok`, `shutdown` | 有活跃录制则先生成 steps 再关服务 | `src/octop_browser/record/daemon.py:84-90` |
| 未知命令 | `command` | `ok=False`, `error="Unknown command: ..."` | 默认分支 | `src/octop_browser/record/daemon.py:91` |
| 重复 start | `command="start"` | `ok=False`, `error="A recording is already active"`, `active` | `self.active is not None` | `src/octop_browser/record/daemon.py:44-49` |
| 重复 stop | `command="stop"` | `ok=False`, `error="No active recording"` | `self.active is None` | `src/octop_browser/record/daemon.py:65-66` |
| id 不匹配 | `command="stop"` | `ok=False`, `error="Active recording is ..., not ..."` | `rec_id != active.manifest.recording_id` | `src/octop_browser/record/daemon.py:67-72` |
| 守护进程未启动 | 任意 | `ok=False`, `error="Record daemon is not running. Start it with ..."`. | `OSError` / `asyncio.TimeoutError` | `src/octop_browser/record/daemon.py:152-159` |
| 就绪超时 | — | `ok=False`, `error="Daemon did not start"`, `pid`, `socket` | 30 次 × 0.1s ping 均失败 | `src/octop_browser/record/daemon.py:194-198` |

`_active_info` 的 5 个键为 `recordingId`、`profile`、`startUrl`、`events`（`src/octop_browser/record/daemon.py:93-101`）；CLI `_run_record` 与 MCP `call_tool` 都以 `str(data)` 形式回显整个字典，不做字段级解析（`src/octop_browser/mcp_server.py:399`）。

## 4. 共变耦合与修改清单（Co-Change Playbook）

- 新增 `command` 必须同步 `RecordDaemon.dispatch`（`src/octop_browser/record/daemon.py:39`）、CLI `_run_record`（`src/octop_browser/cli.py:537`）、MCP `call_tool`（`src/octop_browser/mcp_server.py:391`）与本页第 3 节字典表。
- 修改 `privacy` 取值集合要同步 CLI `--privacy` choices（`src/octop_browser/cli.py:361-365`）、`PrivacySettings`（[`../../business/domain-models/recording-artifacts.md`](../../business/domain-models/recording-artifacts.md)）与 `tests/unit/test_record_daemon_client.py`。
- 特殊协议陷阱：协议是**单行 JSON**，请求体含换行会截断；`handle` 每次连接只处理一行并立即关闭 writer（`src/octop_browser/record/daemon.py:29-37`）。
