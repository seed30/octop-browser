# 06. Commit

## 最终 Review

实际 diff、变更后的证据复核、发现/修复结果、Plan 偏差、缺陷闭环与未解决风险。

## 时间记录审计

核验各阶段开始/结束、耗时、对话轮次和产物齐全；补齐仅用真实对话证据。无证据空白/漏记/集中后补不通过，退回缺步重做并当场记时，禁止进入 Commit。

## 外部系统与资源

按项目配置和授权记录实际状态/处理结果，或不适用依据；不得虚报成功。

## 提交准备

- 临时协同设计清理：若存在 `.wally/plans/design.md`（或任务目录内 `design.md`），必须在 `git add` / `git commit` 前删除（`rm -f .wally/plans/design.md`），确认不提交进仓库。
- Message 与显式暂存文件：
- Token 报告：提交前必须将本任务 `token.json` 汇总写入 `00-overview.md`（执行 `python3 .codebuddy/scripts/token_report.py`、`.claude/scripts/token_report.py` 或 `.codex/scripts/token_report.py` 并核对 `<!-- TOKEN_USAGE_START -->` 区块已更新，并随本任务一并提交 `token.json`，不提交 `token.json.tmp.*`）；未启用/不完整如实记录。
- Overview 更新与适用门禁结论：
- Commit/Push 授权及停止边界：

## 执行结果

Commit、Push 的实际结果与失败原因。只完成准备时明确写“未执行”，不提前标记已提交。

## 知识库证据

按任务绑定的 `core/knowledge.md` 执行本阶段职责。记录实际读取的相关路径、源码核验、缺口、受影响文档及更新/无需更新依据、校验结果；最终 Review 对照完整任务 diff 复查。
