---
kind: workflow
scope: WF-03
status: draft
origin: generated
source_paths: [src/octop_browser/record/semantic.py, src/octop_browser/record/skill_generator.py, src/octop_browser/record/url_filter.py, src/octop_browser/record/store.py]
symbols: [SemanticProcessor.process, _filter_events, _build_steps, _infer_variables, _attach_navigation_expectations, _verification, SkillGenerator.generate]
upstream: [business/record-capture-flow.md, architecture/record-engine.md]
downstream: [business/replay-flow.md, business/domain-models/recording-artifacts.md]
---

# `WF-03` · 事件流语义化、变量推断与技能生成

`RecordSession.stop(generate_steps=True)`、`record generate-steps` 或 `record generate-skill` 触发；纯 CPU 确定性转换，把 `events.jsonl` 压成 `steps.json` 并产出 `draft.skill.md`，不访问浏览器。

## 1. 符号级端到端执行调用树

```text
Trigger: RecordSession.stop (src/octop_browser/record/recorder.py:101)
  └─ [read] store.read_events -> SemanticProcessor(recording_id, events).process()
       ├─ [Stage 1] src/octop_browser/record/semantic.py:336 按 seq 排序
       ├─ [Stage 2] :353 _filter_events 白名单（14 种 kind）
       ├─ [Stage 3] :372 _start_url 首个 recorder_installed(seq<=1) 的 page.url
       ├─ [Stage 4] :396 _build_steps 逐事件生成 SemanticStep
       ├─ [Stage 5] :614 _infer_variables 把值替换为 {{name}}
       ├─ [Stage 6] :626 _attach_navigation_expectations + :650 _coalesce_scrolls
       └─ [Stage 7] :665 _verification 取最后一个 urlContains
  ├─ store.write_steps (src/octop_browser/record/store.py:99)
  └─ SkillGenerator(steps, skill_name).generate() (src/octop_browser/record/skill_generator.py:32)
```

## 2. 分阶段业务规则与分支判定表

| 阶段 | 负责函数 | 精确条件 / 阈值 | 命中行为 | 副作用 |
|---|---|---|---|---|
| 白名单过滤 | `src/octop_browser/record/semantic.py:353-370` | `kind` 不在 14 种允许字面量 | 直接丢弃 | 无 |
| 起始 URL | `src/octop_browser/record/semantic.py:372-394` | `recorder_installed` 且 `seq > 1` 视为导航后的目标页，跳过 | 否则取 `page.url`，再退回任意事件 url/`urlAfter` | 决定首个 `open` 步骤 |
| 低信号点击 | `src/octop_browser/record/semantic.py:277-316` | 非交互角色/标签且文本 `>= 160`，或全为 `nth-of-type` 选择器 | 跳过该 click 及其后紧邻 scroll | 步骤数减少 |
| 空白页点击 | `src/octop_browser/record/semantic.py:263-274` | `page.url == "about:blank"` 且 target 为 body/html | 与后续 navigation 合并为 `navigate` 步骤 | `i += 2` 消费两事件 |
| 点击+输入合并 | `src/octop_browser/record/semantic.py:444-462` | 下一事件为 `input`/`change` 且 `_same_target` | 生成单个 `fill`/`select`/`set_checked` 步骤 | `i += 2` |
| 变量分类 | `src/octop_browser/record/semantic.py:122-170` | `{{...}}`→`secret`；`email` 或邮箱正则→`email`；`search`/`query`/`百度`/`搜` 或查询键集合→`query`；`date`→`date` | 值替换为 `{{name}}`，追加 `inputs` 项 | `steps.value` 改写 |
| 可回放 URL | `src/octop_browser/record/url_filter.py:44-53` | `about:blank`/`chrome://newtab*`/`chrome://`/`devtools://`/瞬时风控 URL | 不生成 `open`/`navigate`/`new_tab` | 跳过导航意图 |
| 导航期望 | `src/octop_browser/record/semantic.py:626-648` | `navigate` 紧随 click/press/submit | 合并 `urlAfter` 与 `_path_hint` 得到前一步 `expect.urlContains` | 删除该 navigate 步骤 |
| 验证条件 | `src/octop_browser/record/semantic.py:665-669` | 逆序找首个 `expect.urlContains` | 返回 `[{"type":"url_contains","value":...}]` | 写入 `verification` |

`_is_transient_auth_or_risk_url`（`src/octop_browser/record/url_filter.py:11-41`）只过滤 4 组明确模式：`passport.weibo.com` 的 `/visitor/`、weibo 的 `/newlogin` 带 `url=`/`tabtype=`/`openloginlayer=`、`wappass.baidu.com` 的 `/captcha/`、xiaohongshu 的 `/website-login/error`；显式登录流程刻意保留。

## 3. 产物字段与技能文档约束

`StepsDocument`（`src/octop_browser/record/models.py:80-88`）的别名键为 `schemaVersion`、`recordingId`、`startUrl`、`inputs`、`steps`、`verification`；`SemanticStep.id` 由 `_step_id`（`src/octop_browser/record/semantic.py:104-105`）统一格式化为 `step_001` 形式，且 `_attach_navigation_expectations`（`:646-647`）在合并后重新编号。`SkillGenerator.generate`（`src/octop_browser/record/skill_generator.py:46-99`）产出 frontmatter 三键 `name`、`description`、`allowed-tools: Bash`，正文固定 7 个二级标题；`_slug`（`:10-12`）把名称规范为小写连字符，缺省名回退 `recorded-browser-workflow`。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 检测条件 | 保护 / 回滚动作 |
|---|---|---|
| 重复填充同值 | `src/octop_browser/record/semantic.py:482-484` | `_same_fill_step` 命中即跳过，避免重复 fill 步骤 |
| 连续滚动 | `src/octop_browser/record/semantic.py:650-663` | 只保留最后一个 `scroll_to` |
| 导航重复 | `src/octop_browser/record/semantic.py:554-559` | 与上一 `open`/`navigate`/`new_tab` 同 URL 时跳过 |
| 无检测步骤 | `src/octop_browser/record/skill_generator.py:171-174` | 写入 `No steps were detected; inspect the recording before use.` |
| 无验证条件 | `src/octop_browser/record/skill_generator.py:176-178` | 明确提示与用户确认成功状态，不虚构断言 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 事件白名单与注入端：`src/octop_browser/record/semantic.py:354`、`src/octop_browser/record/injected/recorder.js` 的 `emit`。
2. 步骤字段：`StepsDocument`/`SemanticStep`（[`domain-models/recording-artifacts.md`](domain-models/recording-artifacts.md)）、`SkillGenerator._workflow_md` 的 11 个 `step.kind` 分支、[`replay-flow.md`](replay-flow.md) 的执行分支。
3. URL 过滤规则：同步 `src/octop_browser/record/url_filter.py:29-41` 与 `src/octop_browser/record/replay.py:210` 的回放跳过判定。
4. 必跑回归：`uv run pytest tests/unit/test_record_replay_semantic.py tests/unit/test_record_replay_store_skill.py -q`。
