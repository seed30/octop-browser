# 04 Build · 构建与验证环境部署规则

## 前置检查

- 负责构建产物并按项目方法部署到验证环境、检查生效，为 `05 IT` 提供可用版本（不表示发布生产）。
- 读取本任务 `execution.json` 的 `build` 配置：
  - 若 `readiness == "pending"`：标记 `BLOCKED`，按 `gaps` 向用户询问补齐，不得自动跳过。
  - 若 `command` 与 `guide` 均为空：自动 `SKIPPED`（沿用任务创建时已生成的跳过记录与零耗时行），不准备环境；跳过不等于通过，须在 Review 披露。
  - 已配置任一方法：开始操作前运行 `python3 .wally/scripts/sop_context.py --checkpoint build`，按配置方法执行；缺工具/环境/权限或失败时，在用户明确授权前标 `BLOCKED`，不得伪装成未配置跳过。
  - 用户明确允许跳过本步（例如「先跳过这两步」）后，把 `BLOCKED` 改写为 `[SKIPPED: user authorized; not verified]`，勾选 Progress，并在时间记录写明授权与未验证范围。这不是通过。没有这句授权时保持 `BLOCKED`。

## 质量门禁

- 记录部署范围、代码版本、生效验证结果与可执行回滚方案。
- 已配置环境验证的 Bug / 性能任务：热更前保留未修复基线 A 的版本、输入与证据；无法真跑时说明原因与等价历史证据。

## 知识库动作

- 读取 `.wally/project.md` 绑定的部署执行规范及相关运维文档；若环境或部署方式有新事实，回写权威文档。

## 自定义扩展

- 项目级构建部署配置可写入同目录 `config.json`（优先于顶层 `.wally/config.json`）；未配置 `config.json` 时自动回退读取同目录非空 `standard.md`；额外规则直接放同目录 `*.md`；如需本步专属 Skill 可在同目录建 `skills/<name>/SKILL.md`（独立工具 `wally-open-cli` 可按需从 `.agents/skills/` 调用）。
