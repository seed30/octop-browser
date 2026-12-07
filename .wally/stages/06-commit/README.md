# 06 Commit · 终审与提交规则

## 核心职责

- 按同目录 `./skills/final-review/SKILL.md`（若已替换则按实际 Skill）完成最终 SOP 合规审查与代码复核，并将结论写入 `06-review-commit.md`。
- 完成提交准备（含 Token 报告与提交信息），再按用户明确授权分别执行 `git add`、`git commit`、`git push`。

## 质量门禁

1. **时间记录硬门禁（P0，不通过则 Review 不通过）**：
   - `00-overview.md` 恰有 01–06 六行；已完成步骤的开始/结束（精确到秒）、耗时、对话轮次齐全且与 Progress、实际产物一致。
   - 漏记仅可按本任务真实对话证据补齐并注明来源；无证据须退回缺步重做并当场记时，禁止空白或标“漏记”放行。
   - 合法跳过（`design.md` 或未配置的 Build/IT）须有完整时间行（开始=结束，`0s`，`0` 轮）与跳过依据。
2. **Docs 终验**：对照最终任务完整 diff（含已提交、暂存、工作区及新增/删除/重命名源码）复核 `.wally/docs/` 正文、源码锚点与索引一致性；未解决过期或未验证项不得通过。
3. **Token 报告**：已启用 collector 时主动运行客户端 `token_report.py` 并将结果写入 `00-overview.md`，随本任务一并提交 `token.json`（不提交 `token.json.tmp.*`）；未启用如实记录“未启用”，不手填、不将缺失解释为零消耗。
4. **提交规范与授权**：
   - 若存在 `.wally/plans/design.md`，必须在 `git add` / `git commit` 前先删除。
   - 无项目自定义格式时采用 `<type>(<scope>): <subject>`（feat/fix/perf/refactor/docs/test/chore）。
   - 只显式暂存本任务相关文件（含本任务 `token.json`），不提交凭证、`token.json.tmp.*` 或临时测试产物；Review/报告在 `git add` 前写完；未执行 Commit/Push 时只标“准备完成”。

## 自定义扩展

- 项目级评审清单与提交规范写入同目录 `standard.md`；额外规则直接放同目录 `*.md`；替换或新增本步 Skill 直接操作同目录 `skills/`。
