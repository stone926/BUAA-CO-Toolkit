# Change Log

All notable changes to BUAA CO Toolkit are documented in this file.

## [Unreleased]

## [1.6.5] - 2026-12-22

- 将插件自有代码许可改为 MIT，补齐随包 Icarus 13.0 的 GPLv3 再分发声明、LGPL-2.1-or-later 声明、版权信息与完整许可正文。
- 每个 Release 增加 tag 仓库源码快照 `buaa-co-toolkit-<version>-source.tar.gz`，并在 README 与 Release notes 中提供固定版本的对应源码入口。

## [1.6.4] - 2026-11-24

- 本版包含 1.6.3 候选版的全部改动。P7 自动功能测试按 SR 和 Cause 的已定义字段判分，保留完整 EPC 检查和原始读数。
- 修复 P7 外部中断漏过首次目标 PC，以及仿真截断时 Timer 和中断优先级用例误报的问题。自动测试通过用例的存储占用也有所减少。
- 更新安装包验收，验证从失败用例跳转到归档中的汇编快照和准确行号。1.6.3 候选版在这项验收中停止，未上架。

## [1.6.3] - 2026-11-24

- P7 自动功能测试按 SR 和 Cause 的已定义字段判分，保留原始读回值，EPC 仍按完整 32 位核对。写回对比面板会标出仅未实现位不同的样本。
- 修复 P7 在双中断返回、同步复位和外部中断屏蔽用例中可能错过首次目标 PC 的问题。Timer 与中断优先级用例在仿真提前结束时，会区分未执行的场景和已观测到的 CPU 错误。
- 减少自动测试通过用例的磁盘占用，复用 Icarus 测试台，并无损压缩较大的程序映像和参考事件。失败用例仍保存复现所需的证据。

## [1.6.2] - 2026-11-24

- 发布下方 1.6.1 的全部改进。1.6.1 候选在上架前被旧版 P7 中断安装包验收断言拦截，现已同步验收脚本至当前模板。
- 修复调试工作台在汇编后收到迟到的 include 创建事件时误判源码已改变的问题。

## [1.6.1] - 2026-11-24

- 统一自定义指令的编辑器识别、终端执行、机器码导出和 CPU 测试。工作区优先加载 JS/TS 定义，仅有 `.class` 时自动使用配置的魔改 MARS。未知指令、缺少 JAR 或 JAR 不兼容时会显示具体原因。
- 修复 P6/P7 专用脚本指令在终端中的识别问题。自定义指令的悬浮提示显示语法高亮及 JS/TS 编码表。
- 用户汇编测试自动选择参考引擎并显示执行阶段。P4–P6 测试按参考引擎实际执行的步数设置仿真窗口，减少短用例的等待时间。
- 扩大 P3–P7 自动测试的可写通用寄存器覆盖。加强 P7 对异常、中断、Timer 和返回边界的公开信号检查。
- 清理已弃用的扩展配置项。

## [1.6.0] - 2026-11-14

- 新增 JS/TS 自定义指令：一份定义可用于内置汇编、执行、机器码导出及 CPU 随机对拍，提供创建命令、类型提示、生成配方和冒险时序元数据，无需额外安装 Java、Node 或 tsc。
- 恢复魔改 MARS 自定义指令支持：运行、导出或用户 ASM 测试遇到未知指令时，可使用 `co.toolchain.mars` 和工作区 `.co/custom-instructions` 中的指令类；随包提供 Java 适配桥，并保留控制台输入、终端交互、文件读写和取消能力。
- 新增用户汇编文件或目录批量测试，复用 P3–P7 对拍、失败报告与测试历史；每个用例绑定相同的脚本或 Jar/class 快照，重跑时核实参考依赖，保留 P7 原有 Timer、MMIO、异常和中断黑盒检查。
- 补充课程自定义指令练习、真实 CPU 与 P7 探针集成回归；最低支持的 VS Code 版本提升至 1.101。

## [1.5.16] - 2026-11-12

- 冲突分析报告新增完整细分：保留原有课程计分键的同时记录全流分类计数与助记符/端口/动态间隔键，每个阻塞周期列出全部参与端口的原因；实例截断不影响完整计数，旧报告缺少细分时显示「未采集」而不是零。
- 新增值差与效果敏感性检查：在实际提交前替换一个源端口或 HI/LO 半部，用纯执行语义比较当前指令的架构效果，区分效果改变、效果不变与未评估；只访问普通 RAM，不提交状态或设备事务。
- 打开 `.co/cases` 保存用例时校验 manifest、源码闭包、映像与所选文件的一致性，复用保存映像并载入原外部 IRQ 调度；文件改动、阶段冲突或配置不一致时拒绝分析，不静默继承旧调度。
- 自动测试的冒险目标改为公平调度，具体指令/端口目标不再被类别债务长期阻塞；补充 `jal → sub.rt`、`$31` 连续写间隔 0/1 与 1/0、`add → lw → add` 双端口旧值竞争等可观察见证，并补齐默认 P7 程序原有的 JR 目标缺口。

