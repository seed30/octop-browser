# SOP 工作流总览与通用规则

<!-- wally:root-summary:start -->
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
<!-- wally:root-summary:end -->

## 进度、记时与回退

- `00-overview.md` 是任务进度、授权与跨阶段决策的单一真相源；新任务固定保留 01–06 六行。
- 预生成的阶段产物文件（`01-clarify.md` 等 `0N-*.md`）已存在于任务目录，写入前先读取（`Read`）或使用局部编辑（`Edit`），避免直接覆写触发未读报错。
- 每步开始/结束用本机 `date "+%Y-%m-%d %H:%M:%S"` 记录精确到秒的时间；漏记仅允许按本任务真实对话证据补齐并注明来源，无证据退回缺步重做并当场记时，禁止猜测或标“漏记”放行。
- 合法承接/跳过（如 `design.md` 跳过 Clarify、未配置自动跳过 Build/IT，或用户授权跳过已阻塞的 Build/IT）记录理由与完整时间行。未配置或 design.md 跳过的开始=结束、耗时 `0s`、对话轮次 `0`；用户授权跳过按实际对话记轮次。
- 设计问题回 `02 Plan`，代码/UT/Docs 问题回 `03 Implement`，环境问题修复后重跑；代码变更影响既有证据时必须重验。
- 跨任务参考仅在用户指定时读取，不得以其他任务证据证明本任务通过。

## 交互与暂停边界

- 每个阶段结束后汇报结论、证据、耗时与下一步，并等待用户确认后才进入下一步。用户明确允许后续步骤直接往下走时，把授权范围写入 `00-overview.md` 关键决策，授权范围内不再逐步确认。Commit / Push 仍单独需要授权。用户沉默不算确认。
- 需要暂停的位置：缺少改变实现的业务输入、重大设计取舍、规则冲突、超出既有授权的操作（部署共享/生产环境、删除资源、外部写入、Commit/Push），或用户要求停在某阶段边界。
- 风险分级：低（局部可逆）/ 中（跨模块、公开接口或状态逻辑）/ 高（跨组件、数据迁移、安全、并发或高风险环境），按实际影响而非代码行数评估，低风险不豁免适用门禁。

## 知识库通用原则

- 知识库入口优先查 `.wally/docs/INDEX.md`，缺失时回查 `.wally/project.md` 声明的文档路径与源码并记录缺口。
- 保留 `origin: human` 或 `status: verified` 页不自动覆盖；涉及知识库更新与验收的具体动作见各阶段 `stages/0N-*/README.md`。
- 证据必须包含实际执行命令、代码版本/范围、关键输出与结论；缺工具、空结果、全跳过均不等于通过。
