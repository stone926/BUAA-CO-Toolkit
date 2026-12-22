# 使用 JS/TS 定义课程自定义指令

> 返回 [BUAA CO Toolkit 使用说明](../README.md)

插件可以用同一份 JavaScript / TypeScript 定义完成**编辑器高亮与悬浮提示、内置汇编、参考执行和随机对拍**，无需编译 `.class`。脚本直接使用 VS Code 自带的 Node 运行时（需 VS Code **1.101** 及以上），无需另装 Node、npm 包或 `tsc`。若运行时缺少原生模块或类型擦除能力，插件会提示更新 VS Code。

## 创建与加载

打开 CPU 工作区，按 `Ctrl+Shift+P`（macOS：`Cmd+Shift+P`）运行 **`CO: 创建 JS/TS 自定义指令`**，按提示选择语言和助记符。命令会自动创建示例文件、`co-instructions.d.ts` 和供编辑器类型检查的 `tsconfig.json`，并打开源码（辅助文件不参与指令执行）。

```text
.co/custom-instructions/
  addei.ts                 # 入口：default 导出一个定义或定义数组
  another.js               # 另一个入口
  helpers/
    arithmetic.ts          # 被入口静态 import 的辅助模块
  co-instructions.d.ts     # @buaa-co/instructions 的本地类型声明
  tsconfig.json
```

- 目录直属的 `.js` / `.ts` 文件都是入口（`.d.ts` 除外）。辅助模块请放在子目录，避免被当作独立入口加载。
- 使用 ESM 的 `export default`，可以导出单个指令，也可以导出指令数组。
- 运行时仅支持导入 `@buaa-co/instructions` 和目录内带明确扩展名的静态相对路径（例如 `import { helper } from './helpers/arithmetic.ts'`）；不解析 npm 包、绝对路径、目录外文件、动态 `import()` 或 CommonJS `require()`。路径统一使用 `/`，支持工作区路径中的空格和中文。
- TypeScript 使用原生类型擦除：可正常写 `interface`、`type`、类型注解和 `import type`；需要代码转换的 `enum`、运行时 `namespace`、构造参数属性等语法请改写为标准 JS 写法，无需额外构建步骤。

## 一个完整的 `addei` 示例

下面按课程练习定义 `addei`：将 16 位立即数高位补 1，与寄存器做有符号加法；溢出时写入扩展后的立即数。`addSigned32` 返回 `{ result, overflow }`。

```ts
import { defineInstruction, bits } from '@buaa-co/instructions';

export default defineInstruction({
  apiVersion: 1,
  mnemonic: 'addei',
  modes: ['mars', 'P3', 'P4', 'P5', 'P6', 'P7'],
  encoding: '110011 rs:5 rt:5 immediate:16',
  operands: [
    { kind: 'register', field: 'rt' },
    { kind: 'register', field: 'rs' },
    { kind: 'immediate', field: 'immediate' }
  ],
  access: { reads: ['rs'], writes: ['rt'] },
  generation: {},
  timing: {
    hazardClass: 'cal_ri',
    reads: [{ field: 'rs', role: 'rs', useStage: 'E' }],
    readyStage: 'M'
  },
  execute(cpu, fields) {
    const extended = bits.oneExtend(fields.immediate, 16);
    const sum = bits.addSigned32(cpu.readGpr(fields.rs), extended);
    return {
      gprWrites: [{
        register: fields.rt,
        value: sum.overflow ? extended : sum.result
      }]
    };
  }
});
```

保存为 `.co/custom-instructions/addei.ts` 后，即可在汇编中写 `addei $3, $1, 2`。在设置 `co.test.instructions` 中加入 `addei` 可让持续测试重点覆盖它；设置留空时，带 `generation` 配方且支持当前模式的自定义指令会自动加入默认随机指令集。

## 编码、操作数与 SDK

| 属性 | 含义 |
| --- | --- |
| `apiVersion` | 当前固定为 `1`。 |
| `mnemonic` / `aliases` | 小写助记符与可选别名；别名共享同一编码和语义。 |
| `modes` | 生效模式：普通 MARS 为 `mars`，课程为 `P3` 至 `P7`。 |
| `encoding` | 从最高位到最低位排列的固定位串与 `字段名:宽度`，总计 32 位。 |
| `operands` | 汇编书写顺序；每个可变编码字段都必须由一个操作数提供。 |
| `access` | 读写元数据；实际提交效果仍由 `execute` 返回值决定。 |
| `controlFlow` | 指令可能转移控制流时设为 `true`。 |
| `override` | 显式允许覆盖已有原生名称或编码；不会消除两个自定义定义之间的歧义。 |

