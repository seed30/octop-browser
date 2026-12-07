---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [src/octop_browser/models.py, src/octop_browser/settings.py, src/octop_browser/profile.py, src/octop_browser/dom/builder.py, src/octop_browser/record/models.py, src/octop_browser/mode.py]
symbols: [ToolResult, ActionMetrics, OctopSettings, Profile, DOMLevel, RefCache, RecordingManifest, StepsDocument, BrowserMode]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 领域术语与代码符号精确映射表

消除需求话术、CLI 文案与底层类名/字段名的命名鸿沟，供 Agent 把自然语言精确翻译为代码符号；模型字段细节见 [`../business/domain-models/index.md`](../business/domain-models/index.md)。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求常见叫法 | 精确定义 | 源码对应符号 | 权威定义位置 |
|---|---|---|---|
| 浏览器会话 / 登录态 / profile | 一个带独立 Chrome user-data-dir 与 CDP 端口的命名环境 | `Profile`（`name`,`data_dir`,`cdp_port`）、`ProfileManager` | `src/octop_browser/profile.py:33-39`、`:95` |
| 动作结果 / 工具返回 / `--json` 输出 | 每动作统一的 Pydantic 包络 | `ToolResult`（`success`,`content`,`error`,`metrics`,`metadata`） | `src/octop_browser/models.py:20-33` |
| 耗时 / 扫描节点 / token 估算 | 单动作指标 | `ActionMetrics`（`duration_ms`,`dom_nodes_scanned`,`estimated_tokens`,`screenshot_size_kb`） | `src/octop_browser/models.py:10-17` |
| 无头 / 有头 / 自动模式 | 三态启动模式 | `BrowserMode = Literal["auto","headed","headless"]`、`resolve_headless()` | `src/octop_browser/mode.py:21`、`:55-75` |
| 配置 / 环境变量 | 唯一配置源，14 个字段每次实例化重读 env | `OctopSettings`、模块级 `settings` 单例 | `src/octop_browser/settings.py:109-185` |
| DOM 层级 / minimal / interactive / full / structured | CDP DOM 快照的四档渲染 | `DOMLevel`、`DOMBuilder.build(level=...)` | `src/octop_browser/dom/builder.py:10`、`:160-184` |
| 元素引用 / ref / btn_1 / inp_search | 短 ref 到 CDP `nodeId` 的映射，导航后失效 | `RefCache.store`/`lookup`/`invalidate` | `src/octop_browser/dom/refs.py:6-29` |
| CDP 命令 / 页面控制 | JSON-RPC 信封 `{"id","method","params"}` | `CDPClient.send`、`enable_domain` | `src/octop_browser/cdp/client.py:75-126` |
| 录制清单 / 录制状态 | 一次录制的元数据与状态 | `RecordingManifest`（`recordingId`,`status`,`createdAt`,`endedAt`） | `src/octop_browser/record/models.py:32-43` |
| 事件流 / events.jsonl | 逐行 JSON 的原始交互事件 | `RecordingStore.append_event`/`read_events` | `src/octop_browser/record/store.py:82-97` |
| 语义步骤 / steps.json | 由事件压缩出的可回放步骤 | `StepsDocument`（`startUrl`,`inputs`,`steps`,`verification`）、`SemanticStep` | `src/octop_browser/record/models.py:69-88` |
| 工作流技能 / SKILL.md | 面向 Agent 的草稿技能文档 | `SkillGenerator.generate()`、`RecordingStore.write_skill` | `src/octop_browser/record/skill_generator.py:32-99` |
| 回放报告 / 失败产物 | 回放逐步骤状态与失败现场 | `ReplayRunner._write_report`、`_capture_failure_artifacts` | `src/octop_browser/record/replay.py:425-467`、`:647-657` |
| 隐私级别 / 脱敏 | 输入与 URL 查询的掩码策略 | `PrivacySettings.input_policy`/`url_query_policy`、`redact_event` | `src/octop_browser/record/models.py:14-17`、`src/octop_browser/record/privacy.py:61-81` |
| 空闲回收 / idle timeout | 无真实 CDP 活动后终止本地 Chrome | `BrowserIdleController`、`idle_controller_for` | `src/octop_browser/idle.py:22`、`:132` |
| 黏滞标签 / sticky tab | 跨 CLI 进程记住上次 page target id | `Profile.save_target`/`load_target`、`.octop-browser-target.json` | `src/octop_browser/profile.py:24`、`:49-92` |