## [1.5.15] - 2026-11-10

- 发布跨会话历史留存改进，包含下方 1.5.14 的全部内容；1.5.14 候选被独立 CLI 的旧策略断言拦截，未上架，现已同步该检查。

## [1.5.14] - 2026-11-10

- 自动测试在整个工作区的历史中合计只保留最新 10 个通过测试点，跨会话统一清理旧通过用例及产物；失败和错误用例全部保留。启动时读取历史一次，后续按批次增量清理，历史重跑通过后同样生效。

## [1.5.13] - 2026-11-06

- 发布独立项目识别、项目级配置及 Verilog 高亮修复，包含下方 1.5.12 的全部改进；1.5.12 候选被 Windows 安装包验证拦截，未上架。
- 修复 Windows 项目源路径大小写丢失导致 Icarus 诊断无法在编辑器显示的问题，覆盖自动推断及显式文件、目录源集合。

## [1.5.12] - 2026-11-06

- 自动根据 Verilog 模块所在目录和依赖关系识别独立项目，减少不同 CPU 同名模块的误报，并提供快速修复以保存推断结果。
- 将工作区默认配置与项目配置分开：手动选择 Profile 和项目向导仅配置当前项目，支持同一工作区内 P4、P5 等项目独立使用各自的 Profile、入口和仿真设置。
- 根据当前项目源码自动推断课程阶段，打开工具链报告后保留源码上下文；复用其他项目模块时，依赖优先绑定其所属项目，避免混入其他 CPU 的源码。
- 修复条件编译分支中标识符缺少高亮，以及缩略图将宏条件显示为大号标题的问题。
- 放宽外部工具和集成测试的时间限制，减少高并发环境下的偶发超时。

## [1.5.11] - 2026-11-04

- 修复 P3 Logisim 自动测试未驱动 reset、导致需要复位的 CPU 从 PC=0 开始并提前终止的问题；仅在派生测试电路中施加一次异步复位，排除复位期间的写回记录。
- P3 仿真失败报告保留具体 PC、复位或超时原因，排查页可打开保存的 Logisim 运行日志。
- 补充真实 Icarus 回归，验证 P4–P7 自动与用户测试台在时钟上升沿保持复位，并从复位后的 PC=0x3000 开始执行。

## [1.5.10] - 2026-11-04

- fix(verilog): recognize parenthesis-free system calls (399f4a2)
- fix(verilog): isolate Icarus preflight from compilation timeouts (910b70c)
- fix(lsp): deduplicate quick fixes and localize action titles (aeb8fac)

## [1.5.9] - 2026-10-23

- 持续测试启动和运行时，编辑器右上角的火箭按钮切换为「停止持续测试」；手动停止、自然结束或出错退出后恢复启动入口，停止清理期间仍保持停止按钮。

## [1.5.8] - 2026-10-23

- 在编辑器右上角加入「启动持续测试」火箭按钮，P3–P7 工程可直接启动，与侧栏入口使用相同的测试流程。
- 修复 MIPS 格式化会改写逗号字符字面量、删除未完成语句的问题；保留源码内容，并遵循编辑器的空格/Tab、缩进宽度和文件尾空白设置。
- 补齐真实 VS Code 格式化文档、选区、保存、撤销/重做回归，覆盖 Verilog 与 MIPS，并纳入五平台安装包验证。

## [1.5.7] - 2026-10-23

- 正式发布本轮 Verilog 语法、常量与作用域、宏预处理、function/task、generate 和 Icarus 报错定位增强，包含下方 1.5.6 的全部改进；1.5.6 候选被跨平台测试门禁拦截，未上架。
- 修复 include 回归测试中硬编码 Windows 文件 URI 的平台假设，改用本机绝对路径，并保留中文、空格及传递 include 的检查。

## [1.5.6] - 2026-10-23

- 新增 `co.verilog.projects`，可按练习或阶段划分独立源码集合；跨文件跳转、连线视图、诊断与外部检查按工程解析，同名定义有歧义时不再猜测目标。
- 加强重命名和常量折叠、提取的检查，保留表达式位宽与有符号上下文，避免关键字、声明冲突、作用域捕获和不完整宏重命名造成错误改写。
- 补齐 Verilog 必填表达式、声明范围、常量上下文、参数循环依赖、重复声明、function/task、generate 和拼接检查，修复合法形参及生成作用域的误报。
- 改进条件编译、指令参数、宏调用数量和展开残缺检查，保留宏生命周期与调用位置，并对未解析的 include 或工程依赖保持谨慎。
- 改善实例数组端口连接、驱动区间与函数参数绑定；新增基于词法作用域的 function/task 签名帮助，保留合法动态索引、X/Z 常量和旧式端口补充声明。
- 优化 Icarus 报错定位，保留本地精确诊断并关联编译器信息；源码编辑后清除过期结果，增加真实 bundled Icarus 正反例和编辑器诊断回归验证。

## [1.5.5] - 2026-10-16

