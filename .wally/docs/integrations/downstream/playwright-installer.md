---
kind: downstream-contract
scope: playwright-installer-and-cdn
status: draft
origin: generated
source_paths: [src/octop_browser/install.py, src/octop_browser/playwright_download.py, src/octop_browser/cdp/launcher.py]
symbols: [ensure_chromium, install_chromium_stream, verify_chromium, _playwright_install_cmd, _pip_install_candidates, probe_source, env_for_candidate, _find_playwright_chromium]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Playwright 安装器与 CDN 竞速

Playwright 只在 `install-browser` 期间作为**一次性下载器/依赖安装器**被子进程调用，运行期不驱动浏览器：`src/octop_browser/install.py:35-40` 明确其非运行依赖。出向边界由 subprocess argv、注入的环境字典、CDN 探针与 `InstallEvent` 字典组成。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 业务封装文件 | `src/octop_browser/install.py`（管线）+ `src/octop_browser/playwright_download.py`（源选择） | `src/octop_browser/install.py:1` |
| 主下载命令 | `[sys.executable, "-m", "playwright", "install", "chromium"]` | `src/octop_browser/install.py:178-179` |
| 依赖命令 | `[sys.executable, "-m", "playwright", "install-deps", "chromium"]` | `src/octop_browser/install.py:182-183` |
| CDN 候选 | custom(`PLAYWRIGHT_DOWNLOAD_HOST`) → `https://cdn.npmmirror.com/binaries/playwright` → `https://cdn.playwright.dev` | `src/octop_browser/playwright_download.py:16-17`、`:46-80` |
| 探针协议 | GET 1 KiB `Range: bytes=0-1023`，`urlopen(timeout=4.0)`，按 TTFB 升序 | `src/octop_browser/playwright_download.py:83-105`、`:20` |
| 成功判定 | `ensure_chromium` 以 `verify_chromium()` 的 `--version` 子进程返回码 0 为准 | `src/octop_browser/install.py:230-255`、`:363-369` |
| 二进制定位 | `_find_playwright_chromium()` 扫描 `chromium-<rev>/` 并按修订号降序 | `src/octop_browser/cdp/launcher.py:84-123` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用点 | 所属流程 | 调用点锚点 |
|---|---|---|---|
| `ensure_chromium` | CLI `main` 的 `install-browser` 分支 | [`../../business/chromium-install-flow.md`](../../business/chromium-install-flow.md) | `src/octop_browser/cli.py:637-643` |
| `install_chromium_stream` | MCP `_handle_install_browser` | [`../../business/chromium-install-flow.md`](../../business/chromium-install-flow.md) | `src/octop_browser/mcp_server.py:372-388` |
| `chromium_executable` | `__init__` 公共导出 + CLI 幂等快路径 | [`../../contracts/api/python-api.md`](../../contracts/api/python-api.md) | `src/octop_browser/install.py:94-100` |
| `_find_playwright_chromium` | `find_chrome()` 的最后兜底 | [`chromium-cdp.md`](chromium-cdp.md) | `src/octop_browser/cdp/launcher.py:187` |

## 3. 逐方法出向字典与返回解包契约

### 3.1 `_pip_install_candidates` / `_playwright_install_cmd` 的 argv 字典

| 出向命令 | 精确 argv | 条件 | 组装行号 |
|---|---|---|---|
| uv 优先 bootstrap | `["uv","pip","install","playwright","--python",sys.executable]` | `shutil.which("uv")` 命中 | `src/octop_browser/install.py:131-136` |
| pip 兜底 | `[sys.executable,"-m","pip","install","playwright"]` | 始终追加；启用 `OCTOP_MULTI_PIP_BOOTSTRAP` 时才尝试 | `src/octop_browser/install.py:137`、`:145-149` |
| 下载 | `[sys.executable,"-m","playwright","install","chromium"]` | 管线第 3 步 | `src/octop_browser/install.py:179` |
| 系统依赖 | `[sys.executable,"-m","playwright","install-deps","chromium"]` | Linux 且 apt 路径 | `src/octop_browser/install.py:183` |
| 校验 | `[exe, "--version"]`，`timeout=10` | 最终门禁 | `src/octop_browser/install.py:241-246` |

