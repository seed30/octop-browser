---
kind: component
scope: record-replay-engine
status: draft
origin: generated
source_paths: [src/octop_browser/record/recorder.py, src/octop_browser/record/semantic.py, src/octop_browser/record/replay.py, src/octop_browser/record/matcher.py, src/octop_browser/record/skill_generator.py]
symbols: [RecordController, RecordSession, SemanticProcessor, ReplayRunner, match_target, SkillGenerator]
upstream: [architecture/async-job-worker.md, business/semantic-steps-flow.md]
downstream: [business/domain-models/recording-artifacts.md, integrations/index.md]
---

# 录制 / 语义化 / 回放引擎

`src/octop_browser/record/recorder.py:304` 的 `RecordController` 负责采集，`src/octop_browser/record/semantic.py:333` 的 `SemanticProcessor` 把事件流压成语义步骤，`src/octop_browser/record/replay.py:21` 的 `ReplayRunner` 用 `browser_tool` 重放；三者通过 `events.jsonl` → `steps.json` → `draft.skill.md` → `replay_*.json` 的磁盘契约串联。

## 1. 引擎核心不变量

1. **nonce + 绑定名双校验**：`RecordSession.__init__` 生成 `__hbr_emit_<hex>` 绑定名与 `secrets.token_urlsafe(32)` nonce（`src/octop_browser/record/recorder.py:72-73`）；`_on_binding_called`（`:256-286`）丢弃 name 不匹配、nonce 不匹配、`kind` 非字符串的事件。
2. **采集上限 fail-closed**：单事件超过 `max_event_bytes` 或 `_rate_limit_ok()` 超 `max_events_per_second` 直接丢弃（`:264-268`），不写残缺 JSON 行。
3. **事件按 seq 排序**：`SemanticProcessor.__init__`（`src/octop_browser/record/semantic.py:334-336`）对 `events` 按 `int(e.get("seq", 0))` 排序后才处理。
4. **回放不绕过动作入口**：`ReplayRunner` 全部经 `browser_tool(...)`（如 `src/octop_browser/record/replay.py:56`、`:120`），不直接创建 `CDPClient`。

## 2. 核心管线与符号职责

```text
RecordController.start_in_process (src/octop_browser/record/recorder.py:350)
  ├─ [1] _attach -> launch_or_attach / get_page_ws_url (:331-339)
  ├─ [2] Runtime.evaluate 取 url/title -> RecordingManifest (:359-377)
  ├─ [3] store.create + RecordSession.start -> 注入 recorder.js (:152-180)
  └─ [4] _on_binding_called -> redact_event -> store.append_event (:240-254)
RecordSession.stop (:101) -> SemanticProcessor.process -> write_steps -> SkillGenerator.generate
ReplayRunner.run (src/octop_browser/record/replay.py:25) -> 逐步 browser_tool -> _write_report (:647)
```

| 核心符号 | 源码锚点 | 关键状态 / 阈值 | 职责 |
|---|---|---|---|
| `RecordSession` | `src/octop_browser/record/recorder.py:54-81` | `_clients`、`_baseline_target_ids`、`_poll_task`、`seq` | 多标签注入、`Page.frameNavigated` 监听、`/json` 轮询（`:220-230`，间隔 0.5s） |
| `SemanticProcessor._filter_events` | `src/octop_browser/record/semantic.py:353-370` | 14 种允许 `kind` 字面量 | 白名单过滤，其余事件不进入步骤 |
| `match_target` | `src/octop_browser/record/matcher.py:19-62` | 评分 `selector=80`、`id=70`、`nameAttr=60`、`name=50`、`role=25`；阈值 `>=45` | 结构化 DOM 元素打分匹配 |
| `SkillGenerator.generate` | `src/octop_browser/record/skill_generator.py:32-99` | `_slug` 名称、目标定位优先级 5 档 | 生成带 frontmatter 的 SKILL.md |
| `ReplayRunner._run_verification` | `src/octop_browser/record/replay.py:329-423` | `url_contains`/`text_contains`/`selector_exists`/`title_contains`/`element_text_contains`/`input_value_equals` | 六类验证条件，未知类型标 `Unsupported verification` |

## 3. 精确规则与降级分支

- `_var_for`（`src/octop_browser/record/semantic.py:122-170`）把 `{{...}}` 敏感值映射为 `sensitive_value`/`secret`，邮箱为 `email`，含 `search`/`query`/`百度`/`搜` 或查询键命中 `{q, wd, word, query, search, keyword, keywords}` 时记为 `query`，`date` 记为 `date`，其余用 `_stable_input_name` 生成变量名；重名加 `_2` 后缀。
- `_is_low_signal_result_click`（`:277-316`）：交互角色/标签一律保留；否则文本长度 `>= 160` 或全为 `nth-of-type` 选择器的容器点击被判低信号丢弃。
- `_attach_navigation_expectations`（`:626-648`）把紧跟 click/press/submit 的 `navigate` 合并为前一步的 `expect`（`urlAfter` + `_path_hint` 得到 `urlContains`），并 `_coalesce_scrolls` 只保留最后一个连续滚动。
- 回放目标匹配失败时依次尝试 `_fallback_dom_action`（`src/octop_browser/record/replay.py:469-497`）：`selectorCandidates`/`xpath` 拼 JS → click 且含 `bbox` 时按中心坐标点击；仍失败则 `_capture_failure_artifacts`（`:425-467`）落 `reason.txt`、`dom_snapshot.json`、`screenshot.png`。
- `navigate` 步骤命中 `is_transient_auth_or_risk_url` 时标 `skipped` 与 `reason="transient_auth_or_risk_redirect"`（`:210-219`）；`_resolve_url`（`:606-617`）对百度 `wd`、google/bing `q` 用新 `query` 输入覆盖查询参数。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增事件 `kind`：同步 `src/octop_browser/record/semantic.py:354` 白名单、`_build_steps` 分支、`SkillGenerator._workflow_md`（`src/octop_browser/record/skill_generator.py:113`）与注入脚本 `src/octop_browser/record/injected/recorder.js` 的 `emit`。
2. 修改 `steps.json` 字段：同步 [`../business/domain-models/recording-artifacts.md`](../business/domain-models/recording-artifacts.md)、`store.write_steps` 与回放读取路径，并跑 `tests/unit/test_record_replay_semantic.py`、`tests/unit/test_record_replay_replay_runner.py`。
3. 调整匹配阈值或评分：必须回归 `tests/unit/test_record_replay_semantic.py` 与 `tests/integration/test_record_replay_e2e.py`，详见 [`../operations/dev-and-test.md`](../operations/dev-and-test.md)。
4. 变更报告字典键会影响 `RecordingStore.recording_summary` 的 `latestReplayReport` 展示，见 [`data-and-adapter.md`](data-and-adapter.md)。
