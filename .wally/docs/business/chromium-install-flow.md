---
kind: workflow
scope: WF-05
status: draft
origin: generated
source_paths: [src/octop_browser/install.py, src/octop_browser/playwright_download.py, src/octop_browser/linux_deps.py, src/octop_browser/cdp/launch_prep.py]
symbols: [ensure_chromium, install_chromium_stream, verify_chromium, race_download_sources, build_install_steps, prepare_chrome_launch, recover_profile]
upstream: [business/index.md, contracts/configuration.md]
downstream: [integrations/downstream/playwright-installer.md, operations/pitfalls-and-adr.md]
---

# `WF-05` · Chromium 安装、系统依赖自愈与启动前预检

`install-browser` / `install_browser` 触发安装管线；每次 `BrowserSession.create` 还会执行启动前自愈链。前者是可选一次性流程，后者是每次启动必经路径，二者共用 `find_chrome` 的二进制定位结果。

## 1. 符号级端到端执行调用树

```text
Trigger: main("install-browser") -> src/octop_browser/cli.py:637
  ├─ [fast path] chromium_executable() 命中且 verify_chromium 通过 -> 打印路径 return 0
  ├─ [Step 1: bootstrap] src/octop_browser/install.py:316 _playwright_available 为假
  │    └─ _skip_pip_bootstrap() -> OCTOP_SKIP_PLAYWRIGHT_PIP 置位则直接失败提示
  │    └─ _run_pip_install -> uv pip install playwright --python sys.executable (:135)
  ├─ [Step 2: 竞速] :332 race_download_sources(build_download_candidates())
  │    └─ probe_source GET Range: bytes=0-1023, timeout=4.0 (:83)
  ├─ [Step 3: 下载] :339 _playwright_install_cmd 按候选顺序尝试 env_for_candidate(cand)
  ├─ [Step 4: 系统依赖] :361 _run_install_deps -> build_install_steps (:202)
  └─ [Step 5: 校验] :364 verify_chromium -> [exe,"--version"] timeout=10
运行期预检: launch_or_attach -> prepare_chrome_launch (src/octop_browser/cdp/launch_prep.py:207)
  ├─ ensure_xdg_runtime_dir(env) / ensure_profile_writable / 注入 BROWSER_USE_PROFILES_DIR
  ├─ pkill_chrome_profile + clear_profile_locks
  └─ [returncode=21 / ProcessSingleton] recover_profile 后重启一次 (cdp/launcher.py:583-613)
```

## 2. 分阶段业务规则与分支判定表

| 阶段 | 负责函数 | 精确条件 / 阈值 | 命中分支行为 | 副作用 |
|---|---|---|---|---|
| 幂等快路径 | `src/octop_browser/install.py:294-313` | 二进制存在且 `--version` 通过 | 打印路径返回 True，不重新下载 | 无 |
| 二进制损坏 | `src/octop_browser/install.py:301-313` | 存在但 `verify_chromium` 失败 | 同步管线先试 `_run_install_deps` 再复验；流模式在 Linux 下试依赖后可能重新下载 | 可能安装系统库 |
| pip 跳过 | `src/octop_browser/install.py:123-125` | `OCTOP_SKIP_PLAYWRIGHT_PIP` 或旧名 `HARNESS_SKIP_PLAYWRIGHT_PIP` 为真值 `1/true/yes/on` | 提示手工安装并终止 | 无 |
| 多 pip 候选 | `src/octop_browser/install.py:145-149` | `OCTOP_MULTI_PIP_BOOTSTRAP` 置位 | 允许继续尝试 `[sys.executable,-m,pip,install,playwright]` | 可能两个安装命令 |
| 竞速降级 | `src/octop_browser/playwright_download.py:138-140` | 所有探针异常 | 返回原候选顺序 custom→npmmirror→official | 仍尝试下载 |
| 缺库诊断 | `src/octop_browser/install.py:256-267` | `--version` 返回 127 或 stderr 含 `shared libraries` | 提取首个含 `.so` 的行并附 `manual_hint()` | 失败文本精确化 |
| 启动自愈 | `src/octop_browser/cdp/launch_prep.py:160-162` | Linux 且 data_dir 在 `/root` 下，或 `_probe_writable` 失败 | 迁到 `/tmp/octop-browser-profiles-<uid>`，旧目录重命名 `.stale-<时间戳>` | 不改全局 `settings.profiles_dir` |
| 远程主机 | `src/octop_browser/cdp/launcher.py:517-523` | `cdp_host` 非本地 | 拒绝启动并提示手工启动或设置 `BROWSER_USE_CDP_WS_URL` | 不 Popen |

`_should_disable_sandbox`（`src/octop_browser/cdp/launcher.py:283-309`）在 `BROWSER_USE_NO_SANDBOX` 未设置时按 Linux + root + `_user_namespaces_available()` 探测决定 `--no-sandbox`；`_should_disable_gpu`（`:252-266`）默认 headless 时开启 `BROWSER_USE_DISABLE_GPU`，`_should_disable_dev_shm`（`:269-280`）默认 Linux 开启。

## 3. 产物与状态约束

安装产物落在 Playwright 缓存根目录（`PLAYWRIGHT_BROWSERS_PATH` 或平台默认 `~/.cache/ms-playwright` 等），目录名形如 `chromium-<rev>`；`_parse_pw_revision`（`src/octop_browser/cdp/launcher.py:126-132`）把修订号解析为 int 并按降序选最新，解析失败为 -1。`_find_playwright_chromium`（`:84-123`）与 `find_chrome`（`:150-187`）共用该布局，构成安装 → 启动的闭环；平台相关候选目录在 `_playwright_exe_candidates`（`:51-81`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 检测条件 | 保护 / 回滚动作 |
|---|---|---|
| 下载源失败 | `src/octop_browser/install.py:349-358` | 记录 warning 后尝试下一候选；全部失败返回 False |
| 系统依赖无权 | `src/octop_browser/linux_deps.py:190-206` | `sudo -n --` 非交互，失败不影响后续 `--version` 校验 |
| 字体包缺失 | `src/octop_browser/linux_deps.py:263-285` | 每字体独立 optional 步骤，不回滚共享库结果 |
| Chrome 退出码 21 | `src/octop_browser/cdp/launcher.py:583-600` | `recover_profile` 迁目录 + 重新 `prepare_chrome_launch` + 重建 argv 后重启一次 |
| Chrome 启动即退出 | `src/octop_browser/cdp/launcher.py:374-380` | 立刻抛 `RuntimeError` 且附 stderr 尾部，不等满 20 次轮询 |
| MCP 客户端断开 | `src/octop_browser/install.py:401-407` | `proc.kill()` 并结束事件流 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 安装管线两条入口必须同步：`ensure_chromium`（`src/octop_browser/install.py:280`）与 `install_chromium_stream`（`:486`）。
2. 下载源与环境变量：[`../integrations/downstream/playwright-installer.md`](../integrations/downstream/playwright-installer.md)、[`../contracts/configuration.md`](../contracts/configuration.md)。
3. 启动标志与预检：[`../architecture/core-engine.md`](../architecture/core-engine.md)、[`../integrations/downstream/system-package-managers.md`](../integrations/downstream/system-package-managers.md)。
4. 必跑回归：`uv run pytest tests/unit/test_install.py tests/unit/test_launch_prep.py tests/unit/test_launcher.py -q`。
