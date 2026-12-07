---
kind: workflow
scope: WF-02
status: draft
origin: generated
source_paths: [src/octop_browser/record/recorder.py, src/octop_browser/record/daemon.py, src/octop_browser/record/privacy.py, src/octop_browser/record/store.py, src/octop_browser/cli.py]
symbols: [RecordController.start_in_process, RecordSession.start, _on_binding_called, _append, redact_event, RecordDaemon.dispatch, RecordingStore.append_event]
upstream: [business/index.md, contracts/api/cli-commands.md]
downstream: [business/semantic-steps-flow.md, integrations/downstream/record-daemon.md]
---

# `WF-02` · 浏览器录制采集与事件落盘

`record start` 或 `browser_record_start` 触发；通过独立守护进程持有 `RecordSession`，注入 JS 采集器把页面交互经 `Runtime.bindingCalled` 回传，最终产物是 `manifest.json` 与 `events.jsonl`。

## 1. 符号级端到端执行调用树

```text
Trigger: octop-browser record start -> src/octop_browser/cli.py:557 _run_record
  ├─ [guard: duration>0] :558-571 PrivacySettings -> controller.start_in_process -> sleep -> session.stop
  └─ [default] :573 ensure_daemon() -> :577 send_request({"command":"start",...})
       └─ src/octop_browser/record/daemon.py:43 dispatch("start")
            ├─ [guard] self.active is not None -> "A recording is already active" (:44)
            ├─ PrivacySettings(input_policy=privacy, url_query_policy="mask-sensitive") (:50)
            └─ src/octop_browser/record/recorder.py:350 start_in_process
                 ├─ [1] _attach (:331) -> launch_or_attach / get_page_ws_url
                 ├─ [2] Runtime.evaluate 取页面 url/title (:359-366)
                 ├─ [3] _recording_id (:43) + RecordingManifest (:368-377) + store.create (:378)
                 └─ [4] RecordSession.start (:83) -> _install_on_client (:165) 注入 recorder.js
事件回流: Runtime.bindingCalled -> _on_binding_called (:256) -> _append (:240) -> store.append_event
```

## 2. 分阶段业务规则与分支判定表

| 阶段 | 负责函数 | 精确条件 / 阈值 | 命中行为 | 副作用 |
|---|---|---|---|---|
| 活跃互斥 | `src/octop_browser/record/daemon.py:44-49` | `self.active is not None` | 返回 `A recording is already active` 并附 `active` 信息 | 不新建会话 |
| 隐私策略构造 | `src/octop_browser/record/daemon.py:50-54` | `privacy` 默认 `mask-sensitive`；`screenshots` 默认 `off` | `url_query_policy` 服务端固定 `mask-sensitive` | 决定 `redact_event` 行为 |
| 事件大小 / 频率 | `src/octop_browser/record/recorder.py:264-268` | `len(raw.encode("utf-8")) > max_event_bytes`（默认 65536）或 `_rate_limit_ok()` 超 100/s | 直接丢弃事件 | 不写 JSONL |
| nonce 校验 | `src/octop_browser/record/recorder.py:273-277` | `payload.get("nonce") != self.nonce` 或 `event` 非 dict | 丢弃 | 无 |
| URL 脱敏 | `src/octop_browser/record/privacy.py:27-40` | 查询键在 `URL_KEYS`（11 个）中 | 值替换为 `***` | 改写 `page.url`、`url`、`urlBefore`、`urlAfter` |
| 输入脱敏 | `src/octop_browser/record/privacy.py:74-80` | `mask-all` 或 `mask-sensitive` 且 `is_sensitive_target` 命中 `SENSITIVE_RE` | `value` 置 `{{sensitive_value}}`，`redacted=True` | 事件字典改写 |
| 标签轮询 | `src/octop_browser/record/recorder.py:220-230` | 每 0.5s `_attach_known_targets` | 新 target 注入脚本并写 `page_opened` 事件（`:209-218`） | 新增 CDPClient |
| 停止 | `src/octop_browser/record/recorder.py:101-134` | `generate_steps=True` | 状态置 `stopped`，写 `ended_at`，联动语义化与技能生成 | 落 `steps.json`、`draft.skill.md` |

`_append`（`src/octop_browser/record/recorder.py:240-254`）为每条事件注入 `seq`、`recordingId`、`receivedAt` 三个键，脱敏后 `store.append_event`（`src/octop_browser/record/store.py:82-86`）追加并 `flush()`，最后 `manifest.stats.events += 1` 且原子重写 manifest。

## 3. 状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> recording
    recording --> stopped: daemon stop / duration 到期 / shutdown
    stopped --> failed: 生成步骤或写盘异常
    recording --> failed: CDP 连接不可恢复
    stopped --> [*]: active 清空并关闭客户端
```

`RecordingStatus` 字面量集合为 `recording` / `stopped` / `failed`（`src/octop_browser/record/models.py:9`）；`RecordDaemon.dispatch("stop")` 在 `await self.active.close()` 后把 `active` 与 `active_name` 置 None（`src/octop_browser/record/daemon.py:73-81`），保证同一时刻只有一个活跃录制。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 检测条件 | 保护 / 回滚动作 |
|---|---|---|
| 重复 start | `src/octop_browser/record/daemon.py:44` | 返回已有 `active` 信息，不覆盖在途录制 |
| stop 指定错误 id | `src/octop_browser/record/daemon.py:67-72` | 返回 `Active recording is ..., not ...`，不误停 |
| 守护进程不可达 | `src/octop_browser/record/daemon.py:152-159` | 返回可操作提示而非 `[Errno 2]` 原始异常 |
| 注入脚本失败 | `src/octop_browser/record/recorder.py:169-175` | `Runtime.addBinding` 用 `suppress(Exception)`；`Page.addScriptToEvaluateOnNewDocument` 与 `Runtime.evaluate` 双路注入 |
| 采集器轮询异常 | `src/octop_browser/record/recorder.py:203-206` | 关闭并跳过该 target，不影响其他标签 |
| 进程内 duration 分支 | `src/octop_browser/cli.py:567-571` | `await session.stop(generate_steps=True, ...)` 后 `await session.close()` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 入向参数：`src/octop_browser/cli.py:346-388` 与 [`../contracts/api/mcp-tools.md`](../contracts/api/mcp-tools.md) 的录制工具 Schema。
2. 请求字典：[`../integrations/downstream/record-daemon.md`](../integrations/downstream/record-daemon.md) 与 `src/octop_browser/record/daemon.py:39`。
3. 事件结构：`src/octop_browser/record/injected/recorder.js` 的 `emit`、`src/octop_browser/record/semantic.py:353` 白名单、[`domain-models/recording-artifacts.md`](domain-models/recording-artifacts.md)。
4. 必跑回归：`uv run pytest tests/unit/test_record_replay_store_skill.py tests/unit/test_record_daemon_client.py -q`，完整链路见 [`../operations/dev-and-test.md`](../operations/dev-and-test.md)。
