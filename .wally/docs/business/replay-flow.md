---
kind: workflow
scope: WF-04
status: draft
origin: generated
source_paths: [src/octop_browser/record/replay.py, src/octop_browser/record/matcher.py, src/octop_browser/record/store.py, src/octop_browser/cli.py]
symbols: [ReplayRunner.run, _run_verification, _capture_failure_artifacts, _fallback_dom_action, _resolve_url, _write_report, match_target]
upstream: [business/semantic-steps-flow.md, contracts/api/cli-commands.md]
downstream: [business/domain-models/recording-artifacts.md, operations/runbook-and-observability.md]
---

# `WF-04` · 语义步骤回放、匹配降级与验证报告

`replay run --input key=value` 或 `browser_replay_run` 触发；逐步调用 `browser_tool` 复现录制动作，输出 `status=passed|failed` 的报告字典并落 `replay_<时间>.json`。

## 1. 符号级端到端执行调用树

```text
Trigger: ReplayRunner().run(recording_id, profile, inputs) -> src/octop_browser/record/replay.py:25
  ├─ [1] store.read_steps (:31) -> 空步骤抛 "Recording has no replayable steps" (:46)
  ├─ [2] for step in steps_doc.steps (:47)
  │    ├─ open -> browser_tool("navigate", url=_resolve_url(...)) (:56)
  │    ├─ new_tab -> browser_tool("new_tab", url=..., force_new=True) (:68) 并写 target_map
  │    ├─ click/fill/select/set_checked -> _switch_for_step_target (:88)
  │    │    -> browser_tool("dom_tree", level="structured") (:112)
  │    │    -> match_target(step.target, dom.content) (:117)
  │    │    -> 命中 ref 走对应动作；未命中 _fallback_dom_action (:155)
  │    ├─ press -> browser_tool("press", key=...) (:201)
  │    ├─ navigate -> 风控 URL 标 skipped 或 switch_tab + navigate (:208-240)
  │    ├─ scroll_to -> browser_tool("eval_js", window.scrollTo(...)) (:259)
  │    └─ expect.urlContains -> browser_tool("wait", timeout_ms=10000) (:189-199)
  ├─ [3] for/else 成功分支 -> _run_verification (:285-290)
  ├─ [4] 任一步 failed -> _capture_failure_artifacts 后 break (:272-280)
  └─ [5] _write_report (:296) -> replay-reports/replay_*.json
```

## 2. 分阶段业务规则与分支判定表

| 阶段 | 负责函数 | 精确条件 / 阈值 | 命中行为 | 副作用 |
|---|---|---|---|---|
| 目标打分 | `src/octop_browser/record/matcher.py:19-62` | 评分 `selector=80`、`id=70`、`nameAttr=60`、`name=50`、`role=25`、部分名=20；`best[0] >= 45` | 返回 `ref` 与 `matchedBy`；否则 `not-found` | 无 |
| 变量替换 | `src/octop_browser/record/replay.py:566-570` | 值形如 `{{key}}` | 取 `inputs.get(key, "")`，缺失填空串 | 影响 fill/select 文本 |
| URL 变量与查询覆盖 | `src/octop_browser/record/replay.py:606-645` | 存在 `query` 输入且主机含 `baidu.`/`google.`/`bing.` | 百度 `wd`、google/bing `q` 用 `quote_plus(query)` 覆盖 | 改写目标 URL |
| 风控重定向 | `src/octop_browser/record/replay.py:210-219` | `is_transient_auth_or_risk_url(url)` | `status="skipped"`, `reason="transient_auth_or_risk_redirect"` | 不导航 |
| 切页对齐 | `src/octop_browser/record/replay.py:307-327` | `target_map` 有记录的 recorded id | 每次都 `switch_tab`，注释说明防止浏览器焦点漂移 | 更新 `current_recorded_target` |
| 选择器降级 | `src/octop_browser/record/replay.py:469-497` | `selectorCandidates` 或 `xpath` 存在 | 拼 `_selector_xpath_js` 走 `eval_js`；click 且有 `bbox` 时按中心坐标点击 | `matchedBy` 置 `selector/xpath` 或 `bbox` |
| 等待与验证 | `src/octop_browser/record/replay.py:189-199`、`:329-423` | `timeout_ms=10000`；六类 `verification` 类型 | `wait`/`eval_js` 结果映射 passed/failed，未知类型标 `skipped` | 写 `report["verification"]` |
| 无可执行步骤 | `src/octop_browser/record/replay.py:282-284` | 全部步骤被 skipped | 抛 `Recording has no executable steps` | 报告 status=failed |

`_run_verification` 支持 `url_contains`、`text_contains`、`selector_exists`（走 `wait`）、`title_contains`、`element_text_contains`、`input_value_equals`（走 `eval_js` + `_truthy_js_content`）；任一项 failed 即 `break` 并把 `report["error"]` 置为对应信息（`:417-422`）。

## 3. 报告状态与产物约束

```mermaid
stateDiagram-v2
    [*] --> running
    running --> passed: 全部步骤通过且验证通过
    running --> failed: 步骤失败 / 匹配失败 / 验证失败 / 异常
    running --> skipped: 单步风控重定向或未识别步骤
    failed --> [*]: 落 failure 目录与报告
    passed --> [*]: 落 replay_*.json
```

报告字典固定键包括 `recordingId`、`startedAt`、`status`、`inputs`、`stepsLoaded`、`steps`、`verification`、`endedAt`、`reportPath`（`src/octop_browser/record/replay.py:35-43`、`:291-297`）；失败时追加 `error` 与 `failureArtifacts`（`:273-278`）。CLI 以 `data.get("status") == "passed"` 决定退出码（`src/octop_browser/cli.py:623`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 检测条件 | 保护 / 回滚动作 |
|---|---|---|
| DOM 快照失败 | `src/octop_browser/record/replay.py:115-116` | 抛 `Could not get DOM snapshot`，外层捕获写 failed 报告 |
| 目标匹配失败 | `src/octop_browser/record/replay.py:158-180` | 先降级 JS/坐标，仍失败落 `reason.txt`、`dom_snapshot.json`、`screenshot.png` 后 break |
| 切页失败 | `src/octop_browser/record/replay.py:94-108` | 同上抓失败产物并置 status=failed 后 break |
| 回放异常 | `src/octop_browser/record/replay.py:292-295` | 捕获所有异常写 `error` 与 `endedAt`，不抛到 CLI |
| 截图失败 | `src/octop_browser/record/replay.py:463-466` | 写 `screenshot_error.txt` 并登记 `screenshotErrorPath` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增 `step.kind`：同步 [`semantic-steps-flow.md`](semantic-steps-flow.md)、`SkillGenerator._workflow_md`（`src/octop_browser/record/skill_generator.py:113`）与本页执行分支。
2. 修改匹配评分/阈值：`src/octop_browser/record/matcher.py:33-61` 与 `tests/unit/test_record_replay_replay_runner.py`。
3. 报告键变化影响 `RecordingStore.recording_summary`（`src/octop_browser/record/store.py:135-162`）与 [`../operations/runbook-and-observability.md`](../operations/runbook-and-observability.md)。
4. 必跑闭环：`uv run pytest tests/integration/test_record_replay_e2e.py -v`（需 Chrome），映射见 [`../operations/dev-and-test.md`](../operations/dev-and-test.md)。
