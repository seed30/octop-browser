---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [pyproject.toml, src/octop_browser/cdp/client.py, src/octop_browser/cdp/launcher.py, src/octop_browser/settings.py, src/octop_browser/profile.py, src/octop_browser/record/recorder.py, src/octop_browser/record/store.py]
symbols: [CDPClient, _build_flags, get_page_ws_url, state_dir, Profile, _recorder_source, skill_path]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/boundary.md, architecture/module-dep-matrix.md]
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

汇总决定代码结构的硬性权衡、改动时易误踩的隐式耦合，以及**仍存在于源码但主链路未挂载或仅作历史兼容**的符号，防止 Agent 改错地方。

## 1. 核心架构决策与不可违背的工程约束

| 编号 | 决策主题 | 实现机制与源码锚点 | 硬约束 |
|---|---|---|---|
| `ADR-01` | 纯 CDP、不引入浏览器驱动 | 运行依赖仅 `websockets`/`pydantic`/`aiohttp`/`mcp`（`pyproject.toml:24-31`）；Playwright 只在安装期借用（`src/octop_browser/install.py:35-40`） | 禁止把 Playwright/Selenium 加入运行依赖或驱动路径 |
| `ADR-02` | 每页一个 WebSocket + 按 id 匹配 Future | `src/octop_browser/cdp/client.py:56-72`、`:152-177` | 不得跨页复用同一 `CDPClient`；切页必须新建客户端（`src/octop_browser/session.py:136-146`） |
| `ADR-03` | 登录态持久化只靠 profile 的 user-data-dir | `src/octop_browser/profile.py:165-174`、`src/octop_browser/cdp/launcher.py:193-195` | 不得新增 cookie/凭证独立路径 |
| `ADR-04` | `localhost` 不硬编码 | `_get_ws_url`/`_port_in_use`/`get_page_ws_url` 均读 `settings.cdp_host`（`src/octop_browser/cdp/launcher.py:369`、`:437`、`:640`） | 所有 HTTP 探测 host 必须来自配置 |
| `ADR-05` | 配置单例每次实例化重读环境 | `src/octop_browser/settings.py:109-185` 的 `field(default_factory=...)` | 单测应新建 `OctopSettings()`，不改模块级 `settings` |
| `ADR-06` | 录制产物磁盘契约优先 | `src/octop_browser/record/store.py:45-62` 的目录与原子写 | 事件行不可部分写入，manifest 用 tmp+replace |
| `ADR-07` | 提交门禁 `make all` | `Makefile:120-121`、`.githooks/pre-commit:23-24` | 不得用 `--no-verify` 落地红灯（紧急情况除外） |

## 2. 修改高危雷区与隐式耦合表

