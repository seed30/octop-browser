---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [src/octop_browser/__init__.py, src/octop_browser/actions/navigate.py, src/octop_browser/actions/js_eval.py, src/octop_browser/cdp/client.py, src/octop_browser/dom/refs.py, src/octop_browser/record/privacy.py, src/octop_browser/record/matcher.py, src/octop_browser/record/url_filter.py, src/octop_browser/hooks.py, src/octop_browser/mode.py]
symbols: [__all__, _metrics, CDPClient, RefCache, redact_event, match_target, is_replayable_page_url, HooksMixin, BrowserMode]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md]
---

# 组件技术架构总表

按组件运行时框架模型（Archetype）汇总全仓技术模块，并把不单独成篇的 Tier 3 轻量工具完整归档，确保源码目录 100% 纳入路由索引。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型 | 源码路径 | 核心入口符号 | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情 |
|---|---|---|---|---|---|---|---|
| `mcp-and-tool-interface` | `API Service` | `src/octop_browser/mcp_server.py`、`tool_interface.py` | `call_tool` (`src/octop_browser/mcp_server.py:391`)、`browser_tool` (`src/octop_browser/tool_interface.py:91`) | 25 个 MCP Tool、20 个动作白名单、断线一次重连 | MCP 客户端 / CLI / SDK | `session`、`record.*` | [`api-service.md`](api-service.md) |
| `cli` | `UI & CLI` | `src/octop_browser/cli.py` | `_build_parser` (`src/octop_browser/cli.py:96`)、`main` (`:631`) | 24 个顶层命令 + 11 个二级子命令、输出格式化 | 用户终端 | `browser_tool`、`record.*`、`install` | [`ui-and-cli.md`](ui-and-cli.md) |
| `browser-session-core` | `Core Engine` | `src/octop_browser/session.py`、`cdp/`、`actions/`、`dom/` | `BrowserSession.create` (`src/octop_browser/session.py:199`)、`CDPClient.send` (`src/octop_browser/cdp/client.py:75`) | 纯 CDP 会话内核、四档 DOM、ref 失效机制 | `browser_tool` | Chromium CDP | [`core-engine.md`](core-engine.md) |
| `record-replay-engine` | `Core Engine` | `src/octop_browser/record/recorder.py`、`semantic.py`、`replay.py` | `RecordController.start_in_process` (`src/octop_browser/record/recorder.py:350`)、`ReplayRunner.run` (`src/octop_browser/record/replay.py:25`) | 采集、语义步骤、回放与技能生成 | daemon / CLI / MCP | `browser_tool`、磁盘产物 | [`record-engine.md`](record-engine.md) |
| `daemon-idle-install-workers` | `Async/Cron Worker` | `src/octop_browser/record/daemon.py`、`idle.py`、`install.py` | `RecordDaemon.run` (`src/octop_browser/record/daemon.py:107`)、`BrowserIdleController._run` (`src/octop_browser/idle.py:111`) | unix socket 服务、空闲回收、安装日志流 | CLI/MCP、会话连接 | unix socket、子进程 | [`async-job-worker.md`](async-job-worker.md) |
| `storage-profile-install-adapter` | `Data & Adapter` | `src/octop_browser/profile.py`、`record/store.py`、`cdp/launch_prep.py`、`linux_deps.py`、`playwright_download.py` | `ProfileManager.get_or_create` (`src/octop_browser/profile.py:165`)、`RecordingStore.create` (`src/octop_browser/record/store.py:45`) | 本地 JSON/JSONL 持久化、profile 端口、启动前自愈、包管理器适配 | 会话内核、录制引擎 | 磁盘、宿主命令 | [`data-and-adapter.md`](data-and-adapter.md) |

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码文件 | 核心导出 | 调用方 | 职责 |
|---|---|---|---|
| `src/octop_browser/__init__.py` | `__all__` 12 项（`src/octop_browser/__init__.py:15-28`） | Python SDK 使用者 | 统一公共导出面 |
| `src/octop_browser/models.py` | `ActionMetrics`、`ToolResult`、`TabInfo` | 全仓动作层 | 统一结果包络 |
| `src/octop_browser/settings.py` | `OctopSettings`、`settings`、`state_dir()` | 全仓 | 唯一配置源与状态目录 |
| `src/octop_browser/mode.py` | `BrowserMode`、`normalize_mode`、`has_desktop_environment`、`resolve_headless`（`src/octop_browser/mode.py:21-75`） | `session.create`、`RecordController._attach` | 三态模式归一 |
| `src/octop_browser/hooks.py` | `HooksMixin`、`_VALID_EVENTS`（`src/octop_browser/hooks.py:14-19`） | `BrowserSession` | 4 类事件钩子 |
| `src/octop_browser/idle.py` | `BrowserIdleController`、`idle_controller_for` | `_InternalCDPSession`、`CDPClient` | 空闲回收（详见 [`async-job-worker.md`](async-job-worker.md)） |
| `src/octop_browser/actions/navigate.py` | `navigate`/`go_back`/`go_forward`/`reload`、`_LOAD_EVENT_TIMEOUT_SECONDS`（`src/octop_browser/actions/navigate.py:13`） | `session` | 导航与 ref 清缓存 |
| `src/octop_browser/actions/interact.py` | `click`/`type_text`/`fill_text`/`press_key`/`select_value`/`scroll`/`hover` | `session` | 交互 CDP 字典 |
| `src/octop_browser/actions/capture.py` | `screenshot`、`_resolve_path` | `session`、`ReplayRunner` | PNG 落盘与 metadata |
| `src/octop_browser/actions/js_eval.py` | `eval_js`（`src/octop_browser/actions/js_eval.py:12`） | `session`、`ReplayRunner` | JS 求值 |
| `src/octop_browser/dom/builder.py` | `DOMBuilder`、`DOMLevel` | `session.dom_tree` | 四档 DOM 渲染 |
| `src/octop_browser/dom/refs.py` | `RefCache`（`src/octop_browser/dom/refs.py:6-29`） | `session`、动作层 | ref ↔ nodeId 缓存 |
| `src/octop_browser/cdp/client.py` | `CDPClient`、`CDPSessionError`、`ActivityTracker`（`src/octop_browser/cdp/client.py:19-30`） | 全仓 CDP 调用方 | 传输底座 |
| `src/octop_browser/cdp/launcher.py` | `find_chrome`、`launch_or_attach`、`get_page_ws_url`、`terminate_browser` | `session`、录制、安装 | Chrome 进程管理 |
| `src/octop_browser/cdp/launch_prep.py` | `prepare_chrome_launch`、`recover_profile` | `launch_or_attach` | 启动前自愈 |
| `src/octop_browser/record/models.py` | 8 个 Pydantic 模型与 3 个 Literal | 录制/回放全链 | 产物 Schema |
| `src/octop_browser/record/settings.py` | `RecordReplaySettings` | `store`、`daemon`、`recorder` | 录制配置 |
| `src/octop_browser/record/privacy.py` | `redact_url`、`redact_event`、`is_sensitive_target`（`src/octop_browser/record/privacy.py:27-81`） | `RecordSession._append`、注入脚本 | 脱敏 |
| `src/octop_browser/record/url_filter.py` | `is_transient_auth_or_risk_url`、`is_replayable_page_url`（`src/octop_browser/record/url_filter.py:11-53`） | `SemanticProcessor`、`ReplayRunner` | URL 意图过滤 |
| `src/octop_browser/record/matcher.py` | `match_target`（`src/octop_browser/record/matcher.py:19`） | `ReplayRunner` | 目标打分匹配 |
| `src/octop_browser/record/skill_generator.py` | `SkillGenerator` | `RecordSession.stop`、`RecordController` | SKILL.md 生成 |
| `src/octop_browser/record/store.py` | `RecordingStore` | 录制/回放/CLI/MCP | 磁盘读写 |
| `src/octop_browser/record/injected/recorder.js` | `emit`、`pageInfo`、事件采集器 | `RecordSession._recorder_source` | 页面侧注入采集 |
| `src/octop_browser/linux_deps.py` | `build_install_steps`、`manual_hint` | `install` | Linux 依赖命令生成 |
| `src/octop_browser/playwright_download.py` | `build_download_candidates`、`race_download_sources` | `install` | CDN 竞速 |
| `scripts/record_replay_smoke.py` | `run_smoke` | 人工冒烟 | 确定性录制/回放冒烟脚本 |

