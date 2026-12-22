# BUAA CO Toolkit

面向北航计算机组成（CO）实验 **P0–P7** 的一站式 VS Code 插件。它将 **MIPS 汇编、Verilog、Logisim、内置波形查看、自动 CPU 对拍与流水线冲突分析** 整合到同一个编辑器中——少装工具、少配环境，打开项目就能写代码、跑仿真、查 Bug。

[在 VS Code Marketplace 安装](https://marketplace.visualstudio.com/items?itemName=stone926.buaa-co-toolkit) · [GitHub 仓库](https://github.com/stone926/BUAA-CO-Toolkit) · [离线 VSIX 下载](https://github.com/stone926/BUAA-CO-Toolkit/releases) · [更新日志](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/CHANGELOG.md)

## 你能用它做什么

- **开箱即用**：内置 MIPS 汇编/执行引擎、Icarus Verilog 仿真器、VCD 波形查看器和流水线冲突分析器。**P1、P2 和 P4–P7 无需安装 MARS、ISE、GTKWave 或 Java**。
- **写代码更顺手**：为 MIPS（`.asm` / `.s` / `.mips`）、Verilog（`.v` / `.vh`）和 Logisim（`.circ`）提供语法高亮、补全、悬浮提示、跨文件跳转、课程 Lint、保存自动检查与内置格式化。
- **一键仿真与看波形**：无需在 testbench 里手写 `$dumpfile`，直接查看四态波形、GRF 逐寄存器值、MIPS 指令反汇编，还能与 `$display` 写回日志联动。
- **自动对拍与快速排错**：P3–P7 支持一键持续随机测试或用自己的汇编批量对拍，出错自动停下并保留现场，支持对比写回记录、跳转差异指令、改完源码一键重跑或直接看波形。

**目录**：[快速上手](#快速上手) · [按实验阶段使用](#按实验阶段使用) · [内置实用工具](#内置实用工具) · [常用设置与生成文件](#常用设置与生成文件) · [常见问题与使用边界](#常见问题与使用边界) · [反馈与开发维护](#反馈与开发维护)

---

## 快速上手

如果你第一次安装本插件，按下面 4 步即可跑通第一个项目。

### 第 1 步：安装插件

1. 在 VS Code 左侧「扩展」面板搜索 **BUAA CO Toolkit** 并安装。
2. 如需离线安装，前往 [Releases 页面](https://github.com/stone926/BUAA-CO-Toolkit/releases) 下载对应系统的 `.vsix` 文件，然后在扩展面板右上角 `...` → **从 VSIX 安装…** 中选择它。

需要 **VS Code 1.101** 及以上版本，支持以下本地桌面环境：

| 系统与架构 | 支持情况 | 离线 VSIX 后缀 |
|---|---|---|
| Windows 10/11 x64 | 支持 | `win32-x64` |
| macOS 14+（Apple Silicon） | 支持 | `darwin-arm64` |
| macOS 14+（Intel） | 支持 | `darwin-x64` |
| Linux x64（Ubuntu 22.04 / 24.04 等 glibc 发行版） | 支持 | `linux-x64` |
| Linux ARM64（Ubuntu 22.04 / 24.04 等 glibc 发行版） | 支持 | `linux-arm64` |
| Windows ARM64、Linux ARM32、Alpine / musl | 不支持 | — |

> 注：WSL、Remote SSH 和 Dev Containers 的完整工作流尚未验收，建议在本地桌面版 VS Code 中使用。

### 第 2 步：认识插件界面

安装完成后，平时最常用的入口有 4 处：

1. **左侧活动栏的电路板图标（BUAA CO Toolkit）**：主控制面板，分为三块：
   - **项目**：显示当前项目、课程阶段（Profile）、工作区、工具链状态，以及 **项目向导** 入口。
   - **当前上下文**：显示你正在编辑的 `.asm` / `.v` / `.circ` 文件信息。
   - **操作**：根据当前文件类型与课程阶段，自动列出最常用的按钮；低频入口统一收在最底部的 **更多工具...**。
   - 编辑 Verilog 文件时，下方还会出现 **信号连线** 视图，光标移到任意信号上即可查看它的驱动与连接。
2. **编辑器右上角快捷图标**：打开源码文件后自动出现，不用切侧边栏就能一键运行、调试、看波形或启动持续测试。
3. **代码区右键菜单**：包含生成 Testbench、查看信号连线、检查语法、测试汇编、注入 ROM 等快捷命令。
4. **底部状态栏 `CO: ...`**：显示当前识别到的课程阶段与工具状态，点击可直接检查工具链。

### 第 3 步：打开项目并确认 Profile（课程阶段）

插件通过 **Profile（P0–P7）** 决定采用哪套课程规则、默认指令集和测试方式：

- **已有项目**：直接用 VS Code 打开你的实验文件夹，再打开里面的任意源码文件。插件通常会自动推断出当前属于哪个阶段；若未自动识别或需要手动指定，点击侧边栏的 **Profile** 行（或按 `Ctrl+Shift+P` / `Cmd+Shift+P` 运行 **`CO: 选择项目 Profile`**）选择 `P0`–`P7` 即可，选 `auto` 可恢复自动推断。
- **新建项目**：用 VS Code 打开一个空文件夹，点击侧边栏 **项目向导**（或命令面板运行 **`CO: 项目向导`**），按引导选择阶段与项目名，即可自动生成课程目录与模板文件。

> **多项目工作区提示**：如果你把 `p4/`、`p5/` 等多个实验放在同一个 VS Code 文件夹里，插件会按目录与模块依赖分别识别独立项目。手动选择 Profile 只作用于当前所在项目，不会影响同一工作区里的其它项目。

### 第 4 步：配置外部工具（仅 P0 / P3 需要）

绝大多数实验**开箱即用，无需配置任何外部路径**：

| 课程阶段 | 是否需要额外配置 | 需要设置的项 |
|---|---|---|
| **P1**（Verilog 入门） | 无需配置（使用内置 Icarus） | — |
| **P2**（MIPS 汇编） | 无需配置（使用内置 MIPS 引擎） | — |
| **P4–P7**（Verilog CPU 与冲突分析） | 无需配置（使用内置 Icarus / MIPS / 冲突分析器） | — |
| **P0 / P3**（Logisim 电路与测试） | 需要本机 Logisim JAR；若 `java` 不在 PATH 中则一并配置 Java 路径 | `co.toolchain.logisim`、`co.toolchain.java` |

在 VS Code 设置（`Ctrl+,` / `Cmd+,`）中搜索 `co.toolchain` 填入对应路径，然后点击侧边栏 **工具链** 行（或运行 **`CO: 检查工具链`**）即可确认当前阶段所需工具全部就绪。

> 外部工具路径属于本机配置，请写在「用户设置」中，不要把个人电脑的绝对路径提交到项目的 `.vscode/settings.json`。

---

## 按实验阶段使用

### P2 与 MIPS 汇编：编写、运行与单步调试

打开任意 `.asm`、`.s` 或 `.mips` 文件即可启用 MIPS 语法高亮、补全、悬浮文档、标签/符号跳转、重命名、格式化，以及伪指令、缺少退出 `syscall` 等课程提醒。

- **直接运行**：在侧边栏点击 **运行当前 ASM**，或点击编辑器右上角的 **终端图标**（在交互终端中运行，支持手动输入、`EOF` 和 `Ctrl+C`）。如需从文件重定向标准输入，点击侧边栏 **更多工具...** → **ASM 带标准输入运行**。
- **导出机器码**：点击编辑器右上角的 **导出图标** 或侧边栏 **ASM 导出文本段**，默认在同目录生成 `code.txt`（P7 内核段可在 **更多工具...** 中选择 **ASM 导出内核文本段**）。
- **单步调试（MARS 调试工作台）**：点击编辑器右上角的 **调试图标**、侧边栏 **MARS 调试工作台**，或命令面板运行 **`CO: 打开 MARS 调试工作台`**。
  1. 工作台顶部默认跟随当前 Profile，也可手动切换「普通 MARS」或 `P3`–`P7` 课程模式。
  2. 点击 **汇编** 后，即可在指令列表打断点、单步执行或连续运行，右侧实时查看寄存器、内存、符号表、控制台输出和 syscall 系统服务参考，也可导出 `text` / `ktext` / `data` / `kdata` 为 HexText。
  3. **模式差异提示**：普通 MARS 模式按 `$v0` 执行内置打印/输入等 syscall 服务，等待输入时可在控制台提交文本或 EOF；`P3`–`P6` 课程模式不调用普通 syscall；**`P7` 课程模式的 `syscall` 只产生 `ExcCode=8` 异常并跳转到 `0x4180` 交给内核处理**。工作台展示指令级架构状态，不模拟 Timer 周期与外部中断，不支持反向单步或手工修改机器状态。

### P1（Verilog 独立模块）：语法检查、仿真与看波形

打开 `.v` / `.vh` 文件后，即可获得语法高亮、模块/信号大纲、跨文件跳转、课程 Lint、隐式连线/位宽/端口连接检查与保存时内置 Icarus 语法检查。

1. **查看信号连线**：将光标放在任意信号名上（或右键 → **查看 Verilog 信号连线**），即可在侧边栏的 **信号连线** 视图中跳转该信号的驱动与使用位置。
2. **首次运行仿真**：在你的模块文件中点击编辑器右上角的 **运行按钮**（或侧边栏 **运行 Verilog 仿真**）。
   - 如果项目里还没有对应的 testbench，插件会自动在 `.co/tb/<模块名>_tb.v` 生成一份激励模板并打开（本次不启动仿真）。
   - 在模板中的「在此编写激励」位置填好输入后，再次点击运行（在模块文件或 testbench 中点都可以），`$monitor` / `$display` 输出会显示在「输出」面板，并保存到 `.co/out/<模块名>_tb.sim.out`。
   - 插件不会覆盖 `.co/tb/` 中已有的 testbench；你自己在项目中创建的 `*_tb.v`、`*_testbench.v`、`tb.v` 或 `testbench.v` 也会被直接识别并运行。
3. **查看波形**：点击编辑器右上角的 **波形按钮** 或侧边栏 **仿真并查看波形**，自动记录信号并在 VS Code 中打开波形。

### P0 与 P3（Logisim 电路）：打开、注入 ROM 与自动对拍

先确保已在设置中配置 `co.toolchain.logisim`（以及必要时的 `co.toolchain.java`），然后打开你的 `.circ` 文件：

- **常用操作**：侧边栏点击 **打开 Logisim 电路**（或编辑器右上角电路板图标）直接用 Logisim 启动当前电路；点击 **Logisim 注入 ROM** 选择一份 `.asm` 文件，即可自动汇编并注入电路。
- **辅助工具**：在侧边栏 **更多工具...** 中可使用 **生成 Logisim ROM 文件** 和 **Logisim 日志转 CSV**。
- **P3 自动对拍**：在 P3 项目中直接点击侧边栏 **启动持续测试**（或右上角火箭图标），插件会自动向你的 CPU 注入测试程序、施加一次复位并比对写回记录。要求电路使用课程标准的单个 32 位 ROM 与 trace 输出接口。

### P4–P7（Verilog CPU）：手动仿真、自动持续测试与失败排查

#### 1. 手动跑自己的 ASM 仿真 / 看波形

打开 CPU 的任意 Verilog 源码，点击编辑器右上角的 **运行按钮** 或 **波形按钮**，按弹窗选择一份 `.asm` 文件：
- 插件会自动汇编该程序并准备好机器码（`P6`/`P7` 的 `$readmemh` 已包含在模板中，`P4`/`P5` 沿用课程 CPU 内部 IM 读取 `code.txt` 的约定）。
- 如果尚未创建手动 testbench，插件会自动在 `.co/tb/` 生成带时钟、复位和存储器接线的 CPU 模板并直接运行仿真；如果你已有自建 testbench，则直接运行它。

#### 2. 自动持续测试（推荐日常验证）

点击侧边栏 **启动持续测试**（或编辑器右上角的 **火箭图标**；测试进行中该按钮会切换为 **停止持续测试**）：
- 插件自动按当前 Profile 的最强策略持续生成随机与定向测试点（P7 会覆盖 CP0、异常、外部中断与 Timer），并在后台并发运行对拍。
- 发现**首个常规测试点失败或出错**时自动停止，完整保留该用例的汇编、机器码、写回日志和复现信息，方便你立即排查。
- 如果你想重点测某几条指令，可在设置中填写 `co.test.instructions`（留空则覆盖该阶段全部课程指令）；想调整同时运行的测试数量，可调整 `co.test.concurrency`（默认 `4`，范围 `1–8`，设为 `1` 为串行）。
- 注意：课程 CPU 测试中的数据存储器从全零开始，非零 `.data` 初值会被拒绝，需用 `sw`/`sh`/`sb` 指令初始化。

#### 3. 用自己的汇编文件或目录批量测试 CPU

点击侧边栏 **测试用户汇编文件 / 目录**（或命令面板运行 **`CO: 测试用户汇编文件 / 目录`**），选择单个 `.asm`/`.s`/`.mips` 文件，或一个目录（按文件名顺序测试目录直属汇编文件）：
- 插件会自动执行对拍并接入与持续测试相同的失败报告与历史记录。
- 测试程序末尾需要包含标准停机自环及随后的延迟槽 `nop`（`P3`/`P4` 不启用延迟槽，`P5`–`P7` 按课程启用）。

#### 4. 测试失败后怎么排查（4 步闭环）

遇到失败时，不需要自己翻一堆临时文件，按页面上的引导操作即可：

1. **定位失败**：在持续测试报告或侧边栏 **测试历史 / 失败用例** 中点击 **定位失败**，查看首个差异的 PC、期望值与实际值（P7 定向检查会一并展示对应场景与范围说明）。
2. **对照证据**：
   - 点击 **定位差异指令**，直接跳到保存的测试汇编对应行。
   - 点击 **对比写回记录**，打开事件对照页——自动对齐参考与 CPU 的写回事件，忽略时间戳、格式差异和 `WARNING` 等非写回行，高亮首个差异并支持上/下差异跳转；点击任意 PC 可跳回汇编，需要时也可按真实行号打开原始日志。
3. **修改并一键复验**：修改并保存你的 CPU 源码，回到排查页点击 **重跑此用例**。插件会复用原测试程序与输入重新验证（新结果另存一条记录，保留原始失败现场）。
4. **看波形查内部信号**（P4–P7）：点击 **重跑并看波形**，自动用该用例的课程测试环境生成并打开 VCD 波形；波形标尺和 Trace 面板会叠加写回事件，点击即可跳到对应时刻。之后随时可以从测试历史重新打开保存的波形。

> 所有测试报告、写回对照、源码和波形默认在当前编辑器组以标签页打开，避免自动拆出过多分栏；若已经开了多个分栏，可在排查页点击 **合并编辑器组** 一键收拢。

---

## 内置实用工具

### 内置波形查看器（`.vcd`）

点击 **仿真并查看波形** 即可自动生成并打开波形，也可以在资源管理器中直接打开或右键任意仿真器生成的 `.vcd` 文件。

- **免配置全信号记录**：无需手写 `$dumpfile`，自动记录全部信号；像 GRF 这样不超过 64 字的小存储器会逐个寄存器记录，并在旁标注 `$sp`、`$ra` 等别名（IM/DM 等大存储器不记录，看 Trace 即可）。
- **直观波形与 Trace 联动**：
  - `0`/`1`/`x`/`z` 四态清晰区分（`x` 红色块、`z` 黄色中线，含未知位的总线显示 `X`）。
  - 游标处数值直接列在信号名旁；单击放置游标默认吸附附近跳变，按住 `Alt` 可取消吸附。
  - `D_ins`、`IR_E`、`i_inst_rdata` 等指令信号默认反汇编为 MIPS 指令，也支持切换十六进制、二进制、有符号/无符号十进制和 ASCII。
  - testbench 通过 `$display` 打印的 GRF/DM 写入会显示在 Trace 面板与标尺上，点击即可跳到对应时刻并选中寄存器行。
  - **双击信号名**直接跳转回对应的 Verilog 源码声明；添加的信号列表、分组、进制和视图状态会在重跑后自动保留。
- **常用操作与快捷键**（在波形页按 `F1` 可随时查看完整帮助）：

| 操作 | 快捷键 / 鼠标 |
|---|---|
| 添加信号 | 左侧信号树搜索后双击、`+` 按钮或拖入（支持整组添加模块/存储器） |
| 缩放 / 框选放大 | `Ctrl` + 滚轮 / 鼠标拖拽框选区间 |
| 左右平移 | `Shift` + 滚轮 / 鼠标中键拖拽 / 底部缩略条 |
| 跳到上一次 / 下一次跳变 | `←` / `→` |
| 按时钟周期步进 | `Shift` + `←` / `→` |
| 添加标记测量 Δt 与周期数 | `M`（适合核对 MDU busy、握手延迟） |
| 跳转到指定时间或周期 | `Ctrl+G`（macOS：`Cmd+G`） |
| 全选信号行 / 快捷键帮助 | `Ctrl+A`（macOS：`Cmd+A`） / `F1` |

### 流水线冲突分析（P5–P7）

在 P5–P7 项目的侧边栏点击 **分析流水线冲突**（或运行 **`CO: 分析流水线冲突`**），选择待分析文件即可，无需安装 Hazard-Calculator、Java 或 Python。

- **支持格式**：`.asm` / `.s` / `.mips`、逐行十六进制机器码、Logisim v2 raw 和 COE。
- **报告内容**：展示转发与阻塞覆盖率、转发有效率、课程参考分和各类别缺口，可按类型、有效性、指令、寄存器或 PC 筛选事件；历史报告保存在 `.co/hazard/`，可随时通过 **`CO: 打开冲突报告`** 重开。
- 默认最多模拟 `100000` 步（可在进度通知中取消）；P7 沿用 P6 覆盖表，周期数为课程参考流水线模型估算值，不代表你实际 CPU 的仿真周期。

### Verilog 格式化

在已保存的 `.v` / `.vh` 文件中运行命令面板 **格式化文档**，或选中代码运行 **格式化选定内容**（如有多个格式化插件，选择 **格式化文档的方式…** → **BUAA CO Toolkit**）。无需额外安装工具，缩进自动遵循编辑器的 `editor.tabSize` / `editor.insertSpaces`。

如需保存时自动格式化，在你的 VS Code `settings.json` 中加入：

```json
{
  "[verilog]": {
    "editor.defaultFormatter": "stone926.buaa-co-toolkit",
    "editor.formatOnSave": true
  }
}
```

对于需要保持手工对齐的真值表等片段，可用独占行注释临时关闭格式化：

```verilog
// co-format: off
assign y = sel ? a : b;
// co-format: on
```

### 自定义指令支持（课上 / 课下加指令）

需要为加指令练习或课上测试扩展新指令时，插件支持两种方式，并按当前 ASM 工作区的 `.co/custom-instructions/` 目录自动选择：

1. **推荐：JS/TS 自定义指令**（无需安装 Java、Node 或 `tsc`）
   - 运行命令 **`CO: 创建 JS/TS 自定义指令`** 生成示例脚本和本地类型提示。
   - 一份定义即可同时用于编辑器高亮/悬浮提示、内置运行、导出机器码和自动随机对拍。详细语法与示例见 [自定义指令指南](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/guides/custom-instructions.md)。
2. **兼容：魔改 MARS `.class` 指令**
   - 如果你已有课程魔改 MARS 和编译好的 `.class` 指令文件，把 `.class` 放入 `.co/custom-instructions/` 并在设置中指定 `co.toolchain.mars`（以及必要时的 `co.toolchain.java`），即可继续用于运行、导出和用户汇编测试。

---

## 常用设置与生成文件

### 常用设置

大多数项目保持默认即可，需要微调时在 VS Code 设置中搜索对应键名：

| 设置项 | 默认值 | 说明 |
|---|---|---|
| `co.project.profile` | `auto` | 工作区默认课程阶段（`auto` 或 `P0`–`P7`） |
| `co.project.overrides` | `{}` | 按子项目保存专属 `profile`、`topModule`、`testbench` 等（侧边栏选 Profile 时自动维护） |
| `co.test.instructions` | `""` | 自动测试重点覆盖的真实指令（逗号或空格分隔；留空为该阶段完整指令集） |
| `co.test.concurrency` | `4` | 持续测试并发上限（`1–8`；设为 `1` 为串行，资源紧张时可调低，下次测试生效） |
| `co.verilog.syntax.external.mode` | `onSave` | 内置 Icarus 语法检查触发时机：`onSave`（保存时）/ `commandOnly` / `off` |
| `co.verilog.projects` | `{}` | 多工程存在同名模块且自动推断不明确时，显式划分独立 Verilog 工程源集合 |
| `co.toolchain.logisim` / `co.toolchain.java` / `co.toolchain.mars` | `""` / `"java"` / `""` | 外部工具路径（分别用于 P0/P3 Logisim、Java、魔改 MARS） |
| `co.project.topModule` / `testbench` / `machineCode` / `simTime` | 按阶段默认 | 仅用于非标准工程的**手动仿真**高级覆盖；不影响自动测试 |

### `.co/` 目录说明与 `.gitignore` 建议

插件会在工作区根目录下创建 `.co/` 存放工作产物：

| 目录 | 存放内容 |
|---|---|
| `.co/tb/` | 插件为你生成的手动 testbench 模板（仅首次创建，之后由你编辑，插件永不覆盖） |
| `.co/cases/<caseId>/` | 测试用例现场（测试程序、机器码、写回日志与复现清单；工作区保留最新 10 个通过用例，以及全部失败/错误用例） |
| `.co/out/` | 手动仿真的日志输出与摘要 |
| `.co/wave/` | 「仿真并查看波形」生成的 `.vcd` 与配对 `.sim.out` |
| `.co/iverilog/`、`.co/logisim/`、`.co/hazard/` | 仿真缓存、电路临时文件与冲突分析报告 |
| `.co/custom-instructions/` | 工作区自定义指令脚本或 `.class`（按需创建） |

除 `.co/tb/`（和你需要版本管理的 `.co/custom-instructions/`）外，其余均为本地生成产物。建议在项目的 `.gitignore` 中添加：

```gitignore
.co/*
!.co/tb/
!.co/custom-instructions/
```

---

## 常见问题与使用边界

- **为什么侧边栏「操作」里没有出现仿真或测试按钮？**
  请先打开目标项目中的一个 `.v`、`.asm` 或 `.circ` 文件，并确认侧边栏 **项目 → Profile** 已正确识别或手动选定为对应阶段（如 P4–P7）。
- **同一个工作区放了 P4 和 P5，打开模块时报错“重复定义”怎么办？**
  插件默认会按目录和模块依赖自动区分独立工程；若目录结构较复杂，点击重复定义诊断上的**快速修复**（自动分析并配置独立工程），或在设置中手动配置 `co.verilog.projects` 即可。
- **为什么 P7 下 `syscall` 没有像 P2 那样打印输出？**
  按课程规范，P7 CPU 的 `syscall` 只触发 `ExcCode=8` 异常并跳转到 `0x4180` 由内核处理；只有普通 MARS 模式（例如 P2 运行或工作台切到普通 MARS 模式）才会按 `$v0` 执行打印/输入服务。
- **SystemVerilog（`.sv` / `.svh`）支持哪些功能？**
  目前仅提供语法高亮，不参与 Verilog LSP 检查、格式化或仿真。
- **插件是否支持 Xilinx IP、综合或生成 bitstream？**
  不支持。本插件聚焦课程日常编写、仿真与对拍；综合、实现、时序仿真和上板请在对应 Xilinx 工具中完成。
- **自动测试全部通过，就代表评测一定满分吗？**
  随机与定向测试能尽早暴露绝大多数问题，但“通过”不代表穷尽所有边界情况，最终成绩仍以课程评测环境为准。
- **Linux 内置 Icarus 的波形限制？**
  Linux 随包 Icarus 保留文本 trace、`$readmemh` 和标准 VCD，不提供 FST / LXT / LXT2 压缩波形。

---

## 反馈与开发维护

遇到 Bug、误报或希望补充新的课程场景，欢迎在 [GitHub Issues](https://github.com/stone926/BUAA-CO-Toolkit/issues) 提交反馈。

- 历史版本变更见 [CHANGELOG.md](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/CHANGELOG.md)。
- 如果你希望参与开发、从源码构建或打包 VSIX，请阅读 [开发、打包与发布指南](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/docs/development.md) 与 [项目架构索引](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/docs/INDEX.md)。

---

## 许可

本扩展自有代码采用 [MIT License](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/LICENSE)。该许可**不覆盖** `vendor/iverilog/` 下随包分发的 Icarus Verilog 运行时及其他第三方组件，它们保留各自的上游许可。完整声明见 [THIRD_PARTY_NOTICES.md](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/THIRD_PARTY_NOTICES.md)。

Icarus Verilog 13.0 的 GPL 覆盖部件按 GPLv3 再分发；上游还包含 LGPL-2.1-or-later 部件，仍按 LGPL-2.1-or-later 分发。许可正文随 VSIX 提供，位于 `vendor/iverilog/GPL-3.0.txt`、`vendor/iverilog/LGPL-2.1.txt` 及各平台的 `licenses/`。

当前版本 v1.6.4 的对应源码、校验和与仓库源码快照见 [v1.6.4 GitHub Release](https://github.com/stone926/BUAA-CO-Toolkit/releases/tag/v1.6.4)。其他版本请选择与扩展版本号相同的 Release。各平台第三方声明：[Windows x64](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/vendor/iverilog/win32-x64/THIRD_PARTY_NOTICES.md) · [macOS Apple Silicon](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/vendor/iverilog/darwin-arm64/THIRD_PARTY_NOTICES.md) · [macOS Intel](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/vendor/iverilog/darwin-x64/THIRD_PARTY_NOTICES.md) · [Linux x64](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/vendor/iverilog/linux-x64/THIRD_PARTY_NOTICES.md) · [Linux ARM64](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/vendor/iverilog/linux-arm64/THIRD_PARTY_NOTICES.md)。