- 修复 Verilog/SystemVerilog 手动输入 `else` 时被自动左移一级的缩进异常：`else` 紧跟自身分支的 `end`，此前会与 `if` 错位；`end`、`endcase`、`endmodule` 等闭合关键字的自动缩进保持不变。

## [1.5.4] - 2026-10-05

- 修复 Verilog 函数返回位宽、右移表达式与控制语句引用分析，减少位宽和未使用信号的误诊断。
- 统一 Verilog 反引号宏调用与预处理指令的词法高亮。
- 修复实例连接空格、模块列表闭括号、赋值续行和三元链对齐，保留已有换行与空行，并保证重复格式化稳定。
- 格式化改为统一 Verilog 风格，移除旧 `co.verilog.format.*` 设置；缩进仍遵循编辑器的 Tab/空格与宽度设置。

## [1.5.3] - 2026-10-04

- docs: 移除冗余文档 (97119e6)
- feat(test): add bounded concurrency and shared Icarus compilation (26433f5)
- fix(test): canonicalize temporary case paths on Windows (83d2900)

## [1.5.2] - 2026-10-02

- 写回对比改为专用事件对照页：按自动测试规则对齐、忽略时间戳与排版噪声，首差异上下文、逐字段高亮、差异导航和 PC 源码跳转；保留原始日志行入口。
- 测试、排查、冲突分析与波形默认在当前编辑器组打开，源码跳转优先复用已有页签；测试历史复用同一面板。排查页可一键合并已有编辑器组，避免连续横向分栏。

- 自动测试失败后可直接进入用例排查页，查看首差异、分别定位参考与 CPU 的汇编指令、对比写回记录及查看运行日志。
- 支持用保存的程序和测试输入检查当前 CPU，并保留独立重跑记录；P4–P7 可按需重跑生成波形，历史记录可重新打开已保存波形，取消状态单独记录。
- 修复首个寄存器覆盖测试点的结果无法写入历史的问题，确保其失败状态和定位证据正常保留。

## [1.5.1] - 2026-10-02

- 正式发布内置 MARS、调试工作台与 ASM 工具链整合，包含下方 1.5.0 的全部功能；1.5.0 候选被 CI 门禁拦截，未发布。
- 清理命令行测试工具中残留的外部 MARS 验证入口，修复跨平台构建失败，并将 headless CLI 测试纳入发布门禁。
- 修复真实 VS Code 测试脚本同时修改磁盘文件和编辑器导致的版本竞争，稳定 Linux 及其他平台的打包验证。

## [1.5.0] - 2026-10-02

- 内置 MARS 汇编与执行引擎，ASM 运行、标准输入、终端运行和机器码导出不再依赖外部 MARS 或 Java。
- 新增 MARS 调试工作台，支持单步、断点、暂停、重置、寄存器、内存、符号、交互控制台及系统服务参考。
- 汇编器、ASM 补全/悬停/诊断和调试工作台共享指令、寄存器、指示符及系统服务定义；P7 的 `syscall` 仍只产生异常并进入 `0x4180` 内核。
- 改善深色、浅色和高对比度主题；统一标签页面尺寸，提供展开阅读，并保留滚动位置、搜索条件和键盘导航焦点。
- 修复 PC 自动跟随、输入等待期间的内存跳转和断点更新、符号导航及输入聚焦等交互问题。
- 增加真实 Worker、课程冻结用例、浏览器交互与打包后 VS Code 的端到端验证，覆盖 Windows、macOS 和 Linux 发布包。

## [1.4.4] - 2026-10-01

- feat: 增强 Verilog 保真格式化与选区支持 (98a9127)

## [1.4.3] - 2026-10-01

- 修复普通 MARS 运行、标准输入和终端运行被课程 Profile 限制的问题；支持任意阶段及未配置 Profile 的 ASM，兼容旧超时值 0。
- 修复宏定义被误当作区域标题、在缩略图中异常放大显示的问题，保留宏折叠。
- 修复宏体中的汇编指令、伪指令和参数标签高亮，保持宏内外语法颜色一致。
- 新增 `tb.v`、`testbench.v` 自定义 testbench 文件名识别，统一应用于仿真、波形与编译源筛选。
- 增加真实 VS Code、MARS 和 Icarus 的运行、导出、自定义 TB 与波形端到端回归验证。

## [1.4.2] - 2026-09-30

- fix(ci): update the Windows CLI smoke test to verify the complete P7 first round, including GPR coverage and all five interrupt-return variants.

## [1.4.1] - 2026-09-30

- refactor(mips): migrate MARS workflows to stock 4.5 (5249792)

## [1.4.0] - 2026-09-30

- fix(testing): show special probe outcomes and live history (beedd17)
- fix(testing): localize user-facing diagnostics in Chinese (e30b101)
- fix(testing): preserve continuous Mode-1 interrupt coverage (09ec170)
- feat(testing): add P7 return-boundary probes and scoped stress cases (d9ce37f)
- feat(testing): strengthen generated control flow and P7 hazard coverage (d79220b)
- feat(ui): refresh report views and unify extension icons (1c15f42)
- perf: reduce activation, decoding, indexing and waveform costs (f652685)
- 优化文档 (9f1d368)
- chore(conformance): drop the fixed-runner MARS benchmark lane (4235cbf)
- docs(index): correct P7 stress mode semantics and surface the conformance package (7954b22)
- docs: refresh and condense module index documentation (f6b68bb)
- docs: remove extra doc (5f7454b)

