# 03 Implement · 编码与自测规则

## 前置检查

- 开始修改业务代码前，必须运行 `python3 .wally/scripts/sop_context.py --checkpoint implement`。
- 遵守同目录非空 `standard.md` 及用户自定义 `*.md` 编码规则；与本门禁冲突时更严格者生效。

## 质量门禁

1. **Red → Green → Refactor**：先写能暴露问题的测试（Red 须为预期断言失败，环境/语法错误不算），再实现（Green 用同组断言），重构后保持通过。文档类/纯配置任务不伪造 Red/Green 并说明依据。
2. **增量覆盖率**：按 `.wally/project.md` 代码分类阈值核验新增/修改生产代码的增量行与分支覆盖率；无可执行分支标 `N/A`，不得编造或用全量覆盖率替代。
3. **Docs 增量更新**：根据实际 diff 更新受影响的 `.wally/docs/` 权威文档、源码锚点与索引，在 `03-implement.md` 记录「源码变化 → 文档路径 → 更新/无需更新依据 → 校验结果」。
4. **增量 CR**：完成编码与测试后，按同目录 `./skills/incremental-review/SKILL.md`（若已替换则按实际 Skill）对本次改动执行增量代码审查；高严重度（P0/P1）问题未解决不得进入 `04 Build`。
5. **证据留存**：在 `03-implement.md` 记录真实执行命令、退出码、关键输出与结论。

## 自定义扩展

- 项目级编码与测试规范写入同目录 `standard.md`；额外规则直接放同目录 `*.md`；替换或新增本步 Skill 直接操作同目录 `skills/`。