在汇编文件中将鼠标悬停在指令助记符上，即可查看该指令的编码表（按定义分段从高位到低位列出位号、固定位串/字段名及位宽）。

- **操作数类型**：
  - 寄存器：`{ kind: 'register', field: 'rd' }`，对应字段必须为 5 位。
  - 立即数：`{ kind: 'immediate', field: 'immediate', signed: true }`。
  - 访存：`{ kind: 'memory', baseField: 'rs', offsetField: 'immediate', signed: true }`，汇编形式为 `offset($base)`，偏移默认有符号。
- **有符号与无符号字段**：`execute` 收到的是**解码后的原始无符号字段**（例如 16 位 `-1` 为 `65535`）。`signed` 仅约束汇编输入，不会自动完成符号扩展；请调用 `bits.signExtend(value, width)`。随机配方中的原始 `65535` 会按有符号操作数输出为 `-1`。
- **重定位**：可选 `relocation: 'branch'` 会将标签或符号表达式的目标字节地址换算为 `(目标 - PC - 4) / 4`，纯数字或常量表达式保持原始有符号位移以兼容 MARS 语法（因此 `bonall $1, $2, 1` 与跳到隔一条指令的标签编码相同）。`'jump'` 的数字仍为字节地址，并检查对齐与同一 256 MiB 区域。题目特有的倍数位移（如 `blztal`）可保留普通 `immediate`，在回调和随机配方中单独描述缩放。
- **位运算辅助函数**：SDK 导出 `defineInstruction`、`bits`，以及可直接命名导入的 `u32`、`s32`、`zeroExtend`、`signExtend`、`oneExtend`、`addSigned32`、`subtractSigned32`。JavaScript 的 `Number` 不是 32 位整数，做 32 位运算时请显式归一化，带溢出判断的加减请使用 SDK 函数。
- **读写元数据**：`access.reads` / `writes` 可列操作数字段、`'$31'`、`'hi'`、`'lo'`；由数据决定目的寄存器时写 `'dynamic'`。访存可声明 `memory: 'load' | 'store'` 与 `width: 1 | 2 | 4`。这些元数据不能代替实际的读写调用与返回效果。

## 读取状态并返回效果

`execute` 回调只读取上下文并同步返回效果对象，不要直接修改传入对象。

| 上下文 | 含义 |
| --- | --- |
| `cpu.pc` / `delaySlot` | 当前指令地址、是否位于延迟槽。 |
| `cpu.linkAddress` | 当前模式的链接地址；P3/P4 为 `PC+4`，P5–P7 为 `PC+8`。 |
| `readGpr(n)` | 读取 0–31 号 GPR，返回无符号 32 位值。 |
| `readHi()` / `readLo()` | 读取 HI/LO；未定义状态会按执行策略报告。 |
| `load(address, width, signed?, addressOverflow?)` | 通过内存总线读取，宽度为 1、2 或 4 字节。 |

| 返回属性 | 示例与约束 |
| --- | --- |
| `gprWrites` | `[{ register: fields.rt, value }]`；允许条件写或动态目的寄存器，`$0` 保持为零。 |
| `hiLoWrites` | `[{ register: 'hi', value }]` 或 `'lo'`。 |
| `store` | `{ address, width: 4, value, addressOverflow? }`。 |
| `control` | `{ target, taken, annulDelaySlot? }`；必须声明 `controlFlow: true`。 |
| `trap` | `{ name: 'ov', message?: '...' }` 等受支持的架构异常。 |

- **访存与异常原子性**：每条指令至多进行一次架构访存（调用一次 `load` 或返回一次 `store`）。总线统一负责地址、对齐、权限和 P7 设备检查；发生访存异常或显式 `trap` 时，不会提交该指令的部分寄存器、HI/LO 或存储效果。写目的不可重复，回调不可返回 `Promise`。
- **转移与延迟槽**：分支必须同时返回 `target` 和 `taken`，链接写入按题目条件放入 `gprWrites`。P5–P7 普通转移执行延迟槽；`annulDelaySlot: true` 仅在**未跳转且当前模式有延迟槽**时清空延迟槽。P3/P4 无延迟槽。如需题目特有的 `PC+4` 写回，请直接使用 `cpu.pc + 4`。
- **P7 说明**：P7 继续保留精确异常、CP0、外部中断、Timer/MMIO 总线与异常返回流程；自定义指令不会关闭 P7 的异常/中断/外设定向测试。P3–P6 不会因声明 `trap` 而自动拥有 P7 异常硬件。

## 让指令参与随机测试

省略 `generation` 时，该指令仍可用于汇编、运行和用户 ASM 测试，但不会加入自动随机测试集合。普通运算或标准访存指令通常写 `generation: {}` 即可开始。