## [1.3.1] - 2026-09-27

- Ships all 1.3.0 features listed below; the 1.3.0 release was blocked before publishing by a Linux test fixture filename mismatch.
- test(waveform): use the exact dump filename in trace timing tests so they pass on case-sensitive platforms.

## [1.3.0] - 2026-09-27

- feat(hazard): replace external Hazard-Calculator/Java/Python analysis with the built-in MIPS engine and shared course pipeline model; analyze ASM, HexText, Logisim raw and COE with cancellation, bounded execution, persisted reports, searchable events, coverage filters and theme-aware UI
- feat(verilog): add a built-in waveform viewer that opens `.vcd` files as a VS Code editor tab: signal tree with search, canvas waveforms with distinct 0/1/x/z rendering, cursor values, adaptive time ruler, zoom/pan/drag-to-zoom, change and clock-cycle stepping, markers with Δt and cycle counts, hex/binary/signed/unsigned/ASCII/MIPS-instruction radixes, groups and colors, jump to Verilog source, light/dark/high-contrast themes, and signal lists that survive reopening and re-simulation
- feat(verilog): **Simulate and View Waveform** runs the testbench with the bundled Icarus, records every signal plus each word of small memories such as the GRF (shown with `$sp`-style aliases), and overlays the testbench's `$display` GRF/DM writes on the time axis with click-to-jump
- fix(mips-core): encode `sllv`/`srlv`/`srav` in MARS operand order (`rd, rt, rs`); the builtin assembler previously swapped `rs` and `rt`
- fix(verilog-lsp): map positional `#(...)` parameter overrides onto `parameter`s only, skipping `localparam`s as elaboration does, so width diagnostics, inlay hints and the named-parameter code action target the overridden `parameter`
- fix(verilog-lsp): report a named override of a `localparam` (`localparam-override`), and leave localparams out of `#(...)` completion, signature help and **Fill parameters**
- fix(verilog-lsp): scope declarations inside generate `begin … end` blocks: signals used in their block no longer raise implicit-net warnings, go-to-definition picks the declaring branch, and drivers on different `if`/`else` generate branches are not reported as multiple drivers
- feat(verilog): waveform **jump to source** resolves signals declared inside generate blocks (for example `tb.uut.lane[0].w`) to their own declaration

## [1.2.3] - 2026-09-23

- fix(ci): back the bundled Icarus course smoke's P6/P7 data-memory writes with real `sw` instructions so the DM store contract passes and all five platform VSIX packages verify again
- test(test-cli): expect the default hybrid P7 round to prepare the anchor plus every automatic probe shard
- chore(release): first Marketplace and GitHub release since 1.2.0; it also ships the 1.2.1 and 1.2.2 changes listed below, whose release packaging failed

## [1.2.2] - 2026-09-23

- feat(verilog): simulate P1 modules with an editable `.co/tb/<module>_tb.v` testbench; the first run creates and opens a stimulus scaffold (declared ports, input initialization, clock/reset detection including `Clk`/`Reset`/`clr`/active-low resets, `$monitor` output, parameter-aware widths, and a marked stimulus block) instead of silently simulating an input-less runtime testbench, and later runs use the user's stimulus
- feat(verilog): write **Generate Testbench** output to `.co/tb`, never overwrite existing `.co/tb` files without confirmation, compile `.co/tb` testbenches explicitly after project sources in Icarus and ISim runs, and include a saved `.co/tb` testbench in on-save compiler checks
- fix(verilog): make P1 runs target the module under the cursor even when a wizard-created `main` top module exists
- docs: describe the `.co/tb` workflow and keep `.co/tb/` out of the recommended `.gitignore` pattern

## [1.2.1] - 2026-09-04

- fix(test): restore strict TypeScript checks (819d591)
- fix(course-testing): address CPU automatic test audit (ef55a70)
- update doc (dcf2f08)
- fix(course-testing): cover P7 interrupt and Timer probe gaps (a2feeb6)

## [1.2.0] - 2026-09-02

- feat(verilog): bundle Icarus Verilog 13.0 for Linux x64 and ARM64, built and verified on Ubuntu 22.04 with no separate Icarus installation required
- perf(packaging): include only the matching platform's Icarus runtime in each Windows, macOS, and Linux VSIX while preserving its licenses and corresponding-source information
- fix(lsp): preserve pending on-save compiler diagnostics when unrelated VS Code settings change
- test(ci): verify the final VSIX on five native platforms, including real VS Code activation, LSP diagnostics, simulation commands, and a fixed P4 Worker trace comparison; reuse these checks before publishing

## [1.1.1] - 2026-09-02