### 3.2 `env_for_candidate` 注入的环境字典键

```json
{"PLAYWRIGHT_DOWNLOAD_HOST": "https://cdn.npmmirror.com/binaries/playwright", "NO_COLOR": "1", "FORCE_COLOR": "0", "NODE_DISABLE_COLORS": "1"}
```

| 环境键 | 类型 | 必填条件 | 固定值 / 来源 | 组装行号 |
|---|---|---|---|---|
| `PLAYWRIGHT_DOWNLOAD_HOST` | `str` | `cand.host` 非空才设置；official 候选则 `pop` | 自定义主机或 npmmirror | `src/octop_browser/playwright_download.py:165-172` |
| `NO_COLOR` | `str` | 始终 | `1` | `src/octop_browser/playwright_download.py:159` |
| `FORCE_COLOR` | `str` | 始终 | `0` | `src/octop_browser/playwright_download.py:160` |
| `NODE_DISABLE_COLORS` | `str` | 始终 | `1` | `src/octop_browser/playwright_download.py:161` |

`plain_cli_env`（`src/octop_browser/playwright_download.py:151-162`）以 `os.environ.copy()` 为基底，其余环境键全部透传；`_OFFICIAL_HOST_ALIASES`（`:21-27`）命中的自定义主机不产生 custom 候选。

### 3.3 `InstallEvent` 响应字典（`src/octop_browser/install.py:81-92`）

| 事件键 | 类型 | 必填条件 | 产出位置 | 消费方解包规则 |
|---|---|---|---|---|
| `log` | `str` | 每条子进程 stdout 行 | `src/octop_browser/install.py:411-412` | `_handle_install_browser` 累加 `log_lines`（`src/octop_browser/mcp_server.py:378-379`） |
| `done` | `bool` | 每步终止 | `src/octop_browser/install.py:415` | MCP 仅在 `event.get("done")` 时读 `success` / `error`（`src/octop_browser/mcp_server.py:380-384`） |
| `success` | `bool` | `done` 事件 | `src/octop_browser/install.py:415`、`:617` | 决定 `summary = "OK"` 或 `"FAILED"` |
| `error` | `str` | 异常或失败 | `src/octop_browser/install.py:394`、`:619` | 拼进 `FAILED: ...` |

### 3.4 返回值与错误翻译

| 下游条件 | 拦截位置 | 本仓结果 |
|---|---|---|
| `--version` 返回码 127 或 stderr 含 `shared libraries` | `src/octop_browser/install.py:256-267` | `verify_chromium` 返回携带 `.so` 行与 `manual_hint()` 的诊断文本 |
| 下载候选全部失败 | `src/octop_browser/install.py:357-358`、`:600-602` | `ensure_chromium` 返回 False；流模式 `done/success=False,error="Chromium download failed"` |
| `OCTOP_SKIP_PLAYWRIGHT_PIP` 置位且包缺失 | `src/octop_browser/install.py:316-325`、`:538-545` | 明确提示手工 `pip install playwright`，不继续下载 |
| 探针 `HTTPError` 且 code < 500 | `src/octop_browser/playwright_download.py:97-104` | 视为可响应，计入 TTFB 排名 |
| 系统依赖全部失败 | `src/octop_browser/install.py:472-478` | 输出 `manual_hint()` 但仍进入校验步骤 |

## 4. 共变耦合与修改清单（Co-Change Playbook）

- 更换 CDN 或探针超时：同步 `src/octop_browser/playwright_download.py:16-20`、`build_download_candidates`、本页 3.2 字典表与 `tests/unit/test_playwright_download.py`。
- 新增安装步骤：同步 `ensure_chromium`（`src/octop_browser/install.py:280`）与 `install_chromium_stream`（`:486`）两条管线，避免 CLI 与 MCP 行为分叉；回归 `tests/unit/test_install.py`。
- 特殊协议陷阱：Playwright 二进制目录布局在 `src/octop_browser/cdp/launcher.py:51-81` 按平台分别探测 `chrome-linux64`/`chrome-win64`/`chrome-mac-arm64` 与旧版目录，新增平台必须同时改 `_playwright_exe_candidates` 与 `_find_playwright_chromium` 的根目录列表。