| 配方项 | 实际作用 |
| --- | --- |
| `weight` | 随机抽取权重，整数 `1–1000`。 |
| `fields.<字段>.min/max/values` | 编码字段取值限制；对寄存器字段限制的是寄存器编号。 |
| `fields.<寄存器字段>.address` | 选择当前保存合法课程 DM 地址的 GPR，可设 `alignment`、`width`（`1`/`2`/`4`）。 |
| `cases` | 若干 `{ registerValues: { 字段: 值 } }`；生成器先用正常前导指令构造指定寄存器值。 |
| `control` | 指定控制目标字段、`branch`/`jump`/`absolute` 编码方式及可选的额外位移缩放。 |

标准 `memory` 操作数会自动依据当前寄存器和 DM 状态挑选安全地址；动态目的寄存器、条件写、条件链接均直接依据你的 `execute` 返回值计算。

下面是 `blztal` 的控制流配方示例（其立即数保留原始倍数位移语法）：

```ts
generation: {
  control: {
    targetField: 'immediate',
    relocation: 'branch',
    shiftBy: { field: 'rt', mask: 3 }
  },
  cases: [
    { registerValues: { rs: -1, rt: 0 } },
    { registerValues: { rs: 1, rt: 1 } }
  ]
}
```

`shiftBy` 表示额外乘以 `2 ** (GPR[字段] & mask)`。生成器会自动选择可精确编码的前向汇合目标，并遵守课程代码区容量、P7 的 `0x4180` 边界与标准停机尾约束。

### 冒险时机（`timing`）

`timing.hazardClass` 使用课程 AT 类别（如 `cal_rr`、`cal_ri`、`load`、`store`、`br_r1`、`br_r2`）。`reads` 逐项声明 `{ field, role: 'rs' | 'rt', useStage: 'D' | 'E' | 'M' | 'W' }`；`readyStage` 声明结果可供转发的阶段（常见 ALU 为 `M`、load 为 `W`、链接为 `E`）。

提供 `timing` 后，自动测试会混合普通指令与自定义指令构造转发/阻塞间隔，并校验替换旧源值是否真正改变架构效果。附加元数据 `latency` 与 `initiationInterval` 仅作记录，不代表模拟自定义多周期部件。

### 覆盖原生指令（`override: true`）的限制

`override: true` 允许有意覆写已有指令名或编码，适合用户 ASM 对拍。自动随机测试仍依赖基础指令来生成前导、GPR 检查、停机尾与 P7 异常处理程序；若这些基础指令被覆盖，生成器会直接提示冲突并停止，建议改用「测试用户汇编文件 / 目录」进行验证。

## 纯函数要求、快照与重放

- `execute` 必须是**纯函数**，输出仅依赖 `cpu` 上下文和 `fields`。不要使用模块级可变状态、计数器、缓存、时间或随机数（`Date` 不可用，`Math.random()` 会报错）。生成器可能多次试探调用 `execute`，调用次数不等于 CPU 实际执行次数。
- 脚本运行在独立 Worker 中（支持超时与取消，但并非恶意代码沙箱，请只运行可信脚本）。
- 每次启动测试时，插件会固定保存入口脚本及其相对依赖快照到用例的 `source/custom-instructions.json`（上限：128 个文件、单文件 256 KiB、源码合计 2 MiB）。在测试历史中**重跑此用例**时，始终使用当时保存的快照；修改脚本后请启动新测试。脚本语法或执行错误会被标记为工具/参考错误，不会误判为 CPU 功能失败。

## 与魔改 MARS `.class` 共存及参考示例

编辑器、终端、机器码导出和用户汇编测试共用工作区的 `.co/custom-instructions/` 目录：
- 目录直属存在 JS/TS 定义时，优先使用内置引擎。
- 仅存在 `.class` 文件时，自动使用设置 `co.toolchain.mars` 指定的魔改 MARS（配合 `co.toolchain.java`）。
- 终端运行遇到当前 Profile 下声明的课程专用脚本指令时，会按课程语义执行并打印写回记录。MARS 调试工作台同样支持 JS/TS 定义；流水线冲突分析使用内置课程指令时序模型。

仓库中附带了 23 个历年课程加指令的 JS/TS 参考示例，见 [课程自定义指令示例](https://github.com/stone926/BUAA-CO-Toolkit/blob/main/src/test/fixtures/customInstructions/README.md)。将单个示例的 `instruction.ts` 复制到你的工作区 `.co/custom-instructions/` 后，再运行一次 **`CO: 创建 JS/TS 自定义指令`**（或保留生成的类型声明文件）即可使用。注意：相同助记符或冲突编码的练习（如 `addei` / `lhogez`、`bonall` / `lwer`）请勿同时放在目录中。
