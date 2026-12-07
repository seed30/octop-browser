---
kind: downstream-contract
scope: linux-package-managers
status: draft
origin: generated
source_paths: [src/octop_browser/linux_deps.py, src/octop_browser/cdp/launch_prep.py, src/octop_browser/install.py]
symbols: [build_install_steps, _native_batch_step, _font_steps, with_privileges, manual_hint, pkill_chrome_profile, _run_install_deps]
upstream: [integrations/index.md, architecture/data-and-adapter.md]
downstream: []
---

# 下游出向接口契约：Linux 包管理器与进程管理命令

Linux 主机包管理器（`apt-get`/`dnf`/`yum`/`zypper`/`pacman`/`apk`）与 `pkill` 是本仓唯一的宿主系统命令下游；`src/octop_browser/linux_deps.py:220` 的 `build_install_steps` 生成 `InstallStep` 命令列表，`src/octop_browser/install.py:186` 与 `:423` 分别以同步/流式两种方式执行。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 业务封装 | `src/octop_browser/linux_deps.py` | `src/octop_browser/linux_deps.py:1` |
| 传输底座 | `subprocess.run(cmd, capture_output=..., text=True, check=False, env=step.env)` | `src/octop_browser/install.py:208-214` |
| 流式底座 | `asyncio.create_subprocess_exec(*cmd, stdout=PIPE, stderr=STDOUT, env=plain_cli_env(env))` | `src/octop_browser/install.py:385-390` |
| 提权规则 | 非 root 且 `sudo` 存在时前缀 `sudo -n --`，绝不交互等待密码 | `src/octop_browser/linux_deps.py:190-206` |
| 成功判定 | `result.returncode == 0`；库步骤首个成功即 `libs_ok=True`，字体步骤 `optional=True` | `src/octop_browser/install.py:217-221`、`:462-466` |
| 非 Linux 降级 | 立即返回 True / 立即 `done/success=True`，不执行命令 | `src/octop_browser/install.py:198-199`、`:435-437` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用点 | 所属流程 | 调用点锚点 |
|---|---|---|---|
| `build_install_steps` | `ensure_chromium` → `_run_install_deps` | [`../../business/chromium-install-flow.md`](../../business/chromium-install-flow.md) | `src/octop_browser/install.py:202` |
| `build_install_steps` | `install_chromium_stream` → `_stream_install_deps` | [`../../business/chromium-install-flow.md`](../../business/chromium-install-flow.md) | `src/octop_browser/install.py:439` |
| `manual_hint` | `verify_chromium` 缺库诊断、安装失败提示 | [`../../contracts/error-codes.md`](../../contracts/error-codes.md) | `src/octop_browser/install.py:266` |
| `pkill_chrome_profile` | `prepare_chrome_launch`、`terminate_browser` 兜底 | [`../../architecture/data-and-adapter.md`](../../architecture/data-and-adapter.md) | `src/octop_browser/cdp/launch_prep.py:220` |

## 3. 逐方法出向命令字典与返回解包契约

### 3.1 `InstallStep` 出向结构（`src/octop_browser/linux_deps.py:172-179`）

```json
{"label": "apt-get", "cmd": ["sudo", "-n", "--", "env", "DEBIAN_FRONTEND=noninteractive", "apt-get", "install", "-y", "libnss3"], "env": null, "optional": false}
```

| 结构键 | 类型 | 必填 | 默认值 | 值来源 | 组装行号 |
|---|---|---|---|---|---|
| `label` | `str` | 是 | — | 管理器名 / `manager cjk-fonts` / `playwright install-deps` | `src/octop_browser/linux_deps.py:258`、`:280`、`:241` |
| `cmd` | `list[str]` | 是 | — | `_INSTALL_PREFIX[manager]` + `_PACKAGES[manager]` 或单个字体包，再经 `with_privileges` | `src/octop_browser/linux_deps.py:251-260` |
| `env` | `dict`/null | 否 | `None` | 预留位，本仓未填充（apt 的 `DEBIAN_FRONTEND` 通过 `env` 命令前缀传入） | `src/octop_browser/linux_deps.py:178` |
| `optional` | `bool` | 否 | `False` | 字体步骤固定 True | `src/octop_browser/linux_deps.py:282` |

