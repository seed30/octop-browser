---
trigger: always_on
---

# Wally SOP 协作规则

请以仓库根目录的 `AGENTS.md` 作为统一协作入口，并在其中受管 SOP 规则与项目原有约定基础上执行：

- 先按 `.wally/core/entry.md` 判断请求类型，咨询和轻量文档操作不新建 SOP 任务。
- 开发任务运行 `python3 .wally/scripts/sop_context.py`，启动/恢复时读一次 `.wally/core/`。
- 进入任一阶段后，只加载该阶段自包含目录 `.wally/stages/0N-<stage>/` 下的非空规则与专属 `skills/`。
- 仓库原有规则与用户指令继续生效，本规则仅做补充，不覆盖项目已有约定。
