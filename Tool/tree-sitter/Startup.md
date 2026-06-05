# tree-sitter CLI 安装

## 前置依赖

- [Node.js + npm](../Tool_lib.md)（必需）— `generate` 命令依赖 Node.js 来执行 `grammar.js`，Node.js 运行时必须在 PATH 中
- C/C++ 编译器（`gcc`/`clang`/MSVC）— `test` 和 `parse` 命令需要编译生成的 C 解析器
- [Rust / Cargo](../Tool_lib.md)（可选）— 若通过 cargo 安装 CLI 本体，需 Rust 工具链

## 安装步骤

### Windows

通过 npm 安装（推荐）：

```powershell
npm install -g tree-sitter-cli
```

通过 Scoop 安装：

```powershell
scoop install tree-sitter
```

通过 Cargo 安装（需预先安装 Rust）：

```powershell
cargo install tree-sitter-cli
```

或从 [GitHub Releases](https://github.com/tree-sitter/tree-sitter/releases/latest) 下载预编译二进制（选择 `tree-sitter-windows-x64.zip`），解压后将 `tree-sitter.exe` 放入 PATH 中的目录。

### Linux

通过 npm 安装（推荐）：

```bash
npm install -g tree-sitter-cli
```

通过 Cargo 安装：

```bash
cargo install tree-sitter-cli
```

通过 `cargo-binstall` 快速安装（免编译）：

```bash
cargo binstall tree-sitter-cli
```

> 部分发行版仓库提供 `tree-sitter-cli` 包，但版本可能较旧，推荐使用 npm 或 cargo 安装以获取最新版本。

### macOS

```bash
brew install tree-sitter
```

或通过 npm / cargo（同 Linux）。

## 安装后配置

tree-sitter CLI 本身没有全局配置文件。语法项目通过目录中的 `grammar.js`、`src/` 和 `test/` 等文件定义。

典型工作流：

```bash
# 创建新的 tree-sitter 语法项目
tree-sitter generate     # 从 grammar.js 生成解析器 C 源码
tree-sitter test         # 运行 test/corpus/ 中的测试用例
tree-sitter parse <file> # 解析文件并打印语法树
```

## 验证

确认安装成功：

```bash
tree-sitter --version
# 或
npx tree-sitter --version
```

预期输出示例（版本号以实际安装为准）：

```
tree-sitter-cli 0.26.9
```
