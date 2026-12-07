---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [src/octop_browser/session.py, src/octop_browser/record/recorder.py, src/octop_browser/record/replay.py, src/octop_browser/install.py, src/octop_browser/tool_interface.py]
symbols: [BrowserSession, RecordController, ReplayRunner, ensure_chromium, browser_tool]
upstream: [INDEX.md, overview/glossary.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

本仓面向 AI Agent、CLI 用户与 Python 调用方提供「驱动浏览器」与「把人工操作沉淀为可回放工作流」两类能力；核心闭环是**驱动 → 录制 → 语义化 → 回放**，由同一套 `BrowserSession` 内核与 `browser_tool` 动作分发承载，不存在跨仓协作。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源"]
        User["CLI 用户"]
        Agent["AI Agent / MCP 客户端"]
        Py["Python SDK 调用方"]
        Host["定时空闲回收与安装管线"]
    end
    subgraph domains ["业务能力域"]
        D1["浏览器自动化域"]
        D2["工作流录制与回放域"]
        D3["运行时装配域"]
    end
    subgraph comps ["支撑组件与下游"]
        C1["会话内核 (session / cdp)"]
        C2["录制与回放引擎 (record)"]
        C3["Chromium CDP 与宿主命令"]
    end
    User --> D1
    Agent --> D1
    Py --> D1
    Agent --> D2
    User --> D2
    Host --> D3
    D1 --> C1
    D2 --> C1
    D2 --> C2
    D3 --> C3
    C2 --> C3
```

## 2. 业务域边界与能力矩阵

| 业务域 | 核心职责 | 核心状态实体 | 归属模块 | 准入约束 | 关联清单 |
|---|---|---|---|---|---|
| `DOM-01` 浏览器自动化 | 页面导航、交互、DOM/截图读取、多标签管理 | `ToolResult`、`RefCache`、`Profile` | `src/octop_browser/session.py`、`cdp/`、`actions/`、`dom/` | 需可定位的 Chrome 二进制或 `BROWSER_USE_CDP_WS_URL` | [`../business/index.md`](../business/index.md) |
| `DOM-02` 录制与回放 | 采集交互事件、生成语义步骤与技能、逐步回放验证 | `RecordingManifest`、`StepsDocument`、回放报告 | `src/octop_browser/record/` | 守护进程或进程内会话可用；回放需 `steps.json` | [`../business/index.md`](../business/index.md) |
| `DOM-03` 运行时装配 | 安装 Chromium、系统依赖、启动前自愈与空闲回收 | Playwright 缓存目录、profile 端口表 | `src/octop_browser/install.py`、`cdp/launch_prep.py`、`idle.py` | Linux 装库需特权；本地主机才允许启动 Chrome | [`../architecture/async-job-worker.md`](../architecture/async-job-worker.md) |

## 3. 全量业务流程主索引（`WF-*`）

> 演化活跃度按静态入度与主干链路判定：仓库仅 2 条提交（SOP 初始化与文档修正），无多周业务演化序列，故统一标 `🏛️ 稳定基石`，见 [`../operations/boundary.md`](../operations/boundary.md)。

| 流程 ID | 流程名称 | 活跃度 | 触发入口 | 串联组件链 | 关键状态迁移 | 专页 |
|---|---|---|---|---|---|---|
| `WF-01` | 会话创建与动作执行 | `🏛️ 稳定基石` | `browser_tool`（`src/octop_browser/tool_interface.py:91`） | 接入 → `BrowserSession` → `CDPClient` → Chromium | `unregistered → registered → acting` | [`../business/browser-action-flow.md`](../business/browser-action-flow.md) |
| `WF-02` | 录制采集与事件落盘 | `🏛️ 稳定基石` | `record start`（`src/octop_browser/cli.py:557`） | CLI/MCP → daemon → `RecordSession` → `events.jsonl` | `recording → stopped` | [`../business/record-capture-flow.md`](../business/record-capture-flow.md) |
| `WF-03` | 语义化、变量推断与技能生成 | `🏛️ 稳定基石` | `RecordSession.stop`（`src/octop_browser/record/recorder.py:101`） | 事件 → `SemanticProcessor` → `SkillGenerator` | `events → steps.json → draft.skill.md` | [`../business/semantic-steps-flow.md`](../business/semantic-steps-flow.md) |
| `WF-04` | 回放、匹配降级与验证 | `🏛️ 稳定基石` | `ReplayRunner.run`（`src/octop_browser/record/replay.py:25`） | 步骤 → `browser_tool` → CDP → 报告 | `running → passed/failed` | [`../business/replay-flow.md`](../business/replay-flow.md) |
| `WF-05` | Chromium 安装与启动前自愈 | `🏛️ 稳定基石` | `install-browser`（`src/octop_browser/cli.py:637`） | 安装器 → CDN → 包管理器 → `find_chrome` | 二进制缺失 → 可校验 | [`../business/chromium-install-flow.md`](../business/chromium-install-flow.md) |

## 4. 全局业务不变量（不可破坏的红线）

1. **登录态归属不变量**：同名 profile 必须映射到同一 `--user-data-dir`，禁止另设 cookie/凭证路径 —— 锚点 `src/octop_browser/profile.py:165-174`、`src/octop_browser/cdp/launcher.py:193-195`。
2. **动作白名单不变量**：所有动态分发动作必须先在 `_KNOWN_ACTIONS` 登记，否则 `browser_tool` 拒绝 —— 锚点 `src/octop_browser/tool_interface.py:20-43`、`:120-123`。
3. **导航缓存失效不变量**：任何导航类动作必须先 `ref_cache.invalidate()`，否则向下游返回过期 nodeId —— 锚点 `src/octop_browser/actions/navigate.py:25-87`、`src/octop_browser/session.py:141`。
4. **敏感数据不变量**：录制事件落盘前必须经 `redact_event`，敏感输入替换为 `{{sensitive_value}}`，敏感 URL 查询值置 `***` —— 锚点 `src/octop_browser/record/privacy.py:27-81`、`src/octop_browser/record/recorder.py:240-249`。
5. **远程启动边界不变量**：`cdp_host` 非本地时禁止 Popen Chrome，只允许 attach 或 `BROWSER_USE_CDP_WS_URL` 直连 —— 锚点 `src/octop_browser/cdp/launcher.py:516-523`。
