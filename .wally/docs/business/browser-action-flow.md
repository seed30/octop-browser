---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/actions/navigate.py, src/octop_browser/hooks.py, src/octop_browser/mode.py]
symbols: [browser_tool, BrowserSession.create, _record, HooksMixin._fire, resolve_headless, normalize_mode]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/chromium-cdp.md, business/domain-models/tool-result-and-settings.md]
---

# `WF-01` · 浏览器会话创建与动作执行

触发于任一 CLI 动作、MCP 工具或 `browser_tool` 调用；同步 asyncio 执行，最终产出 `ToolResult` 与可选磁盘 PNG，Chrome 进程在调用结束后继续存活以支持跨进程接续。

## 1. 符号级端到端执行调用树

```text
Trigger: browser_tool(action, profile, mode, **kwargs) -> src/octop_browser/tool_interface.py:91
  ├─ [Step 1: 白名单] :120 action not in _KNOWN_ACTIONS -> _error_result("Unknown action ...")
  ├─ [Step 2: 短路] :125 action == "close_session" -> sess.close(kill=...) 或 terminate_browser
  ├─ [Step 3: 会话] :164 _get_or_create_session -> :64 BrowserSession.create
  │    ├─ [mode] src/octop_browser/session.py:231-235 headless 显式 > mode > cfg.browser_mode
  │    ├─ [connect] src/octop_browser/session.py:49-72 cdp_ws_url 直连或 launch_or_attach
  │    └─ [urls] src/octop_browser/session.py:241-248 首 URL navigate，其余 new_tab
  ├─ [Step 4: 分发] :180 getattr(sess, action)(**kwargs)
  │    └─ [hook] src/octop_browser/session.py:263 _fire("before_action") -> 动作体 -> _record(result)
  ├─ [Step 5: 异常] :183 TypeError -> _error_result；:186 断连错误 -> _drop_session + 一次重试
  └─ [Step 6: 记录] src/octop_browser/session.py:895-903 _fire("after_action" / "action_error")
```

## 2. 分阶段业务规则与分支判定表

| 阶段 | 负责函数 | 精确条件 / 阈值 | 命中分支行为 | 数据副作用 |
|---|---|---|---|---|
| 动作准入 | `src/octop_browser/tool_interface.py:120` | `action not in _KNOWN_ACTIONS` | 返回 `Unknown action '...'. Valid: [...]` | 无 |
| 模式归一 | `src/octop_browser/mode.py:26-40` | 值不在 `("auto","headed","headless")` | 抛 `ValueError("Invalid browser mode ...")`；空/None 回落 `auto` | 无 |
| 桌面判定 | `src/octop_browser/mode.py:43-52` | macOS/Windows 恒真；Linux 需 `DISPLAY` 或 `WAYLAND_DISPLAY` | `resolve_headless("auto") = not has_desktop_environment()` | 决定 `--headless=new` |
| 远程启动红线 | `src/octop_browser/cdp/launcher.py:517-523` | `cdp_host not in ("localhost","127.0.0.1")` | 抛 `Cannot launch Chrome on remote host ...` | 不启动进程 |
| 导航完成 | `src/octop_browser/actions/navigate.py:37-51` | `result.errorText` 非空 → 失败；`Page.loadEventFired` 等待 `5.0s` 超时则忽略 | 成功文本 `Navigated to <url>` | `ref_cache.invalidate()` |
| 等待轮询 | `src/octop_browser/session.py:500-544` | `deadline = monotonic + max(timeout_ms,0)/1000`；每轮 `asyncio.sleep(0.25)` | 条件全真返回 `Wait condition satisfied`；超时返回 `Timeout waiting for condition` | 无 |
| 断连重试 | `src/octop_browser/tool_interface.py:186-210` | `CDPSessionError` 且消息含 `not connected`/`connection lost` | 丢弃会话重建并重试一次 | `_registry` 删除再写入 |

`_record`（`src/octop_browser/session.py:895-903`）累加 `_action_count`、`_total_duration_ms`、`_total_estimated_tokens`，失败时 `_errors += 1` 并触发 `action_error`，成功触发 `after_action`；`metrics_summary()`（`:875-881`）输出 4 个聚合键。`HooksMixin._fire`（`src/octop_browser/hooks.py:45-53`）对每个回调单独 try/except，回调异常只记日志不中断动作。

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> unregistered
    unregistered --> registered: _get_or_create_session 成功
    registered --> acting: before_action 触发
    acting --> registered: after_action 触发
    acting --> registered: action_error 触发
    registered --> reconnecting: CDPSessionError 断连
    reconnecting --> registered: 单次重试成功
    reconnecting --> unregistered: 重试失败
    registered --> [*]: close_session
```

- **不可违反的业务不变量**：同一 profile 在同一进程内只对应一个 `BrowserSession`（`src/octop_browser/tool_interface.py:63-68`）；跨进程接续依赖 Chrome 端口与 `.octop-browser-target.json` 黏滞 target id，不依赖内存注册表。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 检测条件 | 保护 / 回滚动作 |
|---|---|---|
| 断连后动作重放 | `src/octop_browser/tool_interface.py:83-88` | 丢弃旧会话、重建并重试一次，避免无限重连 |
| 新标签导航失败 | `src/octop_browser/session.py:614-630` | `_close_failed_new_target` 先切回旧 target 再 `Target.closeTarget`（`:658-673`） |
| 创建会话异常 | `src/octop_browser/tool_interface.py:167-168` | 返回 `Failed to create session: ...` 失败包络 |
| 参数不匹配 | `src/octop_browser/tool_interface.py:183-184` | `Invalid parameters for '...'` 而非抛出到 CLI |
| 空闲 Chrome 被回收 | `src/octop_browser/idle.py:98-109` | 回收后控制器退役，下次动作自然触发新会话创建 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 入向参数与分发入口：`src/octop_browser/tool_interface.py:20`、[`../contracts/api-reference.md`](../contracts/api-reference.md)。
2. 动作实现与钩子：`src/octop_browser/session.py:262`、[`../architecture/core-engine.md`](../architecture/core-engine.md)。
3. 下游字典拼装：[`../integrations/downstream/chromium-cdp.md`](../integrations/downstream/chromium-cdp.md)；状态模型见 [`domain-models/tool-result-and-settings.md`](domain-models/tool-result-and-settings.md)。
4. 必跑回归：`uv run pytest tests/unit/test_tool_interface.py tests/unit/test_hooks.py tests/unit/test_navigate_actions.py -q`，命令表见 [`../operations/dev-and-test.md`](../operations/dev-and-test.md)。