- fix(release): keep corresponding-source filenames stable through GitHub Release upload and verify both `SHA256SUMS` and the final remote asset-name set

## [1.1.0] - 2026-09-01

- feat(verilog): bundle Icarus Verilog 13.0 for macOS 14+ on Apple Silicon and Intel, with no Homebrew installation required; keep ISE/ISim-only features Windows x64-only
- chore(release): publish and smoke-test `win32-x64`, `darwin-arm64`, and `darwin-x64` VSIX packages on native runners, and attach deduplicated corresponding sources to the GitHub Release

## [1.0.7] - 2026-08-31

- fix(test-cli): align bundled Icarus preflight (2048966)
- perf(course-testing): cache simulation builds and reduce IO (c9ef1e9)
- feat(toolchain): prefer bundled assembler and Icarus (9adc6f9)

## [1.0.6] - 2026-08-31

- fix(course-testing): surface the first path-safe Icarus/ISim compile or runtime diagnostic in continuous-test reports, bound simulator process output, and preserve private Icarus failure logs with each reproducible case
- refactor(config): reduce the normal Settings UI from 42 low-level options to 20 course and user-experience settings, while keeping existing advanced values compatible and hidden unless configured
- fix(config): apply resource and machine scopes consistently, derive project defaults from the selected Profile, and keep machine tool paths out of workspace settings

## [1.0.5] - 2026-08-30

- fix(verilog): enable the bundled Windows Icarus processes' UTF-8 code page so projects and temporary files with non-ASCII paths work independently of the system locale
- test(release): run the packaged-runtime Unicode-path smoke in regular Windows portability CI before a release tag is created

## [1.0.4] - 2026-08-30

- fix(ci): make bundled-runtime and replay source-graph tests portable across Linux and Windows path representations
- fix(ci): decouple the headless test CLI from VS Code language-client command glue and compile only its import closure

## [1.0.3] - 2026-08-30

- feat(verilog): bundle Icarus Verilog 13.0 and its Windows x64 runtime dependencies for compiler-level syntax checks and course simulation without a separate ISE/MSYS2 install
- feat(verilog): select bundled Icarus when `co.toolchain.isePath` is empty and retain fuse/ISim as the explicit ISE opt-in, with no silent fallback for invalid non-empty paths
- feat(verilog): keep ISE project, ISim waveform, and existing VCD commands as ISE-only capabilities
- fix(verilog): support nested source-tree includes, serialize shared Icarus workspace artifacts, and keep generated course testbenches compatible with custom machine-code filenames
- breaking(config): replace `co.verilog.syntax.ise.enabled/mode/timeoutMs` with `co.verilog.syntax.external.mode/timeoutMs`; ignore the removed `co.project.simBackend` setting
- chore(release): publish a single verified `win32-x64` VSIX artifact to both Marketplace and GitHub Releases, including bundled-runtime licenses, notices, and verified corresponding-source archives

## [1.0.2] - 2026-08-13

- fix(course-testing): target stable Mars v0.6.3 (a026eab)

## [1.0.1] - 2026-08-12

- refactor(highlighting)!: delegate semantic colors to VS Code (661dc00)
- feat(highlighting): rebuild syntax and semantic coloring (42c9c8a)
- fix(verilog): preserve ISE project compilation order (57173f5)
- docs: 移除冗余审查文档 (0bcc7bc)
- fix(course-testing): align automatic tests with course semantics (27b73ce)
- fix(verilog): expand begin completion to block (23f90d6)
- feat(verilog): filter noisy ISE port warnings (314b4e1)

## [1.0.0] - 2026-07-03

- 微调默认指令集 (98aa6c0)
- 微调默认指令集 (27f6bf8)
- chore: keep setting descriptions user-facing (a0643f2)
- 修改p7测试配置默认值 (d3f2c04)
- 修改p7测试配置默认值 (0c9ec4f)
- chore: improve generator instruction setting description (c74f3a5)
- chore: regroup vscode settings (9e5fd5c)
- 修改p7测试配置默认值 (1604093)
- refactor: remove Verilog format style preset (ba660d2)
- fix: remove Verilog alignment legacy fallback (5347a36)
- fix: group Verilog alignment settings (b027db5)
- fix: align ternary chains after inline assign branch (97f88f6)
- feat: configure Verilog ternary alignment (983c30d)
- feat: align multiline Verilog ternary chains (f036501)
- fix: make Verilog port alignment idempotent (f966114)
- fix: align Verilog module port ranges (2a4ac08)
- chore: prune unused npm scripts (a52d2b4)
- chore: sync manifest config in workflows (eeb72c8)
- fix: 修改配置分组的名称 (07121c2)
- feat: add configurable Verilog formatter alignment (0f378e6)

## [0.7.1] - 2026-06-28

- fix: normalize ISim paths across CI platforms (54d548b)

## [0.7.0] - 2026-06-28