## 2. 易混概念严格辨析

| 概念 A | 概念 B | 关键差异 | 对照锚点 |
|---|---|---|---|
| `BrowserSession`（有状态） | `browser_tool`（无状态） | 前者由调用方持有并支持钩子/上下文管理器；后者按 profile 在 `_registry` 复用前者，且只接受字符串 action | `src/octop_browser/session.py:174` vs `src/octop_browser/tool_interface.py:91` |
| `Profile.data_dir`（Chrome 数据目录） | `OctopSettings.profiles_dir`（根目录） | 后者是所有 profile 的父目录；前者是 `<profiles_dir>/<name>`，且可能被自愈迁移到 `/tmp` | `src/octop_browser/settings.py:128-132` vs `src/octop_browser/profile.py:165-174` |
| `RefCache`（ref↔nodeId） | `DOMBuilder`（树渲染） | 前者是可变映射、导航必清空；后者每次 `dom_tree` 新建且只负责字符串输出 | `src/octop_browser/dom/refs.py:6` vs `src/octop_browser/dom/builder.py:137` |
| `RecordingManifest`（元数据） | `StepsDocument`（回放意图） | manifest 每次事件后重写统计；steps 只在 `generate_steps` 时覆盖写 | `src/octop_browser/record/store.py:64` vs `:99` |
| `minimal/interactive/full`（文本档） | `structured`（JSON 档） | 前三档返回可读文本；`structured` 返回带 `elements` 的 JSON，是回放 `match_target` 的输入 | `src/octop_browser/dom/builder.py:176-183`、`:359-399` |
| `headless=`（遗留布尔） | `mode=`（三态） | `headless` 非 None 时绝对优先，`mode` 次之，最后回落 `cfg.browser_mode` | `src/octop_browser/session.py:231-235` |
| `cdp_ws_url` 直连 | `cdp_host` + 端口启动 | 前者绕过 launcher 且禁用切页；后者经 `launch_or_attach` 管理 Chrome 进程 | `src/octop_browser/session.py:55-62`、`:107-110` |

## 3. 代码命名与枚举惯例

- **模块命名**：顶层扁平模块（`session.py`、`cli.py`、`mcp_server.py`、`tool_interface.py`）+ 四个子包 `actions/`、`cdp/`、`dom/`、`record/`；`_` 前缀为内部符号（如 `_InternalCDPSession`、`_KNOWN_ACTIONS`）。
- **状态字面量集合**：`RecordingStatus` = `recording|stopped|failed`；`InputPolicy` = `none|mask-sensitive|mask-all`；`ScreenshotPolicy` = `off|on-error|on-step-or-error|every-event`（`src/octop_browser/record/models.py:9-11`）；`DOMLevel` 四档；`BrowserMode` 三态。
- **字典别名约定**：录制产物对外键一律 camelCase（`schemaVersion`、`recordingId`、`createdAt`），由 `Field(alias=...)` + `model_dump(by_alias=True)` 保证（`src/octop_browser/record/models.py:32-43`）；CDP 命令键按协议 camelCase（`deviceScaleFactor`、`returnByValue`），见 [`../integrations/downstream/chromium-cdp.md`](../integrations/downstream/chromium-cdp.md)。
## 4. 术语使用与改动纪律

新增术语必须先在 [`../business/domain-models/index.md`](../business/domain-models/index.md) 找到对应 Pydantic/dataclass 定义，再回到本页登记别名与精确边界；涉及字典键时以 [`../integrations/downstream/chromium-cdp.md`](../integrations/downstream/chromium-cdp.md) 与 [`../integrations/downstream/record-daemon.md`](../integrations/downstream/record-daemon.md) 的字面键为准，禁止按近义词推断。CLI 文案与 MCP `name` 的连字符/下划线差异由 [`../contracts/api/cli-commands.md`](../contracts/api/cli-commands.md) 与 [`../contracts/api/mcp-tools.md`](../contracts/api/mcp-tools.md) 固化。

- **ref 前缀**：`inp`/`btn`/`lnk`/`sel`/`txt`，其余取标签名前 3 字符（`src/octop_browser/dom/builder.py:124-134`）。
