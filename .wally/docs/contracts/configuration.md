---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [src/octop_browser/settings.py, src/octop_browser/record/settings.py, src/octop_browser/cdp/launcher.py, src/octop_browser/cdp/launch_prep.py, src/octop_browser/mcp_server.py, src/octop_browser/install.py, src/octop_browser/playwright_download.py, src/octop_browser/mode.py]
symbols: [OctopSettings, RecordReplaySettings, _env_tristate, _should_disable_sandbox, _should_disable_gpu, _should_disable_dev_shm, _skip_pip_bootstrap, build_download_candidates, has_desktop_environment]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md, business/chromium-install-flow.md]
---

# 配置项、环境变量与动态开关全集

`OctopSettings`（`src/octop_browser/settings.py:110`）是浏览器侧唯一配置源，`RecordReplaySettings`（`src/octop_browser/record/settings.py:23`）是录制侧配置源；二者字段均用 `field(default_factory=...)`，每次实例化重读 `os.environ`。

## 1. 配置覆盖优先级链

`BrowserSession.create` 的 `settings=` 显式对象 / `headless=` 与 `mode=` 参数 > 进程环境变量（`os.environ.get` 系列辅助函数 `src/octop_browser/settings.py:66-106`） > 代码硬编码默认值；模块级 `settings` 单例在**导入时**读取一次（`src/octop_browser/settings.py:183-185`），测试应新建 `OctopSettings()` 而非修改单例。

## 2. 进程环境变量全集（100% 扫描 `getenv` / `environ`）

| 环境变量名 | 类型 | 代码默认值 | 控制行为 | 读取锚点 |
|---|---|---|---|---|
| `BROWSER_USE_PROFILES_DIR` | `Path` | `state_dir()/profiles` | Chrome user-data-dir 根目录 | `src/octop_browser/settings.py:128-132` |
| `BROWSER_USE_SCREENSHOTS_DIR` | `Path` | `state_dir()/screenshots` | 截图 PNG 输出根目录 | `src/octop_browser/settings.py:133-138` |
| `BROWSER_USE_CDP_HOST` | `str` | `localhost` | CDP HTTP/WebSocket 主机，非本地时追加 `--remote-debugging-address` | `src/octop_browser/settings.py:139-143` |
| `BROWSER_USE_CDP_PORT_START` | `int` | `9222` | profile 起始端口，避让已占用端口 | `src/octop_browser/settings.py:144-146` |
| `BROWSER_USE_CHROME_BIN` | `str?` | 自动探测 | `find_chrome` 第一优先级 | `src/octop_browser/settings.py:147-149` |
| `BROWSER_USE_CDP_TIMEOUT` | `float` | `30.0` | CDP 命令响应等待秒数 | `src/octop_browser/settings.py:150-152` |
| `BROWSER_USE_LAUNCH_RETRIES` | `int` | `20` | `/json/version` 轮询次数 | `src/octop_browser/settings.py:153-155` |
| `BROWSER_USE_LAUNCH_DELAY` | `float` | `0.25` | 每次轮询间隔秒数 | `src/octop_browser/settings.py:156-158` |
| `BROWSER_USE_CDP_WS_URL` | `str?` | 无 | 直连远程 Chrome，绕过 launcher 且禁用切页 | `src/octop_browser/settings.py:159-161` |
| `BROWSER_USE_IDLE_TIMEOUT_MINUTES` | `float` | `0.0`（禁用） | 空闲回收阈值，换算 `×60` 秒 | `src/octop_browser/settings.py:162-164` |
| `BROWSER_USE_VIEWPORT_WIDTH` | `int` | `1440` | `Emulation.setDeviceMetricsOverride.width` | `src/octop_browser/settings.py:165-167` |
| `BROWSER_USE_VIEWPORT_HEIGHT` | `int` | `900` | `setDeviceMetricsOverride.height` | `src/octop_browser/settings.py:168-170` |
| `BROWSER_USE_CDP_MAX_MESSAGE_SIZE` | `int?` | `33554432`，设为 `0` 得 `None` | WebSocket 最大帧，规避 1009 | `src/octop_browser/settings.py:171-177` |
| `BROWSER_USE_MODE` | `BrowserMode` | `auto` | 经 `normalize_mode` 归一 | `src/octop_browser/settings.py:178-180` |
| `BROWSER_USE_NO_SANDBOX` | 三态布尔 | 按内核探测 | `1/true/yes/on` 强制 `--no-sandbox`；`0/...` 强制关闭探测 | `src/octop_browser/cdp/launcher.py:302-304` |
| `BROWSER_USE_DISABLE_GPU` | 三态布尔 | headless 时 True | `_should_disable_gpu` 的显式覆盖 | `src/octop_browser/cdp/launcher.py:263` |
| `BROWSER_USE_DISABLE_DEV_SHM_USAGE` | 三态布尔 | Linux 时 True | `_should_disable_dev_shm` 的显式覆盖 | `src/octop_browser/cdp/launcher.py:277` |
| `DISPLAY` / `WAYLAND_DISPLAY` | `str?` | 无 | Linux 桌面环境判定与日志 | `src/octop_browser/mode.py:52`、`:72-73` |
| `PLAYWRIGHT_BROWSERS_PATH` | `Path` | 平台默认缓存 | Playwright 二进制根目录 | `src/octop_browser/cdp/launcher.py:95` |
| `LOCALAPPDATA` / `PROGRAMFILES` / `PROGRAMFILES(X86)` | `str?` | 无 | Windows Chrome/Playwright 安装路径 | `src/octop_browser/cdp/launcher.py:102`、`:138-140` |
| `USERNAME` / `USER` | `str` | `default` | 无 `getuid` 时临时目录后缀 | `src/octop_browser/cdp/launch_prep.py:49-53` |
| `XDG_RUNTIME_DIR` | `str` | 由 `ensure_xdg_runtime_dir` 生成 | Linux 启动前注入并同步 `os.environ` | `src/octop_browser/cdp/launch_prep.py:76-78`、`:217-218` |
| `BROWSER_USE_PROFILES_DIR`（子进程注入） | `str` | `profile.data_dir.parent` | 仅注入 Chrome 子进程 env，不改全局 settings | `src/octop_browser/cdp/launch_prep.py:216` |
| `BROWSER_RECORD_REPLAY_DIR` | `Path` | `state_dir()/record-replay` | 录制/回放产物与 daemon.sock 根目录 | `src/octop_browser/record/settings.py:24-29` |
| `BROWSER_RECORD_MAX_EVENT_BYTES` | `int` | `65536` | 单事件字节上限 | `src/octop_browser/record/settings.py:30-32` |
| `BROWSER_RECORD_MAX_EVENTS_PER_SECOND` | `int` | `100` | 每秒事件速率上限 | `src/octop_browser/record/settings.py:33-35` |
| `MCP_PORT` | `int` | 未设置走 stdio | 启用 SSE HTTP 服务 | `src/octop_browser/mcp_server.py:491`、`:498` |
| `MCP_HOST` | `str` | `0.0.0.0` | SSE 监听地址 | `src/octop_browser/mcp_server.py:499` |
| `PLAYWRIGHT_DOWNLOAD_HOST` | `str` | 官方 CDN | 自定义下载源，注入子进程 env | `src/octop_browser/playwright_download.py:18`、`:51` |
| `OCTOP_SKIP_PLAYWRIGHT_PIP` / `HARNESS_SKIP_PLAYWRIGHT_PIP` | 布尔 | 未设置 | 跳过 pip 引导 | `src/octop_browser/install.py:76-78`、`:123-125` |
| `OCTOP_MULTI_PIP_BOOTSTRAP` / `HARNESS_MULTI_PIP_BOOTSTRAP` | 布尔 | 未设置 | 允许尝试第二个 pip 命令 | `src/octop_browser/install.py:145-149` |