### 3.2 管理器 → argv 前缀与包名字典

| 管理器 | `_INSTALL_PREFIX` 精确前缀 | 共享库包数 | CJK 字体包 | 定义行号 |
|---|---|---|---|---|
| `apt-get` | `apt-get install -y`（前置 `env DEBIAN_FRONTEND=noninteractive`） | 16 | `fonts-noto-cjk` | `src/octop_browser/linux_deps.py:29-46`、`:144`、`:161` |
| `dnf` | `dnf install -y` | 16 | `google-noto-sans-cjk-ttc-fonts` 等 3 个 | `src/octop_browser/linux_deps.py:47-64`、`:145-149`、`:164` |
| `yum` | `yum install -y` | 16 | 同 dnf 3 个 | `src/octop_browser/linux_deps.py:65-82`、`:150-154`、`:165` |
| `zypper` | `zypper --non-interactive install -y` | 16 | `noto-sans-cjk-fonts` | `src/octop_browser/linux_deps.py:83-100`、`:155`、`:166` |
| `pacman` | `pacman -S --noconfirm --needed` | 16 | `noto-fonts-cjk` | `src/octop_browser/linux_deps.py:101-118`、`:156`、`:167` |
| `apk` | `apk add --no-cache` | 16 | `font-noto-cjk` | `src/octop_browser/linux_deps.py:119-136`、`:157`、`:168` |

`_PACKAGES` 键按 `libnss3`/`nss`、`libnspr4`/`nspr`、`atk`/`libatk1.0-0`、cups、drm、gbm、X11 系列、pango、alsa 组成；`_native_batch_step`（`src/octop_browser/linux_deps.py:251-260`）一次性拼接全部包名，`_font_steps`（`:263-285`）则每个字体包独立一步。

### 3.3 `pkill_chrome_profile` 的出向命令字典

| 出向项 | 精确值 | 源码锚点 |
|---|---|---|
| argv | `["pkill","-9","-f",f"user-data-dir={profile_dir}"]` | `src/octop_browser/cdp/launch_prep.py:193-201` |
| 约束 | `check=False, capture_output=True, timeout=5, shell=False`，非 posix 直接返回 False | `src/octop_browser/cdp/launch_prep.py:191-202` |
| 返回解包 | `result.returncode == 0`；异常一律返回 False | `src/octop_browser/cdp/launch_prep.py:202-204` |

### 3.4 执行结果与错误翻译

| 下游条件 | 拦截位置 | 本仓结果 |
|---|---|---|
| 无包管理器 | `src/octop_browser/install.py:440-443` | 流模式输出 `No package manager detected.` + `manual_hint()`，仍继续校验 |
| 必需库步骤全失败 | `src/octop_browser/install.py:472-478` | 输出 `System deps installation failed.` + 手工提示，`done/success=False` 但不阻断下载后校验 |
| `FileNotFoundError` | `src/octop_browser/install.py:215-216`、`:391-395` | 同步跳过该步；流模式产出 `done/success=False,error` |
| 字体步骤失败 | `src/octop_browser/install.py:205-206` 跳过逻辑 | `fonts_ok` 保持 False，不翻转整体结果 |
| 子进程断开 | `src/octop_browser/install.py:401-407` | `proc.kill()` 并结束日志流 |

## 4. 共变耦合与修改清单（Co-Change Playbook）

- 新增包管理器：同步 `_MANAGERS`、`_PACKAGES`、`_FONT_PACKAGES`、`_INSTALL_PREFIX`（`src/octop_browser/linux_deps.py:25-169`）、本页 3.2 表与 `tests/unit/test_linux_deps.py`。
- 修改 `pkill` 匹配串必须同时核对 `src/octop_browser/cdp/launcher.py:490-493` 的 `terminate_browser` 兜底，否则杀进程与清锁会失配。
- 特殊协议陷阱：dnf 的 `--skip-unavailable` 被刻意不用（`src/octop_browser/linux_deps.py:267-271`），因为旧 dnf 会整批拒绝；字体必须逐个包独立成步。