## 3. 框架模型选型对照与扩展准则

| 框架模型 | 识别信号 | 深挖重点 | 本仓实例 |
|---|---|---|---|
| `API Service` | 注册 Tool/路由、按名称分发 | 入向 Schema 全集、异常包络 | `mcp-and-tool-interface` |
| `UI & CLI` | argparse 命令树 | 参数别名、退出码与输出格式 | `cli` |
| `Core Engine` | 持有状态机/协议连接/算法管线 | 硬不变量、调用树、阈值 | `browser-session-core`、`record-replay-engine` |
| `Async Worker` | 独立进程、socket、定时任务 | 投递点→消费入口桥接 | `daemon-idle-install-workers` |
| `Data & Adapter` | 本地持久化、宿主命令、配置 | 原子写、权限、出向命令字典 | `storage-profile-install-adapter` |

新增模块先按上表归类，再决定是 Tier 1/2 独立成篇还是 Tier 3 单行归档；`src/octop_browser/__init__.py:15-28` 的 `__all__` 是公共导出面的唯一权威清单。

## 4. 目录覆盖对账与共变清单

- 顶层与二级源码目录 `src/octop_browser/{actions,cdp,dom,record,record/injected}` 已全部落入第 1、2 节；`tests/unit`、`tests/integration`、`scripts`、`.github/workflows` 由 [`../operations/dev-and-test.md`](../operations/dev-and-test.md) 与 [`../operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md) 归档，**未映射源码目录为 0**。
- 新增模块时先在此表登记，再决定归入 Tier 1/2 独立成篇或 Tier 3 工具行；同时更新 [`module-dep-matrix.md`](module-dep-matrix.md) 的依赖边与 [`../INDEX.md`](../INDEX.md) 的反向索引。
