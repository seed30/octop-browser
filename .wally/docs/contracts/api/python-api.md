---
kind: api-contract
scope: python-api
status: draft
origin: generated
source_paths: [src/octop_browser/__init__.py, src/octop_browser/tool_interface.py, src/octop_browser/session.py, src/octop_browser/models.py]
symbols: [__all__, browser_tool, BrowserSession, OctopSettings, ToolResult, ActionMetrics, TabInfo, InstallEvent, metrics_summary]
upstream: [contracts/api-reference.md, architecture/api-service.md]
downstream: [business/domain-models/tool-result-and-settings.md, operations/dev-and-test.md]
---

# Python SDK 入向契约（12 个导出与 20 个动作）

`src/octop_browser/__init__.py:15-28` 的 `__all__` 定义 12 个公共导出；`browser_tool`（`src/octop_browser/tool_interface.py:91`）与 `BrowserSession`（`src/octop_browser/session.py:174`）是两类主要调用入口，均返回 `ToolResult`。

## 1. 公共导出字典

| 导出名 | 类型 | 来源模块 | 用途 |
|---|---|---|---|
| `BrowserSession` | class | `src/octop_browser/session.py:174` | 有状态异步 API，支持 `async with await BrowserSession.create(...)` |
| `browser_tool` | async function | `src/octop_browser/tool_interface.py:91` | 无状态按 profile 复用会话的动作分发 |
| `BrowserMode` | `Literal["auto","headed","headless"]` | `src/octop_browser/mode.py:21` | 启动模式类型 |
| `OctopSettings` | dataclass | `src/octop_browser/settings.py:110` | 显式配置对象，可传给 `BrowserSession.create(settings=...)` |
| `settings` | 模块级单例 | `src/octop_browser/settings.py:185` | 导入时读取环境变量的全局配置 |
| `ToolResult` | Pydantic model | `src/octop_browser/models.py:20` | 动作结果包络 |
| `ActionMetrics` | Pydantic model | `src/octop_browser/models.py:10` | 单动作指标 |
| `TabInfo` | Pydantic model | `src/octop_browser/models.py:36` | 标签信息 |
| `InstallEvent` | TypedDict | `src/octop_browser/install.py:81` | 安装流事件结构 |
| `chromium_executable` / `ensure_chromium` / `install_chromium_stream` | function×3 | `src/octop_browser/install.py:94`、`:280`、`:486` | 安装相关（三项合计导出组） |

`__all__` 精确列出 12 个字符串（`src/octop_browser/__init__.py:15-28`）：除上表前 9 项外还有 3 个安装函数，故精确公共导出数为 12；`verify_chromium` 虽在 `install.__all__` 中，但未被包级 `__init__` 重导出（`src/octop_browser/install.py:68-74`）。

## 2. `browser_tool` 完整签名与 20 个动作

```text
browser_tool(action: str, profile: str = "default", headless: bool | None = None,
             mode: BrowserMode | None = None, urls: list[str] | None = None,
             **kwargs: Any) -> ToolResult
```

| 参数 | 类型 / 默认值 | 语义 |
|---|---|---|
| `action` | `str`，必填 | 必须在 `_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20-43`）内 |
| `profile` | `str="default"` | `_registry` 键与 Chrome user-data-dir 名 |
| `headless` | `bool|None=None` | 遗留布尔覆盖，优先于 `mode`，仅首次创建生效 |
| `mode` | `BrowserMode|None=None` | 其次于 `headless`，最后回落 `settings.browser_mode` |
| `urls` | `list[str]|None=None` | 首次创建时多标签打开；会话已存在时首 URL `navigate`、其余 `new_tab(force_new=True)` |
| `**kwargs` | `Any` | 原样传给 `getattr(sess, action)`，`TypeError` 映射为 `Invalid parameters` |

| 动作 | 主要 kwargs（对应 `BrowserSession` 方法） | 方法锚点 |
|---|---|---|
| `navigate` | `url` | `src/octop_browser/session.py:262` |
| `dom_tree` | `level`（默认 `interactive`） | `src/octop_browser/session.py:300` |
| `screenshot` | `crop=False`、`element_ref`、`full_page=False`、`path` | `src/octop_browser/session.py:348` |
| `click` | `ref`、`selector`、`x`、`y` | `src/octop_browser/session.py:377` |
| `type` | `text`、`ref`、`selector` | `src/octop_browser/session.py:396` |
| `fill` | `text`、`ref`、`selector` | `src/octop_browser/session.py:416` |
| `press` | `key` | `src/octop_browser/session.py:436` |
| `select` | `value`、`ref`、`selector` | `src/octop_browser/session.py:442` |
| `scroll` | `direction="down"`、`amount=300` | `src/octop_browser/session.py:462` |
| `hover` | `ref` | `src/octop_browser/session.py:473` |
| `eval_js` | `expression` | `src/octop_browser/session.py:485` |
| `wait` | `url_contains`、`text`、`selector`、`timeout_ms=10000` | `src/octop_browser/session.py:491` |
| `go_back` / `go_forward` / `reload` | 无 | `src/octop_browser/session.py:272`、`:280`、`:288` |
| `new_tab` | `url`、`force_new` | `src/octop_browser/session.py:563` |
| `switch_tab` | `tab_id` | `src/octop_browser/session.py:735` |
| `close_tab` | `tab_id` | `src/octop_browser/session.py:766` |
| `list_tabs` | 无 | `src/octop_browser/session.py:799` |
| `close_session` | `kill` | `src/octop_browser/tool_interface.py:125` |

## 3. `BrowserSession.create` 与生命周期

`create(profile="default", headless=None, mode=None, urls=None, profile_manager=None, settings=None)`（`src/octop_browser/session.py:199-250`）支持注入自定义 `ProfileManager` 与 `OctopSettings`（单测隔离的关键）；`__aenter__`/`__aexit__`（`:252-256`）使 `close()` 自动调用；`metrics_summary()`（`:875-881`）返回 `total_actions`、`total_duration_ms`、`total_estimated_tokens`、`errors` 四个键；`on(event)` 装饰器（[`../../business/domain-models/tool-result-and-settings.md`](../../business/domain-models/tool-result-and-settings.md)）注册 4 类钩子。

## 4. 错误分支与共变清单

- 未知 `action` 返回 `ToolResult(success=False, error="Unknown action '...'. Valid: [...]")`（`src/octop_browser/tool_interface.py:120-123`）。
- 会话创建异常、参数 `TypeError`、断连重试失败均通过 `_error_result`（`:46-54`）归一为 `ToolResult`，不向调用方抛异常。
- 新增 `BrowserSession` 方法需同步 `__all__`（若需导出）、`_KNOWN_ACTIONS`、[`cli-commands.md`](cli-commands.md)、[`mcp-tools.md`](mcp-tools.md) 与 `tests/unit/test_tool_interface.py`；模型字段变化见 [`../../business/domain-models/tool-result-and-settings.md`](../../business/domain-models/tool-result-and-settings.md)。