- 移除中间产物 (e651452)
- docs: align diagnostic coverage docs (82f7b84)
- test: make new verilog tests ci portable (2922576)
- chore: ignore local agent state (0cb5964)
- test: strengthen plugin behavior coverage (a77d465)
- refactor: split verilog service and isim runner (bca6a3b)
- fix: consolidate reports templates and file inputs (ff52214)
- fix: source profile and lint metadata from catalogs (8a9b241)
- fix: derive manifest config from course resources (f212c6a)
- doc: Update INDEX (7b7d247)
- perf: speed up semantic token startup (088061c)
- fix: keep original template extensions (e150cda)
- fix: centralize generated text templates (1964179)
- fix: centralize workspace file selection (0fda59e)
- fix: split course trace batch runner (a2e3db6)
- fix: split course trace runner (5933195)
- fix: split verilog testbench resolution (d74ad66)
- fix: split verilog simulation inputs (c42ec5b)
- fix: render p7 probe asm from templates (e6a1cbf)
- fix: render generic verilog testbenches from templates (6ff4079)
- fix: render wizard starter files from templates (6771ac0)
- fix: split verilog lsp providers (80c67f9)
- fix: split verilog ise project generation (d2b7f87)
- fix: split course test generator workflow (d56d90e)
- fix: render p7 testbench from templates (13feb6f)
- fix: load profile inference hints from course config (5a71a86)
- test: track deprecated compatibility exports (672b76d)
- fix: reuse document result cache for parsers (fc1d94c)
- fix: remove redundant activation events (410458a)
- fix: remove legacy case sidecar metadata (6472b54)
- fix: share process execution core (7eccca1)
- fix: share webview report layout (7e42990)
- fix: centralize path utilities (68f4f9a)
- fix: load logisim trace profile from course config (fae8320)
- fix: load asm generator profiles from resources (5a0550e)
- fix: add verilog lint rule catalog (1ae634a)
- fix: derive profile capabilities from course config (d5e1b4d)
- fix: centralize configuration defaults (8ed0146)
- fix: centralize P7 hardware constants (425b341)
- doc: update index (5aff185)
- doc: update index (d9b3433)
- refactor: extract P7 exception handler ASM to resource .asm files (b9c2971)
- refactor: externalize expectedPorts and trace format patterns to courseConfig.json (e1e27e4)
- refactor: replace hardcoded .co path strings with CO_* constants (5f232dc)
- refactor: centralize all 48 command IDs into Commands object (40588e2)
- refactor: centralize profile groups and path constants in src/constants.ts (095bf39)
- refactor: eliminate P7 constant duplication between constants.ts and randomBody.ts (884d6f1)
- refactor: extract buildMarsArgs to dedicated marsArgs.ts module (bcdcd89)
- test: strengthen test coverage for hardcoded values (TDD Phase 0) (d6f45a4)
- refactor(asm): 伪指令数据驱动 (bc55518)
- doc: 多级索引 (c514db5)

## [0.6.0] - 2026-06-25

- chore: tighten VSIX package ignore rules (170a777)
- test(verilog): cover syntax boundaries and performance (ff4d27e)
- test(mips): cover instruction and directive syntax matrix (96946b9)
- fix(verilog): support generate and course-out syntax diagnostics (868d648)
- fix(mips): report lexical and malformed line diagnostics (14be7a8)

## [0.5.1] - 2026-06-24

- fix(test): compact continuous test artifacts (c3c7048)

## [0.5.0] - 2026-06-24

