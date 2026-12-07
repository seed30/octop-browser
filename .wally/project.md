# Project Profile

- 扩展：generic
- 扩展版本：2.0
- 流程：6 步
- 语言/解释器/框架版本：引用项目实际规则，不假定最新版本
- 项目规则：.wally/stages/03-implement, .wally/.cursor/rules, .wally/.windsurf/rules, .wally/.agent/rules, .wally/.github/copilot-instructions.md, .cursor/rules, AGENTS.md
- 技术文档：.wally/docs/overview/system-architecture.md, .wally/docs/integrations/index.md, .wally/docs/apis/, .wally/docs/sqls/, .wally/docs/unittest/, .wally/docs/integration_test/, .wally/docs/devops/
- 分支与默认基线：按项目 Git 约定

## 质量门禁

UT 命令、增量覆盖率命令、lint/格式化及 IT 命令：接入项目时按仓库配置与 CI 填写，禁止臆造。
默认增量行/分支阈值：普通业务 80%/70%，核心逻辑 90%/80%，高风险基础设施 90%/85%；Glue/Adapter/简单 CRUD 行 70%～80%，分支放宽值及理由须记录。生成代码/声明式配置凭证据排除，无可执行分支记 N/A。项目更严格规则继续生效。

## 执行适配

- Clarify / Plan：按 `.wally/stages/01-clarify/` 与 `.wally/stages/02-plan/` 执行。
- Implement：遵守 `.wally/stages/03-implement/` 下的默认规则、项目规范与自定义规则。
- Build：由客户在 `.wally/config.json` 的 `build` 中填写 `command` 或 `guide`；未配置自动跳过，已配置时按实际环境、授权、生效检查及回滚执行。
- IT：由客户在 `.wally/config.json` 的 `it` 中填写 `command` 或 `guide` 及结果判定规则；未配置自动跳过。已配置但缺环境/工具、执行失败时如实阻塞，不改成跳过或通过。
- Review & Commit：按 `.wally/stages/06-commit/`（含提交规范：项目已有提交规范（接入时填写路径））；Commit/Push 分别按用户授权执行。
- 外部需求系统/资源释放/云端委托：按项目需要配置，无配置不自动发起。
- Token：codex, cursor, codebuddy, claude；未启用不记作零消耗。

## 项目自定义

填写项目实际命令、门禁来源和专项限制。初始化/升级保留整个文件。
初始化时从项目实际文件补齐执行指引，记录来源、工作目录、命令、前置依赖、结果判据及清理/回滚。必要信息缺失时在 `.wally/config.json` 设可选 `readiness: pending` 并列出具体 `gaps`，向用户询问并等待补齐；阶段标为 BLOCKED，不能自动跳过。

<!-- wally:standards:start -->
## 阶段规范入口

各阶段项目级规范位于对应阶段目录（为空时自动跳过以节省 Token，用户可直接在对应阶段目录追加自定义 `*.md` 或 `skills/`）：

- clarify: `.wally/stages/01-clarify/standard.md`
- plan: `.wally/stages/02-plan/standard.md`
- implement: `.wally/stages/03-implement/standard.md`
- build: `.wally/stages/04-build/standard.md`
- it: `.wally/stages/05-it/standard.md`
- commit: `.wally/stages/06-commit/standard.md`
<!-- wally:standards:end -->
