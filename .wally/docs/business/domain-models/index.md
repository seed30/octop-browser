---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [src/octop_browser/models.py, src/octop_browser/record/models.py, src/octop_browser/settings.py, src/octop_browser/profile.py]
symbols: [ToolResult, ActionMetrics, TabInfo, RecordingManifest, StepsDocument, SemanticStep, OctopSettings, Profile]
upstream: [business/index.md, overview/glossary.md]
downstream: [architecture/index.md, contracts/configuration.md]
---

# 核心领域与数据模型总览

本仓无关系型数据库，权威持久化载体是磁盘 JSON / JSONL 与 Pydantic 数据类；模型分为「动作结果包络」「录制产物」「运行时配置与 Profile」三组，分别展开于 [`tool-result-and-settings.md`](tool-result-and-settings.md) 与 [`recording-artifacts.md`](recording-artifacts.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    PROFILE ||--o{ BROWSER_SESSION : "注册表按 profile 复用"
    PROFILE ||--o| TARGET_STATE : "保存黏滞 target_id"
    RECORDING_MANIFEST ||--o{ RECORD_EVENT : "events.jsonl 逐行"
    RECORDING_MANIFEST ||--o| STEPS_DOCUMENT : "语义化产出"
    STEPS_DOCUMENT ||--o{ SEMANTIC_STEP : "steps 数组"
    STEPS_DOCUMENT ||--o| SKILL_DRAFT : "生成 draft.skill.md"
    RECORDING_MANIFEST ||--o{ REPLAY_REPORT : "replay-reports"
    BROWSER_SESSION ||--o{ TOOL_RESULT : "每动作一个"
    PROFILE {
        string name
        string data_dir
        int cdp_port
    }
    RECORDING_MANIFEST {
        string recordingId
        string status
        string createdAt
    }
```

## 2. 模型分组与精确字段字典索引

| 模型组 | 核心类型 | 定义锚点 | 序列化别名 | 专页 |
|---|---|---|---|---|
| 动作结果包络 | `ToolResult`, `ActionMetrics`, `TabInfo` | `src/octop_browser/models.py:10-42` | 无别名，字段即 snake_case | [`tool-result-and-settings.md`](tool-result-and-settings.md) |
| 运行时配置 | `OctopSettings`, `RecordReplaySettings`, `Profile` | `src/octop_browser/settings.py:109-185`、`src/octop_browser/profile.py:33-39` | 环境变量名 `BROWSER_USE_*`、`BROWSER_RECORD_*` | [`tool-result-and-settings.md`](tool-result-and-settings.md) |
| 录制产物 | `RecordingManifest`, `RecordingTarget`, `RecordingStats`, `PrivacySettings`, `TargetDescriptor` | `src/octop_browser/record/models.py:14-66` | `schemaVersion`, `recordingId`, `createdAt`, `endedAt`, `accessibleName`, `nameAttr`, `testId`, `selectorCandidates` | [`recording-artifacts.md`](recording-artifacts.md) |
| 语义步骤 | `StepsDocument`, `SemanticStep` | `src/octop_browser/record/models.py:69-88` | `schemaVersion`, `recordingId`, `startUrl` | [`recording-artifacts.md`](recording-artifacts.md) |

## 3. 全库存储介质与读写归属矩阵

| 存储载体 | 精确路径模板 | 权威写入方 | 读取消费方 | 并发与原子性 |
|---|---|---|---|---|
| Profile 端口表 | `<profiles_dir>/.octop-browser-profiles.json` | `ProfileManager._save_ports`（`src/octop_browser/profile.py:143`） | `_assign_port`（`:151`） | 全量覆盖写，无锁；同名 profile 端口稳定 |
| 黏滞 target | `<data_dir>/.octop-browser-target.json` | `Profile.save_target`（`src/octop_browser/profile.py:69`） | `get_page_ws_url`（`src/octop_browser/cdp/launcher.py:653`）、`session._current_target_id` | I/O 异常降级，旧名 `.harness-browser-target.json` 兜底 |
| 录制清单 | `recordings/<id>/manifest.json` | `RecordingStore.write_manifest`（`src/octop_browser/record/store.py:64`） | `read_manifest`（`:78`）、`recording_summary`（`:135`） | `.json.tmp` + `replace` 原子替换 |
| 事件流 | `recordings/<id>/events.jsonl` | `RecordingStore.append_event`（`:82`） | `read_events`（`:88`）、`SemanticProcessor` | 追加 + flush，权限 0600 |
| 步骤文档 | `recordings/<id>/steps.json` | `RecordingStore.write_steps`（`:99`） | `read_steps`（`:111`）、`ReplayRunner.run` | 全量覆盖写 |
| 技能草稿 | `recordings/<id>/draft.skill.md` | `RecordingStore.write_skill`（`:116`） | CLI/MCP `show` 展示路径 | 全量覆盖写 |
| 回放报告 | `recordings/<id>/replay-reports/replay_<时间>.json` | `ReplayRunner._write_report`（`src/octop_browser/record/replay.py:647`） | `RecordingStore.recording_summary` 的 `latestReplayReport` | 时间戳命名，目录 0700 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增/重命名字段必须同步：Pydantic 定义 → `model_dump(mode="json", by_alias=True)` 调用点 → `RecordingStore` 读写函数 → CLI/MCP 回显字典 → 测试夹具（[`../../operations/dev-and-test.md`](../../operations/dev-and-test.md)）。
- `OctopSettings` 每个字段都用 `field(default_factory=...)`，因此**每次实例化重读环境变量**；测试中应新建实例而非修改模块级 `settings` 单例（`src/octop_browser/settings.py:183-185`）。
- 修改 `Profile` 端口分配规则会影响 `cdp_port = cdp_port_start + index` 之外的所有避让逻辑，见 [`../../architecture/data-and-adapter.md`](../../architecture/data-and-adapter.md)。
