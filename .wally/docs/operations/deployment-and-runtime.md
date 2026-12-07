---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [pyproject.toml, Makefile, .github/workflows/release.yml, src/octop_browser/settings.py, src/octop_browser/record/settings.py, src/octop_browser/cdp/launcher.py]
symbols: [state_dir, socket_path, pid_path, find_chrome, _build_flags, _get_ws_url]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md, operations/boundary.md]
---

# 部署产物、进程拓扑与持久化目录契约

本仓是 Python 库/CLI/MCP 服务，无 Dockerfile、无常驻 HTTP 服务镜像；发布产物为 wheel + sdist，运行期进程为本仓 Python 进程、被拉起的 Chrome 子进程、可选的独立 record daemon 与安装器子进程。

## 1. 构建资产清单

| 构建文件 | 构建产物 | 关键约束 |
|---|---|---|
| `pyproject.toml:5-6`（hatchling） | wheel + sdist | `requires-python >= 3.11`，`[tool.hatch.build.targets.wheel] packages = ["src/octop_browser"]`（`pyproject.toml:52-53`） |
| `Makefile:64-77` 的 `make build` | `dist/` 下 wheel 与 sdist | 清 `dist/` 与 `build/`，优先 `uv build` |
| `.github/workflows/release.yml:22-55` | `dist` artifact | `v*` 标签触发，先 `make test` 再 `make build`，`environment: pypi` 发布（`:57-72`） |
| `pyproject.toml:49-50` | `octop-browser` 控制台脚本 | 指向 `octop_browser.cli:main` |
| `pyproject.toml:24-31` | 运行依赖 | `websockets>=12.0`、`pydantic>=2.0`、`aiohttp>=3.9`、`mcp>=1.9,<3`；无 Playwright 运行依赖 |

发布链：`.github/workflows/auto-tag-on-release.yml:29-74` 从 `pyproject.toml` 读版本打 `v<version>` 标签并 `gh workflow run release.yml`；`release.yml` 的 publish 用 `secrets.PYPI_API_TOKEN`，随后建 GitHub Release 并 dispatch `sync-main-to-develop.yml`。

## 2. 运行期持久化数据目录树契约

```text
<state_dir()>/                         # ~/.octop-browser 或旧名 ~/.harness-browser
├── profiles/                          # BROWSER_USE_PROFILES_DIR
│   ├── .octop-browser-profiles.json    # profile -> cdp_port
│   └── <profile>/
│       ├── .octop-browser-target.json  # 黏滞 page target id
│       └── SingletonLock/SingletonCookie/SingletonSocket  # 启动前清除
├── screenshots/                       # BROWSER_USE_SCREENSHOTS_DIR
│   └── octop-<timestamp_ms>.png
└── record-replay/                     # BROWSER_RECORD_REPLAY_DIR
    ├── daemon.sock
    ├── daemon.pid
    └── recordings/<recording_id>/
        ├── manifest.json
        ├── events.jsonl
        ├── steps.json
        ├── draft.skill.md / final.skill.md
        ├── screenshots/  snapshots/  replay-reports/
        └── replay-reports/replay_<时间>.json, failure_<时间>_<step_id>/
/tmp/runtime-octop-browser-<uid>/       # Linux XDG_RUNTIME_DIR 注入路径
/tmp/octop-browser-profiles-<uid>/      # 原目录不可写时的临时迁移根
```

`state_dir()`（`src/octop_browser/settings.py:78-92`）与 `RecordReplaySettings.base_dir`（`src/octop_browser/record/settings.py:24-29`）在 `~/.octop-browser` 不存在但 `~/.harness-browser` 存在时复用旧目录；`socket_path`/`pid_path`（`src/octop_browser/record/daemon.py:132-137`）依托 `RecordReplaySettings.base_dir`。目录权限：状态根与录制目录 `0o700`、`events.jsonl` `0o600`（`src/octop_browser/record/store.py:20-26`、`:51-61`）。

## 3. 进程、子进程与外部网络边界

| 边界类型 | 方向与协议 | 调用模块 | 安全与超时约束 |
|---|---|---|---|
| 入向 stdio | MCP 客户端 ↔ `app.run`（`src/octop_browser/mcp_server.py:527-530`） | `stdio_server()` | 无网络监听 |
| 入向 SSE HTTP | `MCP_PORT` 下 `GET /sse`、`POST /messages/` | `src/octop_browser/mcp_server.py:491-525` | `MCP_HOST` 默认 `0.0.0.0`，无鉴权，勿暴露公网 |
| 本地子进程 Chrome | `Popen([chrome, *flags, "about:blank"])` | `src/octop_browser/cdp/launcher.py:543`、`:578` | `start_new_session=True`（macOS headed 例外）；`env=chrome_env`、`shell` 参数缺省 |
| CDP WebSocket | 本机/远程 `ws://<cdp_host>:<port>/devtools/page/...` | `src/octop_browser/cdp/client.py:67-70` | `max_size` 默认 32 MiB |
| CDP HTTP 探测 | `http://<cdp_host>:<port>/json/version`、`/json`、`/json/new` | `src/octop_browser/cdp/launcher.py:369`、`:677`、`:695` | `aiohttp` 超时 1/2/5 秒 |
| Unix socket | `<base_dir>/daemon.sock` 单行 JSON | `src/octop_browser/record/daemon.py:114`、`:149` | 本机进程，超时 5s |
| 出向 HTTPS 探针 | CDN 1 KiB Range GET | `src/octop_browser/playwright_download.py:83-105` | `urlopen(timeout=4.0)` |
| 安装子进程 | pip / playwright install / 包管理器 / `pkill` | `src/octop_browser/install.py:159`、`:339`、`src/octop_browser/cdp/launch_prep.py:195` | `shell=False`、`sudo -n --` 非交互、`pkill timeout=5` |

`_build_flags`（`src/octop_browser/cdp/launcher.py:190-232`）固定注入 `--remote-debugging-port`、`--user-data-dir` 与 16 个禁用类标志，条件追加 `--remote-debugging-address`、`--headless=new`、`--no-sandbox`、`--disable-gpu`、`--disable-dev-shm-usage`；`prepare_chrome_launch`（`src/octop_browser/cdp/launch_prep.py:207-228`）保证 XDG 目录、profile 可写、清理锁文件后才 Popen。

## 4. 共变耦合与修改清单

- 修改 `state_dir()` 或目录权限要同步本页目录树、[`../contracts/configuration.md`](../contracts/configuration.md) 与 `tests/unit/test_profile.py`、`tests/unit/test_launch_prep.py`。
- 修改构建产物范围要核对 `pyproject.toml:52-53`（wheel 包含 `record/injected/recorder.js` 是否被打包）与 [`../operations/pitfalls-and-adr.md`](pitfalls-and-adr.md) 的记录注入路径。
- 发布流程变更需同步 `.github/workflows/release.yml`、`.github/workflows/auto-tag-on-release.yml` 与 [`boundary.md`](boundary.md) 的外部服务声明。
