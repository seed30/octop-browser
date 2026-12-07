---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [src/octop_browser/session.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py, src/octop_browser/install.py]
symbols: [BrowserSession, RecordController, ReplayRunner, ensure_chromium]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

归档本仓 5 条端到端业务流程（`WF-01` 至 `WF-05`），建立「场景 ↔ 触发入口 ↔ 下游扇出 ↔ 数据模型」的结构化索引；接口逐项字典见 [`../contracts/api-reference.md`](../contracts/api-reference.md)。

## 1. 全量业务流程路由总表

| 流程 ID | 业务域 | 流程名称 | 触发入口 | 串联模块与外部下游链 | 变更的核心实体/状态 | 专页 |
|---|---|---|---|---|---|---|
| `WF-01` | 浏览器自动化 | 会话创建与动作执行 | `browser_tool` / CLI 动作 / MCP 工具（`src/octop_browser/tool_interface.py:91`） | 协议接入 → `BrowserSession` → `CDPClient` → [chromium-cdp](../integrations/downstream/chromium-cdp.md) | `ToolResult`、`RefCache`、`Profile` | [`browser-action-flow.md`](browser-action-flow.md) |
| `WF-02` | 工作流录制 | 录制采集与事件落盘 | `record start`（`src/octop_browser/cli.py:557`） | CLI/MCP → [record-daemon](../integrations/downstream/record-daemon.md) → `RecordSession` → CDP → `events.jsonl` | `RecordingManifest` 的 `recording → stopped` | [`record-capture-flow.md`](record-capture-flow.md) |
| `WF-03` | 工作流录制 | 语义化、变量推断与技能生成 | `RecordSession.stop`（`src/octop_browser/record/recorder.py:101`） | `events.jsonl` → `SemanticProcessor` → `SkillGenerator` → `steps.json`/`draft.skill.md` | `StepsDocument`、`SemanticStep` | [`semantic-steps-flow.md`](semantic-steps-flow.md) |
| `WF-04` | 工作流回放 | 回放、匹配降级与验证 | `replay run`（`src/octop_browser/cli.py:610`） | `steps.json` → `ReplayRunner` → `browser_tool` → CDP → `replay_*.json` | 报告 `running → passed/failed` | [`replay-flow.md`](replay-flow.md) |
| `WF-05` | 运行时装配 | Chromium 安装与启动前自愈 | `install-browser`（`src/octop_browser/cli.py:637`） | CLI/MCP → [playwright-installer](../integrations/downstream/playwright-installer.md) → [system-package-managers](../integrations/downstream/system-package-managers.md) → `find_chrome` | Playwright 缓存目录、`.stale-<时间戳>` 目录 | [`chromium-install-flow.md`](chromium-install-flow.md) |

## 2. 核心入口与状态载体对照

| 流程起点 | 源码锚点 | 主要状态载体 | 结束条件 |
|---|---|---|---|
| `browser_tool` | `src/octop_browser/tool_interface.py:91`、`src/octop_browser/session.py:199` | `ToolResult`、CDP WebSocket | 动作返回包络 |
| `RecordController.start_in_process` | `src/octop_browser/record/recorder.py:350` | `RecordingManifest`、`events.jsonl` | `RecordSession.stop` |
| `SemanticProcessor.process` | `src/octop_browser/record/semantic.py:338` | `StepsDocument` | 写出 `steps.json` |
| `ReplayRunner.run` | `src/octop_browser/record/replay.py:25` | 回放报告字典 | 验证通过或首个失败步骤 |
| `ensure_chromium` | `src/octop_browser/install.py:280` | Playwright 缓存目录 | `verify_chromium` 通过 |

`src/octop_browser/session.py` 的 `BrowserSession` 是全部动作链路的唯一内核；`src/octop_browser/record/replay.py` 的 `ReplayRunner` 不自建 CDP 连接；`src/octop_browser/install.py` 的两条安装管线只在安装期调用。

## 3. 业务域 ↔ 接口组 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属错误/降级标识 | 核心控制配置键 |
|---|---|---|---|---|
| 浏览器自动化 | `browser_*` MCP 工具 / CLI 动作 / `browser_tool(action=...)` | [chromium-cdp](../integrations/downstream/chromium-cdp.md) | `Unknown action`、`CDPSessionError`、`Timeout waiting for condition`（见 [`../contracts/error-codes.md`](../contracts/error-codes.md)） | `BROWSER_USE_CDP_HOST`、`BROWSER_USE_CDP_WS_URL`、`BROWSER_USE_CDP_TIMEOUT` |
| 工作流录制 | `record *` / `browser_record_*` | [record-daemon](../integrations/downstream/record-daemon.md) | `A recording is already active`、`No active recording`、`Record daemon is not running` | `BROWSER_RECORD_REPLAY_DIR`、`BROWSER_RECORD_MAX_EVENT_BYTES`、`BROWSER_RECORD_MAX_EVENTS_PER_SECOND` |
| 工作流回放 | `replay run` / `browser_replay_run` | [chromium-cdp](../integrations/downstream/chromium-cdp.md) | `not-found`、`transient_auth_or_risk_redirect`、`Unsupported verification` | `BROWSER_USE_CDP_PORT_START`（冒烟脚本默认 19550） |
| 运行时装配 | `install-browser` / `install_browser` | [playwright-installer](../integrations/downstream/playwright-installer.md) | `Chromium binary not found`、`Chromium verification timed out`、`Daemon did not start` | `PLAYWRIGHT_DOWNLOAD_HOST`、`PLAYWRIGHT_BROWSERS_PATH`、`OCTOP_SKIP_PLAYWRIGHT_PIP` |

## 4. 流程间产物接力与改动顺序

修改跨流程契约时的标准顺序：录制事件结构（`WF-02`）→ 语义步骤字段（`WF-03`）→ 回放执行分支（`WF-04`）→ 动作入口字典（`WF-01`）→ 运行时装配（`WF-05`）；每一步都要复核对应的模型页与 [`../contracts/api-reference.md`](../contracts/api-reference.md) 分组页。任一流程的规则阈值变更都应先查 [`../architecture/module-dep-matrix.md`](../architecture/module-dep-matrix.md) 的高扇入底座列表。

完整配置优先级与默认值见 [`../contracts/configuration.md`](../contracts/configuration.md)；域模型字段字典见 [`domain-models/index.md`](domain-models/index.md)。修改任一流程前先查 [`../architecture/module-dep-matrix.md`](../architecture/module-dep-matrix.md) 评估爆炸半径。
