# SOP 任务路由与范围判断

<!-- wally:sop-scope:start -->
## 先判断是否属于开发任务

- **必须走 SOP**：实现功能、修复缺陷、重构、性能优化，以及改变程序行为的接口、配置、脚本、Agent 规则/Skill 修改（含配套方案与文档）。
- **直接处理（不建 SOP）**：问题咨询、原理解释、只读分析/独立审阅、状态查询、纯文档措辞整理，以及暂存/提交已有改动（仍须遵守既有任务的门禁与授权）。
- 是否走 SOP 取决于工作性质，不取决于问句形式或改动行数；咨询转为开发修改时再进入 SOP。
<!-- wally:sop-scope:end -->

## 任务路由（仅开发任务执行）

以仓库根目录运行 `python3 .wally/scripts/sop_context.py` 的结果为准，按实际 Git 分支匹配 `.wally/plans/*/00-overview.md`：

1. **已绑定任务**：按脚本输出加载任务 `00-overview.md`、全局 `.wally/core/workflow.md`（启动/恢复读一次）、`.wally/project.md` 及当前阶段目录 `.wally/stages/0N-<stage>/`。
2. **无绑定任务**：不中断反问分支名。若当前在 `main`/`master`/`HEAD`，按项目约定（默认 `feat/<short-slug>` 或 `fix/<short-slug>`）保留未提交改动并自动 `git checkout -b <新分支>`；若已在非默认开发分支则直接沿用。分支就绪后运行 `python3 .wally/scripts/create_task.py YYYY-MM-DD_title --branch <任务分支>` 创建任务并立即进入 `01 Clarify`。若 `.wally/plans/design.md` 已存在，初始化自动承接 `01 Clarify` 并直接进入 `02 Plan`（最终在 `06 Commit` 提交前删除）。
3. **异常**：缺文件或多任务匹配同一分支时先解决再继续。

## 加载原则（全局一次 + 步骤自包含）

- **启动 / 恢复上下文**：读取一次 `.wally/core/`（`entry.md` + `workflow.md`）。
- **进入第 N 步**：只加载该步对应目录 `.wally/stages/0N-<stage>/` 下的 `README.md`、非空 `standard.md`（空占位跳过）、用户追加的 `*.md` 与 `skills/` 索引，不再跨阶段串读其他步骤规则。
- 仓库既有编码约束与用户授权边界继续生效。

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