- fix(verilog): stabilize workspace module diagnostics (9934b1b)
- fix: align course diagnostics with real projects (f375bd1)
- fix: reduce Verilog real-project diagnostic noise (2a33821)
- refactor: model verilog gate primitives in ast (bd0d25c)
- refactor: use verilog ast for syntax module items (56c0466)
- refactor: mark legacy parser helpers deprecated (6fae97e)
- refactor: use ast operands in mips display helpers (1e4afd3)
- refactor: use ast operands in mips instruction validation (a36d553)
- refactor: remove verilog procedural other token fallback (85a8093)
- refactor: expose partial verilog statement expressions (db1d68c)
- refactor: classify verilog instances from ast (8208cd5)
- refactor: use procedural assignment ast references (e7771de)
- refactor: visit verilog procedural expressions in lint (c2ab9fa)
- refactor: model verilog local declaration expressions (3083d27)
- refactor: model verilog loop controls in ast (41ad395)
- refactor: model verilog block controls in ast (967f776)
- refactor: use verilog declaration initializer ast references (43c5510)
- refactor: expose verilog local declarations in ast (7364e4b)
- refactor: model verilog subroutines in ast (0f576ce)
- refactor: model mips label offsets in ast (8fc2459)
- refactor: parse mips data continuations in ast (d6964b7)
- refactor: expose mips macro headers in ast (0261df8)
- refactor: expose mips eqv directives in ast (2947244)
- refactor: expose mips macro arguments in ast (b038732)
- refactor: validate mips directives from ast operands (ce783a6)
- refactor: model verilog sensitivity lists in ast (18f822d)
- refactor: check sequential assignment style via ast (1e6ef74)
- refactor: check combinational assignment style via ast (22ae845)
- refactor: check verilog clock data via ast (12a8ffd)
- refactor: detect verilog testbench clocks from ast (77206f6)
- refactor: move verilog token ranges out of cst (158fcca)
- refactor: keep mips parser operand checks on ast (1d17fef)
- refactor: resolve mips display operands from ast (0062c57)
- refactor: use mips ast integer operands in validation (b129c4c)
- refactor: make mips parsed source types primary (d0f4cd4)
- refactor: expose mips parsed source API (b722c21)
- refactor: lex verilog parser with trivia (eab383c)
- refactor: lex verilog expressions without cst mode (0483189)
- refactor: split verilog statement sources from cst (9d0cfe6)
- refactor: lex verilog parser wrappers without cst (36b0799)
- refactor: tokenize verilog formatting without cst (cb26f18)
- refactor: remove cst parameters from verilog parser wrappers (0072255)
- refactor: build mips ast from parsed lines (9dab1a7)
- refactor: hide mips cst from ast surface (4d7a333)
- refactor: build verilog ast from parser source data (8af01ee)
- refactor: parse verilog modules from tokens (eb1645a)
- refactor: parse verilog preprocessor data from tokens (41d9834)
- refactor: hide verilog cst from ast surface (bd413f2)
- refactor: hide verilog cst from parse results (5876f84)
- refactor: collect verilog block ast from tokens (3a34017)
- refactor: remove unused verilog cst folding helpers (27c0dcc)
- refactor: expose verilog lexical diagnostics on ast (4c59c54)
- refactor: route verilog syntax diagnostics through ast tokens (a1ef473)
- refactor: derive verilog semantic model tokens from ast (5f77d14)
- refactor: build verilog semantic tokens from ast (5882774)
- refactor: fold verilog ranges from ast (6f904a7)
- refactor: remove unused verilog token navigation (d9bced1)
- refactor: place verilog case fixes from ast range (a131d5f)
- refactor: drive mips parser loop from ast (3478dc3)
- refactor: expose mips parse lines through ast (69419fd)
- refactor: build mips semantic tokens from ast (d5f2990)
- refactor: resolve mips macro references from ast (beb2022)
- refactor: parse mips macro headers from ast (e24b232)
- refactor: expand mips hover details from ast (5393885)
- refactor: resolve mips word ranges from ast (2c7d8b9)
- refactor: gate verilog completions with ast trivia (2453dfc)
- refactor: resolve verilog lsp ranges from semantic model (37f2223)
- refactor: drive mips completions from prefix ast (a02e6b6)
- refactor: summarize verilog workspace diagnostics from ast (2ab6a0c)
- refactor: read verilog nettype directives from ast (3cc754c)
- refactor: detect verilog explicit port types from model (0130784)
- refactor: detect verilog magic numbers from ast (ad48a0b)
- refactor: detect verilog synthesizable hints from ast (1622245)
- refactor: detect verilog declaration init hints from model (08870af)
- refactor: detect verilog display calls from ast (c5d8bbb)
- refactor: remove verilog semantic expression token fallback (46664c6)
- refactor: traverse verilog semantic references through ast items (b74b4bf)
- refactor: collect verilog local declarations from ast (c276f22)
- refactor: check verilog initializer widths from ast (6f695bb)
- refactor: derive verilog block scopes from ast (dd06c3a)
- refactor: collect verilog assignments from ast (e12781b)
- refactor: collect verilog width references from ast (2a97ec5)
- refactor: collect verilog procedural references from ast (5afaf42)
- refactor: drive verilog implicit net diagnostics from semantic model (b526e32)
- refactor: migrate mips checks to ast operands (77e0850)
- fix(manifest): sync disabled lint defaults (aaee1b7)
- perf(verilog): reuse ISim compilation in trace batches (9bc74d4)
- perf(test): reduce streaming output overhead (76afcf2)
- fix(verilog): fix false positives for keywords and macro uses (4020d92)
- perf(logisim): parse trace output in one pass (0140253)
- perf(test): batch ASM snapshot stats (7067d7d)
- perf(test): throttle continuous report rendering (db4f4b0)
- perf(trace): compare batch traces with bounded entries (017b6f9)
- perf(verilog): reuse AST blocks in diagnostics (db87093)
- perf(verilog): cache workspace diagnostic summaries (3a7ccb1)
- perf(language): cache repeated document feature results (8a22d84)
- perf(mips): reuse parse and semantic work across files (d422ad4)
- perf(verilog): cache workspace profile and reference indexes (6249eb7)
- perf: reduce extension startup and verilog indexing work (b30b1bc)
- update gitignore (b55bbc8)
- feat(verilog): add default case quick fix (181311e)
- refactor(verilog): reuse token helpers in semantic model (95f3073)
- refactor(verilog): share token boundary helpers (9108cb7)
- refactor(verilog): share assignment token parsing (8bf3d99)
- feat(verilog): recover expression ast errors (c014633)
- feat(verilog): show effective instance parameters (b21a114)
- feat(verilog): expand constant expression evaluation (d8135a9)
- feat(verilog): retain expression ASTs in model (622ce67)
- feat(verilog): add procedural statement AST (2979ac0)
- fix(verilog): reduce noisy workspace diagnostics (94064ee)
- feat(verilog): add workspace diagnostic lint coverage (3efd5a8)
- Add cross-file Verilog semantic graph (0f9d204)
- Add AST wire extraction code action (a3afd5f)
- Collect expression references with AST walker (d2ddcf4)
- Add AST select bounds diagnostics (90c189d)
- Propagate parameter overrides in width diagnostics (987b2a0)
- Add AST constant extraction code action (993a2fa)
- Add AST constant divisor diagnostics (443fed8)
- Use expression AST for assignment width diagnostics (926cd11)
- Add AST expression refactor actions (dbff3a6)
- Adapt expression AST to Verilog LSP features (692fe5e)
- Add Verilog expression AST parser (d9d58fd)
- feat: 更多的折叠和代码补全 (f2a18cd)
- revert some commits (15b14d4)
- Revert "Extract Verilog waveform helpers" (6bf28bd)
- Extract Verilog procedural validation (a9cbb2d)
- Extract Verilog instance validation (a6d199a)
- Extract Verilog continuous assignment validation (1b504fd)
- Extract Verilog expression validation (6263b7c)
- Extract Verilog declaration validation (ac539bb)
- Extract Verilog module header validation (3cbf1aa)
- Extract Verilog syntax parser utilities (444893b)
- Extract Verilog lint testbench rules (c6a171d)
- Extract Verilog lint always rules (6762aab)
- Extract Verilog lint magic number rules (e56dd91)
- Extract Verilog lint token utilities (f5a7527)
- Extract Verilog lint declaration rules (d6b745a)
- Extract Verilog lint instantiation rules (2c2fb06)
- Extract Verilog lint naming rules (7da0910)
- Extract Verilog waveform helpers (a5ec4c2)
- Extract course test stdin helpers (061ef35)
- Avoid blocking project wizard file writes (e6096f1)
- Avoid blocking toolchain file probes (f2989ab)
- Avoid blocking MARS setup file checks (b195156)
- Avoid blocking Verilog command file checks (429923e)
- Centralize async filesystem helpers (2dc39a5)
- Read ASM case metadata asynchronously (b1a7115)
- Avoid blocking trace output discovery (2c71ce9)
- Avoid blocking Hazard report file probes (42833ae)
- Avoid blocking ISE syntax file scans (2ea82e8)
- Guard async Verilog index rebuilds (531bff2)
- Make Verilog workspace indexing asynchronous (7d7948d)
- Make generator ASM snapshots asynchronous (506ed7e)
- Read Verilog registry scans asynchronously (b51a7af)
- Avoid blocking Verilog registry scans (70d8511)
- Polish trace messages and catch notes (06833d3)
- Decouple Verilog module registry consumers (b12f358)
- Extract P3 Logisim trace runner (97d1c8b)
- Extract Logisim case preparation (43079fa)
- Extract P3 Logisim trace setup utilities (33f962d)
- Extract continuous course trace runner (f4cbee6)
- Extract course test report rendering (64f89b0)
- Optimize server and reporting utilities (8bf2410)
- feat: 强化语法检查 (5ce61b0)
- doc: 修复README错误 (3c0b464)

