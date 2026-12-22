# 开发、打包与发布指南

本文档面向维护者与 coding agent，记录本地构建、验证门禁、多平台 VSIX 打包与发布流程。架构索引见 [docs/INDEX.md](INDEX.md)。

## 文档体系约定

仓库文档按受众严格分层，互不混写：

- **用户文档层**（假定读者不了解代码实现）：
  - `README.md` — 面向插件用户的安装、界面认识、P0–P7 上手与 FAQ（同时作为 VS Code Marketplace 首页，仓库内链使用完整 GitHub URL）。
  - `guides/` — 面向用户的进阶专题指南（如 `guides/custom-instructions.md`），由 `.vscodeignore` 排除，不打入 VSIX。
  - `CHANGELOG.md` — 面向用户的版本变更记录。
- **工程与 Agent 文档层**（专供 coding agent 与维护者查阅）：
  - `AGENTS.md` — Agent 工作流与架构红线。
  - `docs/INDEX.md` — 顶层架构地图、子系统表、数据流与验证门禁。
  - `docs/modules/*.md` — 子系统源码索引（由 `scripts/check-index.mjs` 校验）。
  - `docs/*.md` — 跨模块工程契约与维护说明（如 `diagnostic-catalog.md`、`syntax-coverage-matrix.md`、`cpu-failure-workflow.md`、`semantic-colors.md`、`development.md`）。

## 本地开发与验证

从仓库根目录运行：

```powershell
npm ci
npm run compile
npm test
npm run check:generated
node scripts/check-index.mjs
npm run package:vsix
```

常用门禁脚本：

| 命令 | 作用 |
| --- | --- |
| `npm run sync:generated` / `npm run check:generated` | 同步或检查所有生成物（Profile、ISA、manifest 配置、语言定义、语法高亮、诊断目录、自定义指令 SDK、MARS Java 桥） |
| `node scripts/check-module-boundaries.mjs` | 校验 `mips-core` 等模块依赖边界 |
| `node scripts/check-index.mjs` | 校验 `docs/INDEX.md`、`docs/modules/*.md` 与源码 `@index` 注解一致性 |
| `npm run verify:phase6` | 独立 ISA/course vectors 与 255 个冻结用例 JSONL 汇编/执行门禁 |
| `npm run verify:internal-mars` | 验证普通 MARS 控制台与 P7 `syscall` 隔离 |

## 多平台 VSIX 打包

支持的 5 个本地桌面 target：`win32-x64`、`darwin-arm64`、`darwin-x64`、`linux-x64`、`linux-arm64`。每个平台包只携带对应平台的随包 Icarus 运行时。

- Windows 默认打包：`npm run package:vsix`（生成 `win32-x64`）。
- 指定平台打包（macOS / Linux 需在原生系统执行以保留可执行权限）：

```bash
node scripts/package-vsix.mjs --target <target> --out dist/<name>.vsix
```

## 五平台 CI 与 Extension Host Smoke 验证

`Extension platforms` workflow 在 PR、主分支提交和手动触发时验证五个平台的最终 VSIX：
1. 检查包内容与随包 Icarus 运行时；
2. 启动真实 VS Code 稳定版，验证扩展激活、LSP 保存诊断与修复、仿真命令以及固定 P4 课程用例的 Worker / 对拍报告。

本地解包 VSIX 后也可直接运行同一验收：

```bash
npm run verify:extension-host -- <解包后的 extension 目录>
# 无显示器的 Linux：
xvfb-run -a npm run verify:extension-host -- <解包后的 extension 目录>
```

VS Code 会自动下载到 `.vscode-test/`，测试工作区和日志保留在 `.vscode-test/extension-host-smoke/`；排查指定版本时可设置环境变量 `CO_VSCODE_VERSION`。

## 随包 Linux Icarus 构建

Linux 随包二进制由手动触发的 `Build bundled Linux Icarus` GitHub Actions workflow 在原生 `x64` / `arm64` Ubuntu 22.04 容器中构建（配方位于 `vendor/iverilog/build-linux.sh`，随 VSIX 分发）。下载 tar artifact 后将完整安装目录放入 `vendor/iverilog/<target>/` 并提交；日常发布直接复用仓库内固定产物，无需重新编译。

## 发布流程

发布前应确保主分支已推送且 `Extension platforms` 等 CI 全部通过，然后运行：

```powershell
npm run publish -- patch   # 可替换为 minor、major 或显式版本号
```

Release matrix 会对五个平台的最终 VSIX 解包执行 smoke 验证。随包 Icarus 的许可证、校验与源码说明分别维护在各平台的 `vendor/iverilog/<target>/THIRD_PARTY_NOTICES.md`。

发布 workflow 还会用 `git archive` 生成 `buaa-co-toolkit-<version>-source.tar.gz`（tag 仓库快照，包含 `vendor/iverilog/build-linux.sh`、UTF-8 manifest 补丁脚本与共享许可正文），把它加入 `SHA256SUMS` 后与 7 个 MSYS2 源包、`v13_0.tar.gz` 一起上传；Release notes 会自动追加固定版本的对应源码链接。发布前校验应得到 9 个源码 archive，且 `SHA256SUMS` 与附件名称、GitHub digest 一致。
