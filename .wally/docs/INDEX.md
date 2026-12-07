# octop-browser · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑知识库严禁覆盖。基准提交：`feat/simplify-longest-functions` @ `c186e80a4f6360876b6d2b35c67c7676f704694b`；本次生成未发现受保护页。

本仓是纯 CDP（WebSocket）驱动的 Python 库/CLI/MCP 服务，运行依赖仅 `websockets`、`aiohttp`、`pydantic`、`mcp`，不依赖 Playwright/Selenium；三类入向入口（25 个 MCP Tool、35 个 CLI 命令、12 个 Python 导出与 20 个动作）共用 `BrowserSession` 内核，下游仅 Chromium CDP、录制守护进程、Playwright 安装器与 Linux 宿主命令。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游** | [参数组装与字段映射](integrations/topology-and-mapping.md) → [Chromium CDP 契约](integrations/downstream/chromium-cdp.md) → [入向接口参考](contracts/api-reference.md) |
| **新增/修改本仓对外接口或命令** | [入向接口参考](contracts/api-reference.md) → [MCP 工具契约](contracts/api/mcp-tools.md) 或 [CLI 命令契约](contracts/api/cli-commands.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游接口 / 修改下游返回解析** | [上下游集成总览](integrations/index.md) → [Chromium CDP 契约](integrations/downstream/chromium-cdp.md) → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转逻辑** | [业务能力总表](business/index.md) → [语义步骤流程](business/semantic-steps-flow.md) → [核心数据模型](business/domain-models/index.md) |
| **新增/修改定时任务或后台异步队列** | [Worker 组件](architecture/async-job-worker.md) → [配置与开关手册](contracts/configuration.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **录制/回放相关改动** | [录制引擎](architecture/record-engine.md) → [回放流程](business/replay-flow.md) → [录制守护进程契约](integrations/downstream/record-daemon.md) |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `src/octop_browser/cli.py` | `UI-CLI` | [CLI 组件](architecture/ui-and-cli.md) | [CLI 命令契约](contracts/api/cli-commands.md) |
| `src/octop_browser/mcp_server.py`、`tool_interface.py`、`__init__.py` | `API Service` | [协议接入组件](architecture/api-service.md) | [MCP 工具契约](contracts/api/mcp-tools.md)、[Python API](contracts/api/python-api.md) |
| `src/octop_browser/session.py` | `Core Engine` | [会话核心引擎](architecture/core-engine.md) | [WF-01 动作流程](business/browser-action-flow.md) |
| `src/octop_browser/cdp/` | `DAO 与传输底座` | [会话核心引擎](architecture/core-engine.md)、[存储与适配底座](architecture/data-and-adapter.md) | [Chromium CDP 契约](integrations/downstream/chromium-cdp.md) |
| `src/octop_browser/actions/`、`dom/` | `Core Engine` | [会话核心引擎](architecture/core-engine.md) | [参数映射](integrations/topology-and-mapping.md) |
| `src/octop_browser/record/recorder.py`、`semantic.py`、`replay.py`、`skill_generator.py` | `Core Engine` | [录制回放引擎](architecture/record-engine.md) | [WF-03 语义化](business/semantic-steps-flow.md)、[WF-04 回放](business/replay-flow.md) |
| `src/octop_browser/record/daemon.py`、`src/octop_browser/idle.py` | `Async Worker` | [Worker 组件](architecture/async-job-worker.md) | [守护进程契约](integrations/downstream/record-daemon.md) |
| `src/octop_browser/record/store.py`、`profile.py`、`record/models.py` | `Data & Adapter` | [存储与适配底座](architecture/data-and-adapter.md) | [领域模型](business/domain-models/index.md) |
| `src/octop_browser/install.py`、`linux_deps.py`、`playwright_download.py` | `Data & Adapter` | [存储与适配底座](architecture/data-and-adapter.md) | [安装器契约](integrations/downstream/playwright-installer.md)、[WF-05 安装流程](business/chromium-install-flow.md) |
| `src/octop_browser/settings.py`、`record/settings.py`、`mode.py`、`hooks.py` | `Tier 3 Utilities` | [组件总表](architecture/index.md) | [配置手册](contracts/configuration.md) |
| `tests/`、`scripts/`、`.github/workflows/`、`Makefile`、`pyproject.toml` | 构建与验证 | [构建与单测映射](operations/dev-and-test.md) | [部署与运行时](operations/deployment-and-runtime.md) |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型 | 核心源码路径 | 核心入口符号 | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `mcp-and-tool-interface` | `API Service` | `src/octop_browser/mcp_server.py:22` | `call_tool` (`src/octop_browser/mcp_server.py:391`) | MCP 客户端 / CLI / SDK | `session`、`record.*` | [查看](architecture/api-service.md) |
| `cli` | `UI-CLI` | `src/octop_browser/cli.py:96` | `main` (`src/octop_browser/cli.py:631`) | 终端用户 | `browser_tool`、`record.*` | [查看](architecture/ui-and-cli.md) |
| `browser-session-core` | `Core Engine` | `src/octop_browser/session.py:174` | `BrowserSession.create` (`src/octop_browser/session.py:199`) | `browser_tool` | Chromium CDP | [查看](architecture/core-engine.md) |
| `record-replay-engine` | `Core Engine` | `src/octop_browser/record/replay.py:21` | `ReplayRunner.run` (`src/octop_browser/record/replay.py:25`) | daemon / CLI / MCP | 磁盘产物、`browser_tool` | [查看](architecture/record-engine.md) |
| `daemon-idle-install-workers` | `Async Worker` | `src/octop_browser/record/daemon.py:18` | `RecordDaemon.run` (`src/octop_browser/record/daemon.py:107`) | CLI/MCP、会话连接 | unix socket、子进程 | [查看](architecture/async-job-worker.md) |
| `storage-profile-install-adapter` | `Data & Adapter` | `src/octop_browser/profile.py:95` | `ProfileManager.get_or_create` (`src/octop_browser/profile.py:165`) | 会话/录制引擎 | 磁盘、宿主命令 | [查看](architecture/data-and-adapter.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **组件与依赖**：[组件技术架构总表](architecture/index.md) · [模块依赖矩阵](architecture/module-dep-matrix.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [Chromium CDP](integrations/downstream/chromium-cdp.md) · [录制守护进程](integrations/downstream/record-daemon.md) · [Playwright 安装器](integrations/downstream/playwright-installer.md) · [系统包管理器](integrations/downstream/system-package-managers.md)
- **入向契约**：[接口总表](contracts/api-reference.md) · [MCP 工具](contracts/api/mcp-tools.md) · [CLI 命令](contracts/api/cli-commands.md) · [Python API](contracts/api/python-api.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [领域模型总览](business/domain-models/index.md) · [录制产物模型](business/domain-models/recording-artifacts.md) · [结果与配置模型](business/domain-models/tool-result-and-settings.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

## 5. SOP 与外部权威页（仅链接，不改写）

以下页面属于 `wally-init` / SOP 专用或项目既有权威文档，本套 CodeWiki 不复制正文、不强加 YAML 头，且不纳入 `.wiki-meta.json` 的 `pageCount`/`pageOrder`：

| 外部页 | 用途 | 排除理由 |
|---|---|---|
| [apis/index.md](apis/index.md)、[apis/_template.md](apis/_template.md) | 对外接口文档索引与模板 | SOP 既有权威页，按约定只链接 |
| [sqls/README.md](sqls/README.md) | 数据库/Schema 约定 | 本仓无关系库，属 SOP 模板页 |
| [unittest/unittest.md](unittest/unittest.md) | 单测规范 | SOP 既有权威页 |
| [integration_test/integration_test.md](integration_test/integration_test.md) | 集成测试规范 | SOP 既有权威页 |
| [devops/env.md](devops/env.md)、[devops/test-env-deploy.md](devops/test-env-deploy.md) | 环境搭建与测试环境部署 | SOP 既有权威页 |
| `ARCHITECTURE.md`、`CODEBUDDY.md`、`README.md`、`README_CN.md` | 仓库级权威说明 | 仓库根文档，非 `.wally/docs/` 管理页 |