## [0.4.0] - 2026-06-15

- fix: 精简暴露给用户的接口 (5336529)
- fix: P3 测试 现在按画布上的端口顺序识别输出 (8cf02e1)
- fix: P3 测试 现在按 <appear><circ-port ... x/y> 的端口外观顺序识别输出 (dc1b333)
- feat: p3测试对拍 (609d0de)
- 语法检查引入ise (5ead08d)
- feat: profile auto优化 (955cc6b)
- feat: profile auto优化 (8e9e5c6)

## [0.3.0] - 2026-06-12

- ignore AGENTS.md (1e73e23)
- feat: unify CO workflow management (854b031)
- feat: 优化代码高亮 (93fa869)
- feat: 优化代码高亮 (4a8df0f)
- feat: module实例化和参数折叠 (3429f1c)
- feat: module实例化和参数折叠 (3f142ba)
- update README (206ff90)

## [0.2.1] - 2026-06-11

- fix: support npm commands in Windows release script (ec2ded5)
- update vscodeignore (c458926)
- github workflow (cd6a935)
- 插件设置分组 (4c5499a)
- feat: p7 timer和中断强测 (1d6d8db)
- feat: p7 timer和中断强测 (46b0455)
- fix: add RI test intru to resources (5c41a92)
- fix: P7 interrupt (86bfc45)
- fix: exception handler (43790d1)

## [0.2.0] - 2026-06-11

- p7 Timer和中断强测

## [0.1.4]

- 侧边栏提供连线情况展示

## [0.1.3]

- 优化 README，提供 MARS 下载地址

## [0.1.2]

- 改插件 logo

## [0.1.1]

- 初始发布
