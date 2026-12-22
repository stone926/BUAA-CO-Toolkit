# BUAA CO Toolkit | VSCode extension for computer organization course (P0-P7)

定位: 本目录（`docs/`）专供 coding agent 与维护者查阅（架构导航、模块索引、实现契约与开发/发布说明）；面向插件用户的使用手册与专题指南位于根目录 `README.md` 与 `guides/`。
入口: src/extension.ts activate()
LSP: src/server.ts (路由) + src/languageClient.ts (客户端)
架构: Client/Server IPC, TypeScript strict

子系统:
  orchestration   | docs/modules/orchestration.md   | 68 files | 扩展宿主层（命令/配置/UI/工具链；含用户 ASM 测试、Logisim 与 hazard 命令）
  common-lsp      | docs/modules/common-lsp.md      | 6 files  | 共享 LSP 基础设施
  mips-lsp        | docs/modules/mips-lsp.md        | 35 files | MIPS 汇编语言支持
  mips-core       | docs/modules/mips-core.md       | 73 files | 纯 TS MIPS 引擎核心（课程与普通 MARS ISA/profile/assembler/machine/devices/events/debug）
  mips-debug      | docs/modules/mips-debug.md      | 19 files | 内置 MARS 调试工作台（VS Code 面板、状态投影与 Webview）
  mips-cli        | docs/modules/mips-cli.md        | 2 files  | 独立、版本化、有界 JSONL ISA/执行/设备接口
  mips-providers  | docs/modules/mips-providers.md  | 10 files  | Provider-neutral 引擎契约与不可变 CourseEnginePlan
  mips-host       | docs/modules/mips-host.md       | 27 files | 懒启动 Worker、自定义指令加载、MARS I/O 与 Java 桥、交互调试
  mips-replay     | docs/modules/mips-replay.md     | 11 files  | manifest v2 用例闭包、可信引擎注册表与证据校验
  verilog-lsp     | docs/modules/verilog-lsp.md     | 102 files | Verilog HDL 语言支持（子模块：verilog-ast 15、verilog-diagnostics 22）
  logisim-lsp     | docs/modules/logisim-lsp.md     | 2 files  | Logisim 电路文件
  hazard-analysis | docs/modules/hazard-analysis.md | 18 files | 内置流水线冲突分析与交互报告
  course-testing  | docs/modules/course-testing.md  | 96 files + host adapters | 随机/用户 ASM 测试、失败定位与用例重跑
  waveform        | docs/modules/waveform.md        | 60 files | 内置 VCD 波形查看器（自定义编辑器 + 仿真并查看波形）
  conformance     | conformance/mips/               | 独立 Node 包：ISA golden、冻结执行语料与 JSONL 门禁；MARS 参考仅用于历史证据
  test-suite      | docs/modules/test-suite.md      | 317 test files| Vitest 测试，含真实自定义指令与 P7 Timer/IRQ probe 集成
  resources       | docs/modules/resources.md       | ~55 files + 5 bundled Icarus runtimes | 静态资源与生成源
  highlighting    | docs/modules/syntax-highlighting.md | 4 grammars | TextMate/semantic 分层高亮

数据流:
  MIPS: Text -> syntax.ts -> ast.ts -> semantic.ts -> parser.ts -> diagnostics, cache: parseCache.ts
  Verilog: Text -> lexer.ts -> statementParser.ts -> astParser.ts/exprAst.ts/blockAst.ts/proceduralAst.ts -> ast.ts -> semanticModel.ts -> diagnostics.ts 调度: syntaxDiag/lintDiag/instanceConnectionDiag/usageDiag/driverDiag/workspaceDiag, cache: parseCache.ts
  Waveform: 仿真并查看波形 -> runIverilog + 生成的 dump 顶层(GRF 逐字) -> .co/wave/<tb>.vcd -> 宿主流式解析为列式模型 -> Webview Canvas 渲染（esbuild 打包到 out/media），同名 .sim.out trace 叠加
  Test: SourceUnit immutable bundle -> 一次性 CourseEnginePlan -> assembler provider -> serialized ProgramImage/DUT bytes -> CourseTracePipeline -> 同一计划的 oracle provider -> bundled Icarus/Logisim DUT -> traceCompare -> HTML/JSON v2 report

自动测试与 P7:
  普通命令和用户 ASM 共用工作区自定义指令选择。JS/TS 使用内置引擎，只有 .class 时使用 co.toolchain.mars 配置的魔改 Mars。随机生成点使用 builtin-ts 和可选冻结 JS/TS 注册表，co.test.instructions 选择侧重点，co.test.concurrency 控制并发（默认 4，1–8）
  P7 stress mode（内部类型，非用户设置）: anchor(TS 课程 oracle 对拍、按宏观 PC 注入外部中断及停机见证) / probe(DM探针黑盒检查) / hybrid(runner 展开为前两者，P7 automatic 固定取值) / off(P3–P6 固定取值，同时关中断与 Timer)；probe 为 DUT-only，不能冒充 full-stack reference evidence

工程专题与契约（`docs/`）:
  development.md: 本地构建、门禁校验、五平台 VSIX 打包、CI smoke 与发布流程
  cpu-failure-workflow.md: 自动测试失败后的交互设计与实现边界
  diagnostic-catalog.md: MIPS/Verilog 诊断代码注册表（由 scripts/generate-diagnostic-catalog.mjs 生成，--check 校验漂移）
  syntax-coverage-matrix.md: 内置 LSP/parser 语法覆盖矩阵
  semantic-colors.md: 语义 token 分类与 VS Code 主题协作

用户文档（面向最终用户，行为或 SDK 变更时同步更新）:
  README.md: 插件安装、界面入口、P0–P7 快速上手、内置工具与 FAQ
  guides/custom-instructions.md: JS/TS 自定义指令编写指南与魔改 MARS 共存说明

代码约定: // @index role — brief
验证:
  日常门禁: npm run check:generated（生成物漂移）、node scripts/check-module-boundaries.mjs（mips-core 依赖边界）、node scripts/check-index.mjs（索引完整性）
  课程门禁: npm run verify:phase6 — 单元验证 + 独立 ISA/course vectors、255 个冻结用例的真实 JSONL 汇编/执行；不启动外部 MARS。普通 MARS 与 P7 syscall 隔离另由 `npm run verify:internal-mars` 验证

普通 MARS 默认经 Worker，标准程序无需 Java；未知指令使用随包 Java 桥调用配置的魔改 Mars，保留 stdin、伪终端、原目录文件 I/O、取消和原子导出。P7 CPU 的 `syscall` 只陷入 0x4180，不执行普通服务。Timer/IRQ 黑盒 probe 保留原有私有 TB；真实 P5 加指令 CPU 和 P7 Timer/MMIO/返回探针另有可选集成测试。
