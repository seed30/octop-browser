<!-- wally-init:entry:start -->
## 先判断是否属于开发任务

- **必须走 SOP**：实现功能、修复缺陷、重构、性能优化，以及改变程序行为的接口、配置、脚本、Agent 规则/Skill 修改（含配套方案与文档）。
- **直接处理（不建 SOP）**：问题咨询、原理解释、只读分析/独立审阅、状态查询、纯文档措辞整理，以及暂存/提交已有改动（仍须遵守既有任务的门禁与授权）。
- 是否走 SOP 取决于工作性质，不取决于问句形式或改动行数；咨询转为开发修改时再进入 SOP。

## 开发任务启动检查

确认属于开发任务后，在探索方案或编辑业务文件前：
1. 读取 `.wally/core/entry.md` 并运行 `python3 .wally/scripts/sop_context.py` 按当前分支定位任务（无任务时在非默认分支直接建任务，在 `main`/`master`/`HEAD` 自动 `git checkout -b <新分支>` 后运行 `create_task.py` 并进入 `01 Clarify`）。
2. 首次工作说明报告：实际分支、任务目录、当前阶段与下一步。
3. **按阶段自包含加载**：启动/恢复时读一次 `.wally/core/`；进入第 N 步后只读 `.wally/stages/0N-<stage>/` 下的 `README.md`、非空 `standard.md`、用户自定义 `*.md` 与 `skills/`，无需跨阶段串读。压缩上下文、切分支或委派子 Agent 后重新定位。

## 六阶段闭环

- 01 Clarify: 澄清需求与验收条件，记录当前阶段和下一步。
- 02 Plan: 制定方案与实施计划，写明设计依据。
- 03 Implement: 编码实现，并在验证后做知识回写。
- 04 Build: 构建产物并准备部署。
- 05 IT: 做集成测试与验收验证，再进入评审。
- 06 Commit: 审查证据后提交，并报告当前阶段与下一步。
- 知识回写: 把已验证结论更新到 `.wally/docs/INDEX.md`，完成知识沉淀。
- 阶段裁剪: 仅当 Build 或 IT 的 command 与 guide 都为空且 readiness 不是 pending 时才允许跳过；跳过原因必须写入 Review，不得把跳过当成通过。
- 上下文恢复: 压缩上下文、切分支或委派后，重新读取 `.wally/core/entry.md` 按当前阶段续接。

### 阶段依赖速查

> 启动或恢复 SOP 时读一次 `.wally/core/`；进入任一阶段后，只加载该阶段目录（`.wally/stages/0N-xxx/` 下的非空规则与专属 `skills/`）及对应检查点。

| 阶段 | 阶段目录（默认规则 + 项目规范 + 专属 Skill） | 工具 / 检查点 |
|---|---|---|
| 01 Clarify | `.wally/stages/01-clarify/` | `sop_context.py`、`create_task.py`、`date` |
| 02 Plan | `.wally/stages/02-plan/` | `.wally/docs/INDEX.md`、`date` |
| 03 Implement | `.wally/stages/03-implement/` | `sop_context.py --checkpoint implement`、UT/覆盖率 |
| 04 Build | `.wally/stages/04-build/` | `sop_context.py --checkpoint build`、`config.json`（可选 `wally-open-cli`） |
| 05 IT | `.wally/stages/05-it/` | `sop_context.py --checkpoint it`、`config.json`（可选 `wally-open-cli`） |
| 06 Commit | `.wally/stages/06-commit/` | `token_report.py`、`git`、`date` |

- 开始 Implement / Build / IT 前若仓库存在 `.wally/scripts/sop_context.py` 则运行对应 `--checkpoint`；仅当脚本实际返回退出码 `3` 时等待用户确认，在回复正文原样展示原因与脚本输出的 12 位十六进制口令 `CONFIRM SOP <12位hex>` 并等待用户明确回复（不得自行确认、修改 `.wally/local/sop-confirmations.json`，**无脚本或未返回退出码 `3` 时严禁自行编造如 `CONFIRM SOP 3` 的口令**）。
- Build / IT 仅在 `.wally/config.json` 中对应 `command` 与 `guide` 均为空且非 `readiness: pending` 时自动 `SKIPPED`。用户明确允许跳过已配置但受阻的 Build / IT 时，改为 `[SKIPPED: user authorized; not verified]`，不得继续标 BLOCKED，也不得写成未配置。跳过不等于通过，必须在 Review 中披露。

## 客户端目录软链

受管客户端配置位于 `.wally/.{codex,cursor,codebuddy,claude,windsurf,github,agent}`；若仓库根缺少当前客户端目录，创建指向 `.wally/.<client>` 的相对软链（Copilot 仅软链缺失文件），不覆盖已有用户文件。Hook 仅对已识别业务编辑触发 SOP 确认，普通 Shell/Git 不拦截；已有客户端权限与用户授权边界继续生效。
<!-- wally-init:entry:end -->
