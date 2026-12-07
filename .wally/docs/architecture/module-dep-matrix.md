---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [src/octop_browser/session.py, src/octop_browser/tool_interface.py, src/octop_browser/record/replay.py, src/octop_browser/record/recorder.py, src/octop_browser/cdp/launcher.py, src/octop_browser/install.py, src/octop_browser/idle.py]
symbols: [BrowserSession, browser_tool, ReplayRunner, RecordController, launch_or_attach, ensure_chromium, reap_now]
upstream: [architecture/index.md]
downstream: [operations/pitfalls-and-adr.md]
---

# 仓内模块依赖矩阵与影响面图谱

刻画仓内模块之间真实调用边、高扇入底座枢纽与函数内延迟导入边界，供 Agent 评估重构波及范围；单仓模式无 `repo_deps` 跨仓边。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    CLI["cli.py"] --> TI["tool_interface.py"]
    MCP["mcp_server.py"] --> TI
    MCP --> RD["record/daemon.py"]
    TI --> S["session.py"]
    S --> CDP["cdp/client.py 与 launcher.py"]
    S --> ACT["actions 与 dom"]
    RD --> RC["record/recorder.py"]
    RC --> ST["record/store.py"]
    RC --> SEM["record/semantic.py"]
    RP["record/replay.py"] --> TI
    RP --> ST
    INST["install.py"] --> LD["linux_deps.py 与 playwright_download.py"]
    IDLE["idle.py"] --> TI
    IDLE --> CDP
```

## 2. 模块×模块真实调用边明细

| 调用方 | 被调方 | 耦合介质 | 契约符号 | 证据锚点 |
|---|---|---|---|---|
| [`ui-and-cli.md`](ui-and-cli.md) | `tool_interface` | 同步函数调用 | `browser_tool(...)` | `src/octop_browser/cli.py:523-525` |
| [`api-service.md`](api-service.md) | `session` | 动态 `getattr` 分发 | `BrowserSession.<action>` | `src/octop_browser/tool_interface.py:180-181` |
| `mcp_server` | `record.daemon` | Unix socket / 进程 | `send_request`、`ensure_daemon` | `src/octop_browser/mcp_server.py:401`、`:426` |
| `session` | `cdp.launcher` | 同步函数调用 | `launch_or_attach`、`get_page_ws_url` | `src/octop_browser/session.py:59-62` |
| `session` | `actions`/`dom` | 同步函数调用 | `DOMBuilder`、`nav_actions.navigate` | `src/octop_browser/session.py:320-326`、`:266-268` |
| `record.recorder` | `cdp.client`/`launcher` | 同步函数调用 | `CDPClient.connect`、`launch_or_attach` | `src/octop_browser/record/recorder.py:336-339` |
| `record.recorder` | `record.semantic`/`skill_generator`/`store` | 同步函数调用 | `SemanticProcessor.process`、`SkillGenerator.generate` | `src/octop_browser/record/recorder.py:117-126` |
| `record.replay` | `tool_interface` | 同步函数调用 | `browser_tool` | `src/octop_browser/record/replay.py:56`、`:120` |
| `record.replay` | `record.matcher`/`store` | 同步函数调用 | `match_target`、`read_steps` | `src/octop_browser/record/replay.py:31`、`:117` |
| `install` | `linux_deps`/`playwright_download` | 同步与 `asyncio.to_thread` | `build_install_steps`、`race_download_sources` | `src/octop_browser/install.py:202`、`:332` |
| `idle` | `tool_interface` / `cdp.launcher` | 函数内延迟导入 | `_drop_session`、`terminate_browser` | `src/octop_browser/idle.py:75-76` |
| `tool_interface` | `cdp.launcher` / `profile` | 函数内延迟导入 | `terminate_browser`、`ProfileManager.get_or_create` | `src/octop_browser/tool_interface.py:141-147` |
| `cdp.launcher` | `cdp.launch_prep` | 函数内延迟导入 | `prepare_chrome_launch`、`recover_profile` | `src/octop_browser/cdp/launcher.py:536-541` |

## 3. 变更爆炸半径与架构审计

- **高扇入核心底座（改签名必须全仓搜索调用点并跑全量单测）**：
  1. `src/octop_browser/cdp/client.py` 的 `CDPClient.send`：被 `session`、`actions/*`、`record.recorder`、`launcher.terminate_browser` 间接调用，是所有出向命令的唯一封装（`src/octop_browser/cdp/client.py:75-116`）。
  2. `src/octop_browser/tool_interface.py` 的 `browser_tool`：CLI、MCP、`record.replay` 三类入口共用（`src/octop_browser/tool_interface.py:91`），`_KNOWN_ACTIONS` 是硬白名单。
  3. `src/octop_browser/settings.py` 的 `OctopSettings`：全仓 14 个字段被会话、启动器、录制、空闲回收读取（`src/octop_browser/settings.py:109-185`）。
  4. `src/octop_browser/record/store.py` 的 `RecordingStore`：录制、语义化、回放、CLI、MCP 五处共用（`src/octop_browser/record/store.py:14`）。
- **循环依赖与函数内延迟导入记录**：为规避 `idle → tool_interface → session → idle` 与 `launcher → launch_prep → profile` 的环，延迟导入集中在 `src/octop_browser/idle.py:75-76`、`src/octop_browser/tool_interface.py:141-142`、`src/octop_browser/cdp/launcher.py:485-488`、`:536-539`、`src/octop_browser/session.py:156-158`、`src/octop_browser/mcp_server.py:489-496`；均为打破导入环或按需加载可选依赖，**未发现真实运行时环**。
- **内嵌子仓 / 跨进程边界**：无 `vendor/` 或 `sandbox/` 内嵌子仓；`record.daemon` 是同仓独立进程（socket 边界见 [`../integrations/downstream/record-daemon.md`](../integrations/downstream/record-daemon.md)），`record/injected/recorder.js` 是注入浏览器的 JS 资产（见 [`../operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md)）。

## 4. 跨仓依赖矩阵（`repo_deps`）

**单仓模式**：本仓无 `repo_deps` 跨仓依赖边，外部下游依赖统一见 [`../integrations/index.md`](../integrations/index.md) 的 4 个下游系统，跨仓环检测结论为「无跨仓依赖，不存在环」。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 改动第 3 节任一高扇入底座后，按顺序检查 [`index.md`](index.md) 组件表 → 第 2 节调用边 → [`../operations/dev-and-test.md`](../operations/dev-and-test.md) 的模块→单测映射，最后执行 `make all`。
- 新增函数内延迟导入需在本页第 3 节登记原因，避免后续误判为死代码。
