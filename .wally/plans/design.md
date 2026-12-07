# Design: 精简两仓行数最多的函数

## 目标与范围
架构梳理结论：octop-browser 是纯 CDP 驱动 Chrome 的 Python 库/CLI，调用链为 cli.py / tool_interface.py / mcp_server.py → session.py → cdp/ → Chrome，旁挂 dom/、actions/、record/；octop-gateway 是多平台消息网关，由 BaseChannel + 10 个平台适配器 + ChannelManager 异步队列编排，消息统一收敛为 InboundMessage / MessageEvent。

按函数定义行跨度统计，两仓各自最长的函数为：octop-browser src/octop_browser/cli.py::_build_parser（96-404，309 行，argparse 子命令声明式配置）；octop-gateway src/octop_gateway/channels/qq/channel.py::_process_inbound（635-861，227 行，QQ C2C 流式回复）。用户已确认范围：两仓各精简本仓最长函数，两仓均为「修改」角色，须满足 2/2 汇聚屏障。

业务目标：在不改变任何对外行为的前提下，把两个巨型函数拆分为职责单一的小函数/协作对象，提升可读性与可维护性。

## 非目标
- 不新增/删除/重命名任何 CLI 子命令、参数、默认值、help 文本与互斥组；_ACTION_ALIAS 与 main/_run_action 不变。
- 不改变 QQ C2C 流式回复语义：_should_stream_c2c 开关、StreamSession 交互、thinking/tool hint、静态回退、错误边界与 finally 清理保持一致。
- 不做跨仓调用关系调整、不新增依赖、不改配置/文档公共接口、不做性能优化。

## 成功判据
- _build_parser 主函数降至 ≤40 行，拆出的子命令注册辅助函数每个 ≤60 行；_process_inbound 降至 ≤60 行。
- CLI 解析结果（命令名、dest、choices、默认值、互斥组）与重构前逐项一致；QQ C2C 事件分派与回退路径行为一致。
- 受影响单测全绿：octop-browser tests/unit/test_cli.py；octop-gateway tests/channels/test_qq_stream.py、test_qq.py、test_qq_stream_blocks.py。
- 最终门禁通过：octop-browser make all（含 make test）；octop-gateway make build / make test-integration（按 .wally/config.json）。跳过项须在 Review 披露。
- 两仓 03 Implement 与单测均完成后才放行 04 Build / 05 IT；06 Commit 前删除 .wally/plans/design.md。

## 跨仓接口 / 数据契约
两仓为独立 Python 包，运行时无相互导入或共享数据模型，本次改动不引入任何跨仓 API、消息格式或配置契约变更。协同契约仅为：统一同名开发分支 feat/simplify-longest-functions；design.md 分发至各仓 .wally/plans/design.md；各仓 02-plan.md 明确改动文件清单、UT/IT 设计与回滚策略；06 Commit 分组展示改动并创建互链 MR。

## 各修改仓库职责边界
### octop-browser（修改）
改动 src/octop_browser/cli.py：将 _build_parser 中 30+ 个子命令按组拆为 _add_*_commands(sub) 辅助函数（browser / interaction / tabs / record / replay 等），主函数仅创建 parser 与 subparsers 并依次调用；保持 _add_common_args / _add_mode_args 复用方式不变。测试落在 tests/unit/test_cli.py，追加解析契约断言。

### octop-gateway（修改）
改动 src/octop_gateway/channels/qq/channel.py：将 _process_inbound 内嵌的 10+ 闭包与状态（text_parts、thinking_parts、media_buffer、answer_prefix）收敛为模块内协作对象/状态容器，把 async for 事件分派拆为独立方法，主函数仅保留开关判断、StreamSession 构造、调用与 finally 清理。测试落在 tests/channels/test_qq_stream.py、test_qq.py、test_qq_stream_blocks.py。

## 依赖与风险约束
- 遵循 octop-browser ruff line-length 88 / mypy strict、octop-gateway 既有 lint/typecheck 规范；不新增运行依赖，不硬编码内部地址或密钥。
- 主要风险：argparse 声明顺序/互斥组被拆分后解析行为漂移；QQ 闭包捕获的状态在抽取后生命周期或 finally 清理顺序改变。缓解：以解析结果逐项对比和既有流式用例作回归基线，抽取仅做等价搬移。
- 回滚策略：两仓均以同名分支上的单次重构提交为单位，回滚即 git revert 该提交；不触碰基线 main 与其他平台适配器。
