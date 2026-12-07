---
kind: component
scope: storage-profile-install-adapter
status: draft
origin: generated
source_paths: [src/octop_browser/profile.py, src/octop_browser/record/store.py, src/octop_browser/cdp/launch_prep.py, src/octop_browser/linux_deps.py, src/octop_browser/playwright_download.py]
symbols: [ProfileManager, Profile, RecordingStore, prepare_chrome_launch, recover_profile, build_install_steps, race_download_sources, env_for_candidate]
upstream: [architecture/core-engine.md, architecture/record-engine.md]
downstream: [integrations/downstream/chromium-cdp.md, integrations/downstream/system-package-managers.md]
---

# 本地持久化、Profile 与平台适配底座

本页覆盖**本地磁盘状态与传输/平台适配底座**：`src/octop_browser/profile.py:95` 的 `ProfileManager`、`src/octop_browser/record/store.py:14` 的 `RecordingStore`，以及 Chrome 启动前的自检与安装适配层。各外部下游系统的业务字典封装另见 [`../integrations/index.md`](../integrations/index.md)。

## 1. 本地持久化契约

| 磁盘文件 / 目录 | 键与格式 | 权威读写函数 | 并发与权限约束 |
|---|---|---|---|
| `.octop-browser-profiles.json` | `dict[profile_name, cdp_port]` | `_load_ports` / `_save_ports`（`src/octop_browser/profile.py:123-149`） | 全量覆盖写 `json.dumps(ports, sort_keys=True)`；端口分配从 `cdp_port_start` 自增避让（`:151-163`） |
| `.octop-browser-target.json` | `{"target_id": str}` | `load_target` / `save_target` / `clear_target`（`src/octop_browser/profile.py:49-92`） | 读写异常仅 `logger.debug` 后降级；兼容旧名 `.harness-browser-target.json` |
| `recordings/<id>/manifest.json` | `RecordingManifest` 别名序列化 | `write_manifest`（`src/octop_browser/record/store.py:64-76`） | 先写 `.json.tmp` 再 `tmp.replace(path)` 原子替换 |
| `recordings/<id>/events.jsonl` | 每行一个 JSON 事件 | `append_event`（`:82-86`） | 追加 + `flush()`，创建时 `chmod(0o600)`（`:59`） |
| `recordings/<id>/steps.json` / `draft.skill.md` | `StepsDocument` / Markdown | `write_steps` / `write_skill`（`:99-119`） | 目录 `0o700`（`:20-26`） |

`state_dir()`（`src/octop_browser/settings.py:78-92`）优先 `~/.octop-browser`，若不存在但存在旧目录 `~/.harness-browser` 则复用，避免登录态与录制产物孤儿化。`RecordingStore.create`（`src/octop_browser/record/store.py:45-62`）以 `exist_ok=False` 建录制目录与 `screenshots`、`snapshots`、`replay-reports` 三个子目录；`recording_summary`（`:135-162`）聚合 17 个状态键含 `latestReplayReport`（取 `replay_*.json` 排序末项）。

## 2. Chrome 启动前自检与自愈

```text
prepare_chrome_launch (src/octop_browser/cdp/launch_prep.py:207)
  ├─ [1] os.environ.copy() -> ensure_xdg_runtime_dir(env) (:63) Linux 下写 /tmp/runtime-octop-browser-<uid>
  ├─ [2] ensure_profile_writable (:144) _probe_writable 失败或 /root 下则迁 /tmp/octop-browser-profiles-<uid>
  ├─ [3] env["BROWSER_USE_PROFILES_DIR"] = data_dir.parent (:216)，不改全局 settings
  ├─ [4] pkill_chrome_profile (:189) -> pkill -9 -f "user-data-dir=<dir>" timeout=5, shell=False
  └─ [5] clear_profile_locks (:82) 删 SingletonLock/SingletonCookie/SingletonSocket
```

`recover_profile`（`src/octop_browser/cdp/launch_prep.py:231-251`）是 Chrome 退出码 21 / `ProcessSingleton` 失败后的最后手段：把 data_dir 重命名为 `<name>.stale-<时间戳>`，随后仍强制调用 `ensure_profile_writable`。`_LOCK_NAMES`（`:31`）与 `_temp_scope_token`（`:38-53`）保证跨进程稳定的每用户临时目录后缀。

## 3. 安装适配底座与下游源选择

| 底座符号 | 契约 | 源码锚点 |
|---|---|---|
| `detect_package_manager` | 按 `apt-get, dnf, yum, zypper, pacman, apk` 顺序首个命中 | `src/octop_browser/linux_deps.py:25`、`:182-187` |
| `build_install_steps` | apt 先 Playwright 再原生批装；其余管理器跳过 Playwright；font 步骤 `optional=True` | `src/octop_browser/linux_deps.py:220-248` |
| `with_privileges` | 非 root 时前缀 `sudo -n --`，禁止交互提示 | `src/octop_browser/linux_deps.py:190-206` |
| `build_download_candidates` | custom(`PLAYWRIGHT_DOWNLOAD_HOST`) → npmmirror → official | `src/octop_browser/playwright_download.py:46-80` |
| `race_download_sources` | `ThreadPoolExecutor(max_workers=min(n,3))`，按 TTFB 升序；全失败返回原顺序 | `src/octop_browser/playwright_download.py:108-148` |
| `env_for_candidate` | 设置/移除 `PLAYWRIGHT_DOWNLOAD_HOST` 并注入 `NO_COLOR=1`、`FORCE_COLOR=0`、`NODE_DISABLE_COLORS=1` | `src/octop_browser/playwright_download.py:151-172` |

`_PACKAGES` / `_FONT_PACKAGES`（`src/octop_browser/linux_deps.py:28-158`）是六种包管理器的共享库与 CJK 字体清单；`_font_steps`（`:263-285`）逐个包独立成步且全部 optional，单个字体名缺失不会回滚共享库安装。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增持久化状态文件：核对 `src/octop_browser/record/store.py:45-62` 的目录创建清单与 `recording_summary` 展示键，并同步 [`../business/domain-models/recording-artifacts.md`](../business/domain-models/recording-artifacts.md)。
- 修改端口/目录规则：`src/octop_browser/profile.py:151`、[`../contracts/configuration.md`](../contracts/configuration.md) 与 `tests/unit/test_profile.py`、`tests/unit/test_launch_prep.py` 必须一起改。
- 增加包管理器或下载源：更新 [`../integrations/downstream/system-package-managers.md`](../integrations/downstream/system-package-managers.md) 与 [`../integrations/downstream/playwright-installer.md`](../integrations/downstream/playwright-installer.md)，并跑 `tests/unit/test_linux_deps.py`、`tests/unit/test_playwright_download.py`。
