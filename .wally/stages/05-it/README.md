# 05 IT · 集成测试规则

## 前置检查

- 读取本任务 `execution.json` 的 `it` 配置：
  - 若 `readiness == "pending"`：标记 `BLOCKED`，按 `gaps` 向用户询问补齐，不得自动跳过。
  - 若 `command` 与 `guide` 均为空：自动 `SKIPPED`（沿用任务创建时已生成的跳过记录与零耗时行）；跳过不等于通过，须在 Review 披露。
  - 已配置任一方法：开始操作前运行 `python3 .wally/scripts/sop_context.py --checkpoint it`，按 `02-plan.md` 设计的 IT 用例执行；缺工具/环境/权限或失败时，在用户明确授权前标 `BLOCKED`，不得伪装成未配置跳过。
  - 用户明确允许跳过本步（例如「先跳过这两步」）后，把 `BLOCKED` 改写为 `[SKIPPED: user authorized; not verified]`，勾选 Progress，并在时间记录写明授权与未验证范围。这不是通过。没有这句授权时保持 `BLOCKED`。

## 质量门禁

- **声明式用例转换与沉淀**：对于独立运行器消费的声明式 IT/E2E 用例（如 `.feature`、`browser_it.json`、`regression.json`、接口测试脚本），在本阶段按同目录 `standard.md` / 专属 Skill 把 `02-plan.md` 的 IT 设计转换为可执行用例文件（落到本任务 `cases/` 或项目 IT 用例目录），随即在测试环境执行；执行通过后按 `cases/README.md` 在 `05-it.md` 标明 `promoted:`（沉淀到 `tests/integration_test/` 或 `tests/regression/`）或 `retained:`（仅保留在本任务目录）。
- 测试须具备数据隔离、鉴权与清理策略；按 Plan 逐项核验实际结果，除断言失败外也核验执行/环境错误、Console/5xx 等异常，不仅看退出码。
- 明示跳过原因、未覆盖范围与残余风险。
- 已配置环境验证的 Bug / 性能任务：在等价可控条件下执行修复后验证 B（性能需多轮统计）；A 无有效证据或 B 不通过不得进入 `06 Commit`。

## 知识库动作

- 读取集成测试执行规范与上下游契约文档；运行行为或接口事实变更时回写权威文档，并在代码修复后重新评估 Docs 影响。

## 自定义扩展

- 项目级集成测试配置可写入同目录 `config.json`（优先于顶层 `.wally/config.json`）；未配置 `config.json` 时自动回退读取同目录非空 `standard.md`；额外规则直接放同目录 `*.md`；如需本步专属 Skill 可在同目录建 `skills/<name>/SKILL.md`。
