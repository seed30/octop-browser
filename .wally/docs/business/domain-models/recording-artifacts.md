---
kind: domain-model
scope: recording-artifacts
status: draft
origin: generated
source_paths: [src/octop_browser/record/models.py, src/octop_browser/record/store.py, src/octop_browser/record/semantic.py]
symbols: [RecordingManifest, RecordingTarget, RecordingStats, PrivacySettings, TargetDescriptor, SemanticStep, StepsDocument, RecordingStore]
upstream: [business/domain-models/index.md, business/record-capture-flow.md]
downstream: [architecture/record-engine.md, business/replay-flow.md]
---

# 录制产物实体：`RecordingManifest` 与 `StepsDocument`

录制域模型由 `src/octop_browser/record/models.py` 的 Pydantic 类定义，权威写入方是 `src/octop_browser/record/store.py:14` 的 `RecordingStore`，读取消费方是 `SemanticProcessor` 与 `ReplayRunner`；全部字段以 `by_alias=True` 的 camelCase 别名落盘。

## 1. 精确字段字典

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举与约束 | 定义锚点 |
|---|---|---|---|---|
| `schemaVersion` | `str` | `"1.0"` | `RecordingManifest` 与 `StepsDocument` 共用 | `src/octop_browser/record/models.py:33`、`:81` |
| `recordingId` | `str` | 必填 | 形如 `rec_YYYYmmdd_HHMMSS_<6位hex>`（`src/octop_browser/record/recorder.py:43-44`） | `src/octop_browser/record/models.py:34`、`:82` |
| `status` | `RecordingStatus` | `"recording"` | `recording` / `stopped` / `failed` | `src/octop_browser/record/models.py:9`、`:35` |
| `createdAt` / `endedAt` | `str` / `str?` | 必填 / `None` | UTC ISO-8601（`src/octop_browser/record/recorder.py:39-40`） | `src/octop_browser/record/models.py:36-37` |
| `profile` | `str` | `"default"` | 映射到 Chrome user-data-dir | `src/octop_browser/record/models.py:38` |
| `target` | `RecordingTarget` | 默认工厂 | `targetId?`, `startUrl`, `endUrl?`, `title` | `src/octop_browser/record/models.py:20-24`、`:39` |
| `privacy` | `PrivacySettings` | 默认工厂 | `inputPolicy` 与 `urlQueryPolicy` 取 `none/mask-sensitive/mask-all`；`screenshotPolicy` 取 `off/on-error/on-step-or-error/every-event` | `src/octop_browser/record/models.py:10-17`、`:40` |
| `stats` | `RecordingStats` | 默认工厂 | `events`、`steps` 均为 int | `src/octop_browser/record/models.py:27-29`、`:41` |
| `startUrl` | `str` | `""` | `StepsDocument` 的起始页 | `src/octop_browser/record/models.py:83` |
| `inputs` | `list[dict]` | `[]` | `name`、`kind`、`required`、`example`（`src/octop_browser/record/semantic.py:167-170`） | `src/octop_browser/record/models.py:84` |
| `steps` | `list[SemanticStep]` | `[]` | `id`=`step_001` 形式；`kind` 见下表 | `src/octop_browser/record/models.py:69-77`、`:85` |
| `verification` | `list[dict]` | `[]` | 当前仅产出 `{"type":"url_contains","value":...}` | `src/octop_browser/record/models.py:86`、`src/octop_browser/record/semantic.py:665-669` |

`SemanticStep` 的键集合为 `id`、`kind`、`description`(默认 `""`)、`url?`、`target?`、`value?`、`key?`、`expect?`（`src/octop_browser/record/models.py:69-77`）。`TargetDescriptor`（`:46-66`）额外携带 `accessibleName`、`nameAttr`、`testId`、`selectorCandidates`、`xpath`、`bbox`、`visible`、`enabled`，并设 `extra="allow"` 容忍注入脚本新增键。

## 2. `kind` 字面量与消费分支

| `step.kind` | 产生位置 | 回放执行分支 | 技能文档渲染 |
|---|---|---|---|
| `open` | `src/octop_browser/record/semantic.py:403-410` | `src/octop_browser/record/replay.py:53-65` | `src/octop_browser/record/skill_generator.py:116-119` |
| `navigate` / `new_tab` | `src/octop_browser/record/semantic.py:434-441`、`:534-590` | `src/octop_browser/record/replay.py:66-83`、`:208-240` | `src/octop_browser/record/skill_generator.py:159-164` |
| `click` | `src/octop_browser/record/semantic.py:470-477` | `src/octop_browser/record/replay.py:119-120` | `src/octop_browser/record/skill_generator.py:147-156` |
| `fill` / `select` / `set_checked` | `src/octop_browser/record/semantic.py:211-239` | `src/octop_browser/record/replay.py:121-145` | `src/octop_browser/record/skill_generator.py:120-146` |
| `press` | `src/octop_browser/record/semantic.py:492-501` | `src/octop_browser/record/replay.py:200-207` | `src/octop_browser/record/skill_generator.py:157-158` |
| `scroll_to` | `src/octop_browser/record/semantic.py:502-519` | `src/octop_browser/record/replay.py:241-268` | `src/octop_browser/record/skill_generator.py:165-168` |

## 3. 实体与存储关系图

```mermaid
erDiagram
    RECORDING_MANIFEST ||--o{ RECORD_EVENT : "events.jsonl"
    RECORDING_MANIFEST ||--|| STEPS_DOCUMENT : "generate_steps"
    STEPS_DOCUMENT ||--o{ SEMANTIC_STEP : "steps"
    STEPS_DOCUMENT ||--o{ INPUT_SPEC : "inputs"
    STEPS_DOCUMENT ||--o| SKILL_DRAFT : "generate_skill"
    RECORDING_MANIFEST ||--o{ REPLAY_REPORT : "replay-reports"
```

## 4. Writer / Reader 归属与共变清单

| 载体 | Writer | Reader | 原子性 |
|---|---|---|---|
| `manifest.json` | `RecordingStore.write_manifest`（`src/octop_browser/record/store.py:64-76`）、`RecordSession._append`（`src/octop_browser/record/recorder.py:254`） | `read_manifest`、`recording_summary` | tmp + replace |
| `events.jsonl` | `RecordingStore.append_event`（`:82-86`） | `read_events`（`:88-97`）、`SemanticProcessor` | 行追加 flush |
| `steps.json` | `RecordingStore.write_steps`（`:99-109`） | `read_steps`（`:111-114`）、`ReplayRunner` | 覆盖写 |
| `draft.skill.md` | `RecordingStore.write_skill`（`:116-119`） | CLI `record show` 与 `recording_summary` | 覆盖写 |

- 新增字段：同步 [`tool-result-and-settings.md`](tool-result-and-settings.md) 的序列化约定、 `src/octop_browser/record/models.py` 的 `Field(alias=...)`、`model_config`（`populate_by_name=True`）、`SkillGenerator` 模板与 `tests/unit/test_record_replay_store_skill.py` 的夹具。
- 修改别名会同时破坏 `model_dump(mode="json", by_alias=True)` 与 `model_validate` 的双向读写，且影响 [`../../integrations/downstream/record-daemon.md`](../../integrations/downstream/record-daemon.md) 的 `recordingId`/`startUrl` 回显。
