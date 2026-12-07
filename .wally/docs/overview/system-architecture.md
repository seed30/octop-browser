---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [pyproject.toml, src/octop_browser/cli.py, src/octop_browser/mcp_server.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/cdp/launcher.py]
symbols: [main, _main, browser_tool, BrowserSession.create, launch_or_attach, get_page_ws_url]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md]
---

# 系统技术架构

本仓是纯 CDP、无 Playwright 运行依赖的 Python 库/CLI/MCP 服务，进程形态为短生命周期 CLI、常驻 stdio/SSE MCP 服务与独立 record daemon；分层拓扑为接入层 → 会话内核 → CDP 传输层 → 本机/远程 Chromium，运行期无数据库、无外部 HTTP 服务。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["接入与触发层"]
        MCP["MCP stdio / SSE (mcp_server.py)"]
        CLI["CLI argparse (cli.py)"]
        SDK["Python SDK (tool_interface.py)"]
    end
    subgraph app ["业务编排与转换层"]
        Sess["BrowserSession 与动作编排 (session.py)"]
        Rec["录制与回放 (record)"]
    end
    subgraph core ["核心引擎层"]
        CDP["CDPClient 与 launcher (cdp)"]
        Dom["DOMBuilder 与 RefCache (dom)"]
    end
    subgraph infra ["存储与外部下游层"]
        Disk["Profile / JSON 产物 (profile / store)"]
        Chrome["Chromium CDP 与宿主命令"]
    end
    MCP --> Sess
    CLI --> Sess
    SDK --> Sess
    MCP --> Rec
    CLI --> Rec
    Sess --> CDP
    Sess --> Dom
    Rec --> CDP
    CDP --> Disk
    CDP --> Chrome
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令 |
|---|---|---|---|
| 接入与触发层 | `src/octop_browser/cli.py`、`mcp_server.py`、`tool_interface.py`、`__init__.py` | 协议解析、参数转换、动作名白名单、会话注册表 | 禁止直接拼装 CDP 命令字典或启动 Chrome |
| 业务编排层 | `src/octop_browser/session.py`、`actions/`、`dom/`、`record/` | 动作编排、hooks/指标、DOM 分层、录制语义化与回放 | 禁止把 CDP 帧处理逻辑塞回接入层 |
| 核心引擎层 | `src/octop_browser/cdp/client.py`、`cdp/launcher.py`、`cdp/launch_prep.py` | 单页 WebSocket 帧分发、Chrome 进程管理与启动前自愈 | 禁止耦合 MCP/CLI 框架对象 |
| 存储与适配层 | `src/octop_browser/profile.py`、`record/store.py`、`settings.py`、`linux_deps.py`、`playwright_download.py` | 磁盘 JSON/JSONL、profile 端口、环境变量、宿主命令适配 | 外部地址与凭据一律走配置项，禁止硬编码 `localhost` 或明文密钥 |

## 2. 核心主要业务速览

| 核心业务主线 | 关键入口 | 演进活跃度 | 主干链路 | 流程专页 |
|---|---|---|---|---|
| 浏览器动作执行 | `browser_tool`（`src/octop_browser/tool_interface.py:91`） | `🏛️ 稳定基石` | 接入 → `BrowserSession` → `CDPClient` → Chrome | [`../business/browser-action-flow.md`](../business/browser-action-flow.md) |
| 录制采集 | `RecordController.start_in_process`（`src/octop_browser/record/recorder.py:350`） | `🏛️ 稳定基石` | daemon → 注入脚本 → `events.jsonl` | [`../business/record-capture-flow.md`](../business/record-capture-flow.md) |
| 语义化与回放 | `ReplayRunner.run`（`src/octop_browser/record/replay.py:25`） | `🏛️ 稳定基石` | `steps.json` → `browser_tool` → 报告 | [`../business/replay-flow.md`](../business/replay-flow.md) |
| 运行时装配 | `ensure_chromium`（`src/octop_browser/install.py:280`） | `🏛️ 稳定基石` | CDN → 包管理器 → `find_chrome` | [`../business/chromium-install-flow.md`](../business/chromium-install-flow.md) |

## 3. 进程启动装配与停机序列

```text
CLI: pyproject.toml:50 octop-browser -> src/octop_browser/cli.py:631 main()
  ├─ [1. logging] :633 logging.basicConfig(level=INFO)
  ├─ [2. parser] :634 _build_parser() -> :635 parse_args(argv)
  └─ [3. dispatch] :637-649 asyncio.run(_run_action / _run_record / _run_replay)
MCP: src/octop_browser/mcp_server.py:482 _main()
  ├─ [if MCP_PORT] :491 SSE Starlette + uvicorn，路由 /sse 与 /messages/
  └─ [else] :527 stdio_server() -> app.run(read_stream, write_stream, ...)
BrowserSession: src/octop_browser/session.py:199 create()
  ├─ [1. config] :226 cfg = settings or _default_settings
  ├─ [2. profile] :228 pm.get_or_create(profile)
  ├─ [3. mode] :231-235 headless > mode > cfg.browser_mode
  ├─ [4. connect] :237 internal.connect -> launch_or_attach / get_page_ws_url
  └─ [5. shutdown] :887 close(kill=False) -> _InternalCDPSession.close (:149)
```

`launch_or_attach`（`src/octop_browser/cdp/launcher.py:497`）在端口已服务时复用已有 Chrome（`:508-514`），否则经 `prepare_chrome_launch` 自愈后 Popen（`:541-582`），并用 `start_new_session=True` 让 Chrome 存活于短命 CLI 之后（`:572-576`）；`terminate_browser`（`:440-494`）优先 `Browser.close` 优雅退出，超时后 `pkill` 兜底。

## 4. 跨切面工程机制速查表

| 机制维度 | 核心符号与锚点 | 全局实现规则 |
|---|---|---|
| 隔离与身份 | `ProfileManager._assign_port`（`src/octop_browser/profile.py:151-163`） | 无认证鉴权；隔离粒度为 profile 名与独立 user-data-dir；同 profile 端口稳定 |
| 并发与异步 | `CDPClient._recv_loop`（`src/octop_browser/cdp/client.py:152`）、`_registry`（`src/octop_browser/tool_interface.py:17`） | 单页单接收协程 + pending Future 按 id 匹配；会话注册表为进程内 dict，无锁 |
| 缓存与失效 | `RefCache.invalidate`（`src/octop_browser/dom/refs.py:23-25`） | 任何导航/切页必清空 ref→nodeId，避免返回过期节点 |
| 异常到协议映射 | `_error_result`（`src/octop_browser/tool_interface.py:46-54`）、`_format_result`（`src/octop_browser/cli.py:502-511`） | 内部异常统一转为 `ToolResult(success=False)`，CLI 再映射为 stderr + 退出码 1 |
| 外部边界与默认降级 | `find_chrome`（`src/octop_browser/cdp/launcher.py:150-187`）、`state_dir`（`src/octop_browser/settings.py:78-92`） | 无 Chrome 时给出安装提示；状态目录回退旧名；CDN 探针全失败时按原顺序下载，见 [`../integrations/index.md`](../integrations/index.md) |
