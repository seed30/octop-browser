---
kind: domain-model
scope: tool-result-and-settings
status: draft
origin: generated
source_paths: [src/octop_browser/models.py, src/octop_browser/settings.py, src/octop_browser/profile.py, src/octop_browser/record/settings.py, src/octop_browser/hooks.py]
symbols: [ToolResult, ActionMetrics, TabInfo, OctopSettings, RecordReplaySettings, Profile, HooksMixin, _VALID_EVENTS]
upstream: [business/domain-models/index.md, business/browser-action-flow.md]
downstream: [contracts/configuration.md, architecture/core-engine.md]
---

# 动作结果、运行时配置与 Profile 实体

`ToolResult` 是每次动作的对外唯一包络，`OctopSettings` 是全仓唯一配置源，`Profile` 是登录态与 CDP 端口的持久化锚点；三者均为内存对象，只有 `Profile` 相关状态会落盘。

## 1. 精确字段字典

| 字段 / 键 | 类型 | 必填 / 默认值 | 约束与语义 | 定义锚点 |
|---|---|---|---|---|
| `ToolResult.success` | `bool` | 必填 | 决定 CLI 退出码 0/1 | `src/octop_browser/models.py:29` |
| `ToolResult.content` | `str` 或 `dict[str, object]` | 必填 | 文本输出或结构化内容；截图返回路径字符串 | `src/octop_browser/models.py:30` |
| `ToolResult.error` | `str?` | `None` | 失败原因文本 | `src/octop_browser/models.py:31` |
| `ToolResult.metrics` | `ActionMetrics` | 必填 | 见下表 | `src/octop_browser/models.py:32` |
| `ToolResult.metadata` | `dict[str, object]?` | `None` | 截图 8 键、`list_tabs` 的 `tabs`、`new_tab` 的 `target_id` | `src/octop_browser/models.py:33` |
| `ActionMetrics.action` / `duration_ms` / `dom_nodes_scanned` / `estimated_tokens` | `str`/`int`×3 | 必填 | token 估算统一 `len(content)//4` | `src/octop_browser/models.py:13-16` |
| `ActionMetrics.screenshot_size_kb` | `int` | `0` | PNG 字节数 `//1024` | `src/octop_browser/models.py:17` |
| `TabInfo.tab_id` / `url` / `title` / `active` | `str`/`str`/`str`/`bool` | 必填 | 由 `/json` 的 page target 转换 | `src/octop_browser/models.py:36-42` |
| `OctopSettings` 14 个字段 | `Path`/`str`/`int`/`float`/`BrowserMode`/`None` | `field(default_factory=...)` | 每次实例化重读环境变量 | `src/octop_browser/settings.py:128-180` |
| `Profile.name` / `data_dir` / `cdp_port` | `str`/`Path`/`int` | 必填 | `cdp_port` 由端口表分配 | `src/octop_browser/profile.py:33-39` |
| `RecordReplaySettings.base_dir` / `max_event_bytes` / `max_events_per_second` | `Path`/`int`/`int` | `state_dir()/record-replay`、65536、100 | 录制目录与采集上限 | `src/octop_browser/record/settings.py:22-35` |

`OctopSettings` 的 14 个字段依次是 `profiles_dir`、`screenshots_dir`、`cdp_host`、`cdp_port_start`、`chrome_bin`、`cdp_timeout`、`launch_retries`、`launch_delay`、`cdp_ws_url`、`idle_timeout_minutes`、`viewport_width`、`viewport_height`、`cdp_max_message_size`、`browser_mode`（`src/octop_browser/settings.py:128-180`）；`cdp_max_message_size` 在环境变量为 0 时换算为 `None`（`:171-177`），`browser_mode` 经 `normalize_mode` 归一（`:178-180`）。

## 2. 实体与配置关系图

```mermaid
erDiagram
    OCTOP_SETTINGS ||--o{ PROFILE : "profiles_dir / cdp_port_start"
    PROFILE ||--o| BROWSER_SESSION : "_registry 按 name 复用"
    BROWSER_SESSION ||--o{ TOOL_RESULT : "每动作一个"
    TOOL_RESULT ||--|| ACTION_METRICS : "内嵌"
    BROWSER_SESSION ||--o{ TAB_INFO : "list_tabs"
    RECORD_REPLAY_SETTINGS ||--o{ RECORDING_STORE : "base_dir"
    OCTOP_SETTINGS ||--o| IDLE_CONTROLLER : "idle_timeout_minutes"
```

## 3. Writer / Reader 归属矩阵

| 载体 | 权威写入方 | 读取消费方 | 并发机制 |
|---|---|---|---|
| `ToolResult` 内存对象 | 各 `actions/*` 与 `BrowserSession`（`src/octop_browser/session.py:334`） | `_format_result`（`src/octop_browser/cli.py:502`）、`call_tool`（`src/octop_browser/mcp_server.py:476`） | 无共享态，单动作单对象 |
| `ActionMetrics` 累加 | `BrowserSession._record`（`src/octop_browser/session.py:895-903`） | `metrics_summary`（`:875-881`） | 实例内计数 |
| `OctopSettings` 单例 | 模块导入时构造（`src/octop_browser/settings.py:185`） | 全仓各模块 | 单测用 `_isolate_octop_env` 重置字段 |
| `Profile` 端口表 | `ProfileManager._save_ports`（`src/octop_browser/profile.py:143`） | `_assign_port`、`launcher`、`session.list_tabs` | 全量覆盖 JSON |
| 钩子注册表 | `HooksMixin.__init__`（`src/octop_browser/hooks.py:22-25`） | `_fire`（`:45-53`） | `_VALID_EVENTS` 固定 4 个事件名 |

`_VALID_EVENTS` 为 `before_action`、`after_action`、`action_error`、`page_navigated`（`src/octop_browser/hooks.py:14-16`）；`page_navigated` 在注释中明确为预留、当前无代码触发（`:33-34`）。

## 4. 字段增删改共变清单（Schema Change Playbook）

- 改 `ToolResult` 字段：同步 `src/octop_browser/models.py:20-33`、CLI `_format_result`、MCP `call_tool` 文本提取、`tests/unit/test_models.py` 与 `tests/unit/test_cli.py`。
- 改 `OctopSettings` 字段：同步 `src/octop_browser/settings.py:9-55` 的文档字符串、[`../../contracts/configuration.md`](../../contracts/configuration.md)、`tests/unit/conftest.py:23-35` 的字段重置循环与 `tests/unit/test_settings.py`。
- 改 `RecordReplaySettings` 上限：同步 [`../../business/record-capture-flow.md`](../../business/record-capture-flow.md) 的规则表与 `src/octop_browser/record/recorder.py:264-268` 的丢弃条件。
