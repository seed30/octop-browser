---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/cdp/client.py, src/octop_browser/record/daemon.py, src/octop_browser/install.py, src/octop_browser/settings.py]
symbols: [browser_tool, CDPClient, send_request, ensure_chromium, OctopSettings]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md]
---

# 上下游集成与调用拓扑总览

本仓是本地 Python 库/CLI/MCP 服务：**上游是 AI Agent、MCP 客户端、CLI 用户与环境变量**，**下游是本机或远程 Chromium 的 CDP 端点、独立录制守护进程、Playwright 安装器与 Linux 包管理器**；无数据库、无外部账号服务。

## 1. 上下游调用拓扑图

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        Agent["AI Agent / MCP Client"]
        CLI["CLI 用户"]
        Env["环境变量与客户端配置"]
    end
    subgraph internal ["本仓编排与封装层"]
        Entry["协议接入 (mcp_server / cli / browser_tool)"]
        Core["会话内核 (session / cdp / actions)"]
        Wrap["业务封装 (recorder / replay / install)"]
    end
    subgraph outbound ["外部下游系统"]
        CDP["Chromium CDP (HTTP 与 WebSocket)"]
        Daemon["录制守护进程 (Unix Socket)"]
        CDN["Playwright 安装器与 CDN"]
        Pkg["Linux 包管理器 / pkill"]
    end
    Agent --> Entry
    CLI --> Entry
    Env --> Entry
    Entry --> Core
    Entry --> Wrap
    Core --> CDP
    Wrap --> Daemon
    Wrap --> CDN
    CDN --> Pkg
    Wrap --> CDP
```

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 | 源码路径 | 直接上游调用方 | 调用的仓内下游模块 | 调用的外部下游 | 组件页 |
|---|---|---|---|---|---|
| 协议接入 | `src/octop_browser/mcp_server.py:22` | MCP 客户端 | `tool_interface`、`record.*` | [record-daemon](downstream/record-daemon.md)、[playwright-installer](downstream/playwright-installer.md) | [`../architecture/api-service.md`](../architecture/api-service.md) |
| 无状态分发 | `src/octop_browser/tool_interface.py:91` | CLI / MCP / Python 框架 | `session.BrowserSession` | 间接 [chromium-cdp](downstream/chromium-cdp.md) | [`../architecture/api-service.md`](../architecture/api-service.md) |
| 会话内核 | `src/octop_browser/session.py:174` | `browser_tool` | `cdp.*`、`actions.*`、`dom.*` | [chromium-cdp](downstream/chromium-cdp.md) | [`../architecture/core-engine.md`](../architecture/core-engine.md) |
| 录制引擎 | `src/octop_browser/record/recorder.py:304` | daemon / CLI / MCP | `record.store`、`record.semantic` | [chromium-cdp](downstream/chromium-cdp.md) | [`../architecture/record-engine.md`](../architecture/record-engine.md) |
| 安装管线 | `src/octop_browser/install.py:280` | CLI `install-browser` / MCP `install_browser` | `linux_deps`、`playwright_download` | [playwright-installer](downstream/playwright-installer.md)、[system-package-managers](downstream/system-package-managers.md) | [`../architecture/data-and-adapter.md`](../architecture/data-and-adapter.md) |
| 配置源 | `src/octop_browser/settings.py:110` | 全仓 | `mode`、`profile` | 无（进程环境只读） | [`../contracts/configuration.md`](../contracts/configuration.md) |

## 3. 外部下游依赖系统全量清单

| 下游系统 | 承担职责 | 协议与成功判定 | 底层传输 | 本仓业务封装（参数组装层） | 超时 / 重试 | 契约专页 |
|---|---|---|---|---|---|---|
| Chromium CDP | 浏览器全部控制与页面读取 | JSON-RPC（`error` 键缺席） + HTTP 200 | `websockets` + `aiohttp`（`src/octop_browser/cdp/client.py:67`、`:382`） | `src/octop_browser/cdp/client.py`、`actions/*`、`session.py` | `cdp_timeout=30.0`；启动轮询 20×0.25s | [chromium-cdp.md](downstream/chromium-cdp.md) |
| 录制守护进程 | 长生命周期录制会话 | 单行 JSON，`ok` 布尔 | Unix domain socket（`src/octop_browser/record/daemon.py:149`） | `src/octop_browser/record/daemon.py`、`cli.py`、`mcp_server.py` | 5.0s 请求 / 30×0.1s 就绪 | [record-daemon.md](downstream/record-daemon.md) |
| Playwright 安装器与 CDN | 下载 Chromium 二进制 | `--version` 返回码 0 | subprocess + HTTP Range 探针（`src/octop_browser/playwright_download.py:83`） | `src/octop_browser/install.py`、`playwright_download.py` | 探针 4.0s、校验 10s、3 个候选 | [playwright-installer.md](downstream/playwright-installer.md) |
| Linux 包管理器 / pkill | 共享库、CJK 字体、干净启动 | `returncode == 0` | subprocess `shell=False`（`src/octop_browser/linux_deps.py:190`） | `src/octop_browser/linux_deps.py`、`cdp/launch_prep.py` | `pkill` 5s | [system-package-managers.md](downstream/system-package-managers.md) |

## 4. 下游契约分层与三明治夹层核验

| 层级 | 本仓文件 | 本页对应登记 | 是否展开业务字典 |
|---|---|---|---|
| 传输底座 | `src/octop_browser/cdp/client.py` | 第 3 行 Chromium CDP 的底层传输列 | 否，由下游专页展开 |
| 业务封装（CDP 命令） | `src/octop_browser/actions/*`、`session.py` | 第 3 行「本仓业务封装」列 | 是，见 [chromium-cdp.md](downstream/chromium-cdp.md) 第 3 节 |
| 业务封装（socket 请求） | `src/octop_browser/cli.py`、`mcp_server.py`、`record/daemon.py` | 第 2 行协议接入与录制引擎 | 是，见 [record-daemon.md](downstream/record-daemon.md) 第 3 节 |
| 业务封装（安装/宿主命令） | `src/octop_browser/install.py`、`linux_deps.py` | 第 2 行安装管线 | 是，见 [playwright-installer.md](downstream/playwright-installer.md) 与 [system-package-managers.md](downstream/system-package-managers.md) |

字段级入向 → 出向变形规则见 [topology-and-mapping.md](topology-and-mapping.md)；仓内依赖边与影响面见 [`../architecture/module-dep-matrix.md`](../architecture/module-dep-matrix.md)。环境变量注入点统一由 `src/octop_browser/settings.py:66-106` 的 `_env_*` 辅助函数读取，配置全集见 [`../contracts/configuration.md`](../contracts/configuration.md)。