`_env_tristate`（`src/octop_browser/cdp/launcher.py:235-249`）把 `1/true/yes/on` 归一 True、`0/false/no/off` 归一 False、未设置或无法识别返回 None。写入型环境变量另有 `NO_COLOR=1`、`FORCE_COLOR=0`、`NODE_DISABLE_COLORS=1`（`src/octop_browser/playwright_download.py:159-161`）与 apt 命令前缀 `DEBIAN_FRONTEND=noninteractive`（`src/octop_browser/linux_deps.py:255-257`），均为子进程输出控制，不作为输入开关。

## 3. 动态运行时策略与状态目录

| 配置域 | 键 / 规则 | 默认值 | 生效时机与副作用 | 锚点 |
|---|---|---|---|---|
| 状态目录 | `state_dir()` 优先 `~/.octop-browser`，回退 `~/.harness-browser` | `.octop-browser` | 保留旧版登录态与录制产物 | `src/octop_browser/settings.py:74-92` |
| 启动模式 | `auto` → `not has_desktop_environment()` | 无桌面即 headless | `BrowserSession.create` 时 | `src/octop_browser/mode.py:55-75` |
| 沙箱探测 | `_USER_NS_CACHE` 进程级缓存 | None | 用子进程 `unshare(CLONE_NEWUSER)` 探测一次 | `src/octop_browser/cdp/launcher.py:312-347` |
| 空闲回收 | `idle_controller_for` 仅在本地主机且未设 `cdp_ws_url` 时生效 | 禁用 | 连接建立后 `start()` | `src/octop_browser/idle.py:132-151` |
| 下载竞速 | 候选 = custom / npmmirror / official，最多 3 线程 | 官方兜底 | 每次安装管线 | `src/octop_browser/playwright_download.py:46-80`、`:122` |

## 4. 下游服务端点与凭据安全规则

| 下游目标 | 地址来源 | 凭据规则 | 未配置回退 | 锚点 |
|---|---|---|---|---|
| 本地/远程 Chrome CDP | `cdp_host` + `cdp_port` 或 `BROWSER_USE_CDP_WS_URL` | 无鉴权；登录态靠 `--user-data-dir` | 无 WS URL 时本地启动；非本地主机拒绝启动 | `src/octop_browser/session.py:55-62` |
| 录制 daemon socket | `RecordReplaySettings.base_dir / "daemon.sock"` | 无鉴权，仅本机 unix socket | 未运行时 `ensure_daemon()` 拉起 | `src/octop_browser/record/daemon.py:132-133` |
| Playwright CDN | `PLAYWRIGHT_DOWNLOAD_HOST` 或内置两源 | 无凭据 | 探针全失败时按原顺序尝试 | `src/octop_browser/playwright_download.py:46-80`、`:138-140` |
| PyPI 发布 | `PYPI_TOKEN`/交互输入（Makefile）、CI `secrets.PYPI_API_TOKEN` | 令牌不入库、不回显 | 无令牌时中止发布 | `Makefile:81-102`、`.github/workflows/release.yml:72` |

完整构建与门禁命令见 [`../operations/dev-and-test.md`](../operations/dev-and-test.md)；运行期目录树见 [`../operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md)。
