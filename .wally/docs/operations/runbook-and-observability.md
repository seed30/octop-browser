---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [src/octop_browser/record/store.py, src/octop_browser/record/replay.py, src/octop_browser/record/daemon.py, src/octop_browser/cdp/launcher.py, src/octop_browser/install.py, src/octop_browser/session.py]
symbols: [recording_summary, _write_report, _capture_failure_artifacts, is_running, doctor, _tail_stderr, verify_chromium, metrics_summary]
upstream: [contracts/error-codes.md, operations/dev-and-test.md]
downstream: [operations/boundary.md]
---

# 可观测性信号与故障定位决策树

本仓无集中日志服务与健康探针端点；诊断信号来自 `logging`、`ToolResult`/报告字典、录制产物文件与 Chrome stderr 尾部捕获。

## 1. 诊断信号读取入口表

| 信号类别 | 位置 | 核心字段 | 源码锚点 |
|---|---|---|---|
| 动作级指标 | `BrowserSession.metrics_summary()` | `total_actions`、`total_duration_ms`、`total_estimated_tokens`、`errors` | `src/octop_browser/session.py:875-881` |
| 动作钩子 | `HooksMixin._fire` 的 `before_action`/`after_action`/`action_error` | 异常回调走 `logger.exception` | `src/octop_browser/hooks.py:45-53` |
| 录制清单 | `<base>/recordings/<id>/manifest.json` | `status`、`stats.events`、`stats.steps`、`endedAt` | `src/octop_browser/record/store.py:64-80` |
| 录制状态汇总 | `RecordingStore.recording_summary()` | 17 键含 `hasSteps`、`hasSkillDraft`、`latestReplayReport` | `src/octop_browser/record/store.py:135-162` |
| 守护进程状态 | `send_request({"command":"status"})` / `ping` | `ok`、`active`（`recordingId`、`profile`、`startUrl`、`events`） | `src/octop_browser/record/daemon.py:82-83`、`:93-101` |
| 录制就绪检查 | `octop-browser record doctor` | `ok`、`profile`、`cdpPort`、`pageWsUrl` | `src/octop_browser/record/recorder.py:341-348` |
| 回放报告 | `replay-reports/replay_<时间>.json` | `status`、`steps[]`、`verification[]`、`error`、`failureArtifacts` | `src/octop_browser/record/replay.py:35-43`、`:647-657` |
| 失败产物 | `replay-reports/failure_<时间>_<step_id>/` | `reasonPath`、`domSnapshotPath`、`screenshotPath`/`screenshotErrorPath` | `src/octop_browser/record/replay.py:425-467` |
| Chrome 启动诊断 | `_get_ws_url` 抛出的 `RuntimeError` | `returncode` 与 stderr 尾部（≤4096 字节） | `src/octop_browser/cdp/launcher.py:374-380`、`:401-417` |
| 安装诊断 | `install_browser` 的 `OK/FAILED` 文本 + 日志行 | `done`、`success`、`error` | `src/octop_browser/install.py:613-620` |

## 2. 症状 → 根因定位与修复决策树

## 症状 A：动作报 `Ref '...' not found` 或点击落到旧元素

1. 确认最近是否发生 `navigate` / `go_back` / `go_forward` / `reload` / `switch_tab`：这些路径应调 `ref_cache.invalidate()`（`src/octop_browser/actions/navigate.py:28`、`src/octop_browser/session.py:141`）。
2. 重新执行 `dom-tree --level structured` 生成新 ref（`src/octop_browser/dom/builder.py:160-184`）。
3. 若仍失败，检查是否使用了 `BROWSER_USE_CDP_WS_URL` 直连：该模式禁止切页（`src/octop_browser/session.py:107-110`）。

## 症状 B：`Chrome did not start ... after N attempts.` 或 `Chrome exited immediately`

1. 读 `RuntimeError` 附带的 stderr 尾部（`_tail_stderr`，`src/octop_browser/cdp/launcher.py:401-417`），定位缺库、`--no-sandbox` 需求或无 DISPLAY。
2. 检查 `BROWSER_USE_CHROME_BIN`、`PLAYWRIGHT_BROWSERS_PATH` 与 `find_chrome()` 四级查找顺序（`src/octop_browser/cdp/launcher.py:150-187`）。
3. 若错误含 `returncode=21` 或 `ProcessSingleton`，走 `recover_profile` 的目录迁移重试（`src/octop_browser/cdp/launcher.py:583-613`）。
4. 用 `octop-browser install-browser` 或 `make install` 后 `verify_chromium`（`src/octop_browser/install.py:230-272`）确认二进制可执行。

## 症状 C：录制无事件或守护命令返回 `ok=False`

1. `record status` / `ping` 判断守护进程是否存活（`src/octop_browser/record/daemon.py:168-173`）；未运行则 `record daemon-start`。
2. 核对 `BROWSER_RECORD_MAX_EVENT_BYTES` 与 `BROWSER_RECORD_MAX_EVENTS_PER_SECOND`：超限事件被静默丢弃（`src/octop_browser/record/recorder.py:264-268`）。
3. 检查注入脚本路径 `src/octop_browser/record/injected/recorder.js` 是否被打包读取（`:152-163`）。
4. 错误字典逐项对照 [`../integrations/downstream/record-daemon.md`](../integrations/downstream/record-daemon.md)。

## 症状 D：回放 `status=failed` 或 `matchedBy=not-found`

1. 读报告 `steps[]` 中首个 failed 项的 `error` 与 `failureArtifacts`（`src/octop_browser/record/replay.py:272-280`）。
2. 打开 `dom_snapshot.json` 对照 `match_target` 的评分阈值 45（`src/octop_browser/record/matcher.py:60-62`）与 `selectorCandidates`。
3. 检查 `target_map` 的录制/运行期 id 映射与 `_switch_for_step_target`（`src/octop_browser/record/replay.py:307-327`）。
4. 若 `verification` failed，按 `url_contains`/`text_contains` 等六类条件定位（`:329-423`）。

## 症状 E：截图报 `message too big` 或空数据

1. 确认 `BROWSER_USE_CDP_MAX_MESSAGE_SIZE`（默认 33554432，设 0 取消上限，`src/octop_browser/settings.py:171-177`）。
2. `full_page=True` 会产生巨型 PNG，优先视口截图（`src/octop_browser/actions/capture.py:150-168`）。

## 8. 信号与门禁联动

`make test` 的覆盖率报告与 CI 矩阵是唯一自动化门禁（[`dev-and-test.md`](dev-and-test.md)）；运行时异常不会中断进程，只经 `_error_result` / `ok=False` 包络回传，见 [`../contracts/error-codes.md`](../contracts/error-codes.md)。仓库外黑盒与静态分析局限见 [`boundary.md`](boundary.md)。
