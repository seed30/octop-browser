---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: []
symbols: []
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/runbook-and-observability.md]
---

# 认知边界与外部黑盒声明

界定这套 `.wally/docs/` 已核验的源码快照范围、仓库外不可见的服务端实现、静态分析局限与生成物可信度，防止把弱命中或推测当作字面证据。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`feat/simplify-longest-functions` @ `c186e80a4f6360876b6d2b35c67c7676f704694b`。
- **生成模式**：`full`（无既有 `.wiki-meta.json` 基线）；工作树干净，未纳入暂存、未暂存或未跟踪源码。
- **已完整扫描的源码目录**：`src/octop_browser`（含 `actions/`、`cdp/`、`dom/`、`record/`、`record/injected/`）、`tests/unit/`、`tests/integration/`、`scripts/`、`.github/workflows/`、`Makefile`、`pyproject.toml`。顶层与二级源码目录已全部映射至 [`../architecture/index.md`](../architecture/index.md) 与 [`../architecture/module-dep-matrix.md`](../architecture/module-dep-matrix.md)。
- **演化热度信号**：`git log -n 500 --no-merges` 仅 2 条提交（`c186e80` SOP 初始化、`03f9cd1` 文档修正），均属大横扫/文档类，无可用于方法级活跃度判定的多周业务演化序列；因此优先级按静态入度与调用链确定，而非 Commit 频率。
- **生成物可信度声明**：全部 codewiki 管理页为 `status: draft`、`origin: generated`；改动核心逻辑前必须按页内 `path:行号` 回读源码字面核验。仓库内另有 `ARCHITECTURE.md`、`CODEBUDDY.md` 与 `.wally/docs/apis|sqls|unittest|integration_test|devops` 等外部权威页，本套文档在 [`../INDEX.md`](../INDEX.md) 中仅链接引用，不复制、不改写。

## 2. 仓库外黑盒系统清单

| 外部黑盒目标 | 本仓边界文件 | 已核实的契约范围 | 不可见的远端范围 |
|---|---|---|---|
| Chromium 浏览器 / DevTools 后端 | `src/octop_browser/cdp/client.py:75`、`src/octop_browser/cdp/launcher.py:618` | 出向命令字典键、HTTP 端点、返回解包键与超时 | Chrome 内部渲染与 DevTools 服务端实现、真实限流与版本差异 |
| Playwright 安装器与 CDN | `src/octop_browser/install.py:280`、`src/octop_browser/playwright_download.py:83` | 子进程 argv、环境字典、探针协议、`InstallEvent` 事件键 | CDN 内容分发、Playwright 内部下载协议与版本目录布局的真实取值 |
| Linux 包管理器 / 宿主系统命令 | `src/octop_browser/linux_deps.py:220`、`src/octop_browser/cdp/launch_prep.py:189` | 命令前缀、包名清单、`pkill` argv、返回码判定 | 发行版仓库中包的真实可用性、sudo 权限策略 |
| MCP 客户端 / AI Agent | `src/octop_browser/mcp_server.py:367-392` | 25 个 Tool 的 `inputSchema` 与 `TextContent` 回包 | 客户端调用策略、模型推理与上层编排逻辑 |
| PyPI / GitHub Actions | `.github/workflows/release.yml:57-72`、`Makefile:81-102` | 发布触发条件、产物与令牌引用 | 平台侧权限、密钥真实值与环境配置 |

## 3. 动态分发与运行期注入边界

| 动态机制位置 | 机制说明 | Agent 注意事项 |
|---|---|---|
| `src/octop_browser/tool_interface.py:180` | `getattr(sess, action)` 按字符串动态分发到 `BrowserSession` 方法 | 静态调用图在此断链，需用 `_KNOWN_ACTIONS` 与 [`../contracts/api/python-api.md`](../contracts/api/python-api.md) 补全边 |
| `src/octop_browser/record/daemon.py:39` | 独立进程按 `command` 字符串 dispatch，跨 unix socket 一问一答 | 静态无法追踪跨进程调用，字典全集见 [`../integrations/downstream/record-daemon.md`](../integrations/downstream/record-daemon.md) |
| `src/octop_browser/record/recorder.py:152-175` | 运行期读取包内 `record/injected/recorder.js` 并经 `Runtime.addBinding` 注入页面 | JS 采集器与 Python 侧的 `kind` 字面量需人工对齐，事件白名单见 [`../business/semantic-steps-flow.md`](../business/semantic-steps-flow.md) |
| `src/octop_browser/settings.py:66-106` | 每次实例化从 `os.environ` 动态读取，`settings` 单例导入时固化 | 宿主机 env 文件内容不在 Git 仓内，测试用 `monkeypatch.setenv` 模拟 |
| `state_dir()`（`src/octop_browser/settings.py:78`） | 运行期按 `$HOME` 与旧目录存在性决定状态根 | 具体 profile 目录、cookie 与录制产物不属于源码，禁止推测其内容 |
| `src/octop_browser/cdp/launcher.py:95-123` | `PLAYWRIGHT_BROWSERS_PATH` 与 `chromium-<rev>` 目录按最高修订号探测 | 二进制实际版本与目录布局由宿主环境决定 |

## 4. 未解决漂移与核验范围声明

- **受保护页**：本次扫描未发现 `origin: human` 或 `status: verified` 页面，`skippedHumanPages` 为空、`driftWarnings` 为空。
- **未核验项**：未执行 `make all`、`make build` 或真实浏览器回放；本套文档为源码静态提取，运行期行为断言需按 [`dev-and-test.md`](dev-and-test.md) 的命令验证。
- **文档基线**：工作树干净，`commitHash` 取已提交 HEAD；若后续以未提交源码为基线，仅记录检查的 HEAD 与工作树状态，不推进基线。

漂移提醒：若后续源码变更涉及 `origin: human` 或 `status: verified` 页面，仅在本页与 `.wiki-meta.json` 的 `driftWarnings` 报告，不得覆盖；本次生成未发现此类页面，跳过数 0。更详细的排障决策树见 [`runbook-and-observability.md`](runbook-and-observability.md)。
