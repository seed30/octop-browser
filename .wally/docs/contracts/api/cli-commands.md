---
kind: api-contract
scope: cli-commands
status: draft
origin: generated
source_paths: [src/octop_browser/cli.py, src/octop_browser/tool_interface.py]
symbols: [_build_parser, _add_common_args, _add_mode_args, _ACTION_ALIAS, _action_kwargs, _run_action, _run_record, _run_replay, main]
upstream: [contracts/api-reference.md, architecture/ui-and-cli.md]
downstream: [contracts/error-codes.md, integrations/topology-and-mapping.md]
---

# CLI 子命令入向契约（35 个命令全量字典）

`_build_parser()`（`src/octop_browser/cli.py:96-404`）注册 24 个顶层子命令，其中 `record` 有 10 个、`replay` 有 1 个二级子命令；所有动作命令共享 `--profile`、`--json` 与模式互斥组。

## 1. 顶层动作命令（22 个）

| 命令 | 位置参数 | 专属选项（`choices` / 默认值） | `browser_tool` 动作 | 构造锚点 |
|---|---|---|---|---|
| `install-browser` | 无 | `--quiet` | 不经 `browser_tool`，走 `ensure_chromium` | `src/octop_browser/cli.py:125-138` |
| `navigate` | `url` | 无 | `navigate` | `src/octop_browser/cli.py:141-144` |
| `open` | `urls`（nargs=`+`） | 无 | 改写为 `list_tabs` + `urls` | `src/octop_browser/cli.py:147-164` |
| `dom-tree` | 无 | `--level` choices `minimal/interactive/full/structured`，默认 `interactive` | `dom_tree` | `src/octop_browser/cli.py:167-185` |
| `screenshot` | 无 | `--full-page`、`--element-ref`、`--path` | `screenshot` | `src/octop_browser/cli.py:188-198` |
| `click` | 无 | 互斥必填 `--ref` / `--selector` / `--xy X Y`（2 个 int） | `click` | `src/octop_browser/cli.py:200-209` |
| `type` | `text` | 互斥 `--ref` / `--selector` | `type` | `src/octop_browser/cli.py:211-218` |
| `fill` | `text` | 互斥 `--ref` / `--selector` | `fill` | `src/octop_browser/cli.py:220-227` |
| `press` | `key` | 无 | `press` | `src/octop_browser/cli.py:229-233` |
| `wait` | 无 | `--url-contains`、`--text`、`--selector`、`--timeout-ms`（int，默认 10000） | `wait` | `src/octop_browser/cli.py:235-242` |
| `select` | `value` | 互斥必填 `--ref` / `--selector` | `select` | `src/octop_browser/cli.py:244-251` |
| `scroll` | 无 | `--direction` choices `up/down/left/right` 默认 `down`；`--amount` int 默认 300 | `scroll` | `src/octop_browser/cli.py:253-260` |
| `hover` | `ref` | 无 | `hover` | `src/octop_browser/cli.py:262-266` |
| `eval-js` | `expression` | 无 | `eval_js` | `src/octop_browser/cli.py:268-272` |
| `go-back` | 无 | 无 | `go_back` | `src/octop_browser/cli.py:275-282` |
| `go-forward` | 无 | 无 | `go_forward` | `src/octop_browser/cli.py:275-282` |
| `reload` | 无 | 无 | `reload` | `src/octop_browser/cli.py:275-282` |
| `new-tab` | 无 | `--url`（默认 None） | `new_tab` | `src/octop_browser/cli.py:285-288` |
| `switch-tab` | `tab_id` | 无 | `switch_tab` | `src/octop_browser/cli.py:290-293` |
| `close-tab` | 无 | `--tab-id`（默认 None） | `close_tab` | `src/octop_browser/cli.py:295-298` |
| `list-tabs` | 无 | 无 | `list_tabs` | `src/octop_browser/cli.py:300-302` |
| `close-session` | 无 | `--kill` | `close_session` | `src/octop_browser/cli.py:305-317` |

顶层另有 `record` 与 `replay` 两个分组命令，共 24 个顶层子命令。`--version` 是根 parser 的 `action="version"`，输出 `_package_version()`（`src/octop_browser/cli.py:47-52`、`:111-116`）。

## 2. `record` 二级子命令（10 个）