| 高危源码位置 | 涉及符号 | 隐蔽陷阱机制 | 安全修改动作 |
|---|---|---|---|
| `src/octop_browser/cdp/client.py:91-116` | `CDPClient.send` | 响应按 `id` 回填 Future；`error` 键存在即抛异常；`params` 用 `params or {}` | 新增事件监听不要复用命令 id 空间 |
| `src/octop_browser/actions/navigate.py:25-87` | `navigate`/`go_back`/`go_forward`/`reload` | 四个动作都必须先 `ref_cache.invalidate()`，否则下游按过期 nodeId 定位元素 | 任何新导航类动作同步清缓存 |
| `src/octop_browser/profile.py:143-149` | `_save_ports` | **全量覆盖写** `json.dumps(ports, sort_keys=True)`，只追加不合并会丢既有 profile 端口 | 先 `_load_ports()` 再写回完整字典 |
| `src/octop_browser/profile.py:24-30` | 旧状态文件名 | `.harness-browser-*` 作为 fallback，删掉会让旧 profile 重新分配端口/丢失黏滞 tab | 保留 legacy 读取分支 |
| `src/octop_browser/settings.py:74-92` | `state_dir` | `~/.harness-browser` 回退保证旧登录态与录制不孤儿化 | 不要简化为单一路径 |
| `src/octop_browser/cdp/launcher.py:618-671` | `get_page_ws_url` | 选页优先级为黏滞 id → 首个非 blank → 任意 page；选中后写回 target 文件 | 改选页规则要同步 `Profile.save_target` |
| `src/octop_browser/record/recorder.py:152-163` | `_recorder_source` | 运行期读取包内 `record/injected/recorder.js`；wheel 未打包该文件会静默失效 | 改注入路径须核对 `pyproject.toml:52-53` 的打包范围 |
| `src/octop_browser/record/store.py:64-76` | `write_manifest` | 用 `.json.tmp` + `replace` 原子替换，直接覆盖 `manifest.json` 会破坏并发一致性 | 沿用 tmp 路径 |
| `src/octop_browser/record/replay.py:499-557` | `_selector_xpath_js` | 字符串占位符 `__SELECTORS__`/`__XPATH__`/`__KIND__`/`__TEXT__` 逐个 replace；值未 `json.dumps` 会造成 JS 注入 | 保持 `json.dumps(..., ensure_ascii=False)` |
| `src/octop_browser/install.py:280-369` 与 `:486-620` | `ensure_chromium` / `install_chromium_stream` | 同一安装管线的同步与流式两份实现，只改一份会造成 CLI 与 MCP 行为分叉 | 双份同步修改 |

## 3. 存量死路径与历史兼容保留代码警示

| 存量代码位置 | 符号 | 当前真实状态 | 真正生效的主入口 |
|---|---|---|---|
| `src/octop_browser/tool_interface.py:18` | `_global_hooks` | 定义后全仓无读写点，预留全局钩子注册表 | `src/octop_browser/hooks.py:19` 的 `HooksMixin` |
| `src/octop_browser/hooks.py:14-16`、`:33-34` | `page_navigated` | 在 `_VALID_EVENTS` 中保留但注释明确「无代码路径触发」，仅测试 `_fire` 手动触发 | `before_action` / `after_action` / `action_error` |
| `src/octop_browser/actions/capture.py:90-101` | `crop` | 参数仍透传（`src/octop_browser/session.py:350`、`:364`），但注释写明「Reserved for future use; currently has no independent effect」 | `element_ref` 与 `full_page` 的 `clip` 逻辑（`:130-168`） |
| `src/octop_browser/install.py:623-625` | `_have_npx` | 自述为「Test helper; kept for symmetry」的探针，无调用点 | `_pip_install_candidates` / `_playwright_install_cmd` |
| `src/octop_browser/record/store.py:40-43` | `skill_path(draft=False)` 的 `final.skill.md` | 路径计算存在，但 `write_skill` 主链路只写 `draft.skill.md` | `src/octop_browser/record/recorder.py:123-126` |
| `src/octop_browser/cdp/client.py:118-122` | `send_passive` | 主链路不调用，仅 `tests/unit/test_idle.py:108` 用它验证「不刷新空闲截止时间」 | `send(track_activity=True)` |
| `src/octop_browser/install.py:76-78` | `HARNESS_SKIP_PLAYWRIGHT_PIP` | 旧环境变量别名，仅为兼容已有部署脚本 | `OCTOP_SKIP_PLAYWRIGHT_PIP` |
| `src/octop_browser/profile.py:29-30` | `.harness-browser-target.json` / `.harness-browser-profiles.json` | 旧状态文件名回退，新装不再写入 | `.octop-browser-target.json` / `.octop-browser-profiles.json` |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 触及上表任一高危位置，先按 [`dev-and-test.md`](dev-and-test.md) 的模块→单测映射跑对应套件，再跑 `make all`。
- 处理 `origin: human` / `status: verified` 文档或 SOP 权威页时只报漂移，不覆盖，见 [`boundary.md`](boundary.md)。
- 评估改动影响面前查 [`../architecture/module-dep-matrix.md`](../architecture/module-dep-matrix.md) 的高扇入底座列表。