| 命令 | 参数 / 选项 | 请求或调用 | 构造锚点 |
|---|---|---|---|
| `record doctor` | `--profile`（默认 `default`）、`--json` | `RecordController().doctor(profile=...)` | `src/octop_browser/cli.py:323-325` |
| `record daemon-start` | `--json` | `ensure_daemon()` | `src/octop_browser/cli.py:327-330` |
| `record daemon-stop` | `--json` | `send_request({"command":"shutdown"})` | `src/octop_browser/cli.py:332-335` |
| `record status` | `--json` | `send_request({"command":"status"})` | `src/octop_browser/cli.py:337-338` |
| `record stop` | `--recording-id`、`--name`、`--no-generate-steps`、`--json` | `send_request({"command":"stop",...})` | `src/octop_browser/cli.py:340-344` |
| `record start` | `--profile`、`--name`、`--duration`(float 默认 0.0)、`--privacy` choices `none/mask-sensitive/mask-all`、`--json` | duration>0 走 `start_in_process`，否则 daemon `start` | `src/octop_browser/cli.py:346-366` |
| `record list` | `--json` | `RecordingStore().list_recordings()` | `src/octop_browser/cli.py:368-369` |
| `record show` | `recording_id`、`--json` | `RecordingStore().recording_summary(...)` | `src/octop_browser/cli.py:371-375` |
| `record generate-steps` | `recording_id`、`--json` | `controller.generate_steps(...)` | `src/octop_browser/cli.py:377-381` |
| `record generate-skill` | `recording_id`、`--name`、`--json` | `controller.generate_skill(...)` | `src/octop_browser/cli.py:383-388` |

## 3. `replay` 二级子命令（1 个）

| 命令 | 参数 / 选项 | 调用 | 构造锚点 |
|---|---|---|---|
| `replay run` | `recording_id`、`--profile`（默认 `default`）、`--input`（可重复，`key=value` 拆分为 dict）、`--json` | `ReplayRunner().run(recording_id, profile=..., inputs=...)` | `src/octop_browser/cli.py:391-402`、`:610-623` |

## 4. 公共选项与别名映射

| 公共项 | 精确规则 | 源码锚点 |
|---|---|---|
| `--profile` | 默认 `default`，所有动作命令共享 | `src/octop_browser/cli.py:57-61` |
| `--json` | `dest="as_json"`，`store_true`；动作命令输出全量 `ToolResult`，录制/回放命令决定缩进 | `src/octop_browser/cli.py:62-67`、`:606` |
| 模式互斥组 | `--headed` / `--headless` / `--auto`，`dest="mode"`，`action="store_const"` | `src/octop_browser/cli.py:70-93` |
| `_ACTION_ALIAS` | 9 项：`dom-tree→dom_tree`、`eval-js→eval_js`、`go-back→go_back`、`go-forward→go_forward`、`new-tab→new_tab`、`switch-tab→switch_tab`、`close-tab→close_tab`、`list-tabs→list_tabs`、`close-session→close_session` | `src/octop_browser/cli.py:413-423` |

## 5. 动作白名单与输出错误约定

`_action_kwargs` 生成的 kwargs 最终交给 `src/octop_browser/tool_interface.py:91` 的 `browser_tool`，其动作名必须落在 `_KNOWN_ACTIONS`（`src/octop_browser/tool_interface.py:20-43`）；`_ACTION_ALIAS` 的转换结果即该白名单中的下划线名。


- `_run_action` 把 `--profile`、`mode` 与 `_action_kwargs(args)` 传入 `browser_tool`（`src/octop_browser/cli.py:514-525`）；`_format_result` 决定文本/JSON（`:502-511`）；`result.success` 决定 stdout/stderr 与退出码（`:531-534`）。
- `_run_record` 以 `data.get("ok", True)`、`_run_replay` 以 `data.get("status") == "passed"` 决定退出码（`:607`、`:623`）；异常统一转为 `{"ok": False, "error": str(exc)}` 或 `{"status":"failed","error":...}`（`:604-605`、`:620-621`）。
- 完整错误字面量见 [`../error-codes.md`](../error-codes.md)，参数到 CDP 字典的映射见 [`../../integrations/topology-and-mapping.md`](../../integrations/topology-and-mapping.md)。
