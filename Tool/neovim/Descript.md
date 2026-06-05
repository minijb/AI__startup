# Neovim

Neovim 是 Vim 编辑器的一个激进重构分支，专注于可扩展性与可用性。它在保留 Vim 编辑模型与大部分插件兼容性的基础上，通过 Lua 作为一等配置语言、内置 LSP 客户端、Treesitter 语法引擎及丰富的 API 体系，实现了超越传统 Vim 的能力。

主要使用场景：代码编辑与 IDE 替代、终端多路复用、远程开发、基于 Lua 的编辑器自定义。

当前最新稳定版本：**v0.12.2**（2026-05）

## 核心特性

| 特性 | 说明 |
|------|------|
| 内置 LSP | 原生 Language Server Protocol 客户端，代码补全/诊断/跳转/重命名 |
| Treesitter | 语法高亮、代码折叠、增量选择基于精确语法树 |
| Lua 配置 | `init.lua` 替代 Vimscript，高性能、可编程 |
| API 支持 | 多语言 RPC API（C/C++/Go/Python/Lua/JS/…），可构建自定义 UI |
| 终端模拟器 | 内嵌可编程终端 |
| 异步任务 | 异步 Job 控制，不阻塞编辑 |
| 共享数据 | ShaDa（shared data）多实例共享寄存器/标记/历史 |
| XDG 兼容 | 遵循 XDG Base Directory 规范 |
| Vim 插件兼容 | 兼容绝大多数 Vim 插件 |

## 参考链接

- [官方网站](https://neovim.io/)
- [GitHub 仓库](https://github.com/neovim/neovim)
- [文档](https://neovim.io/doc/)
- [Releases 页面](https://github.com/neovim/neovim/releases)
- [Vim 迁移指南](https://neovim.io/doc/user/nvim.html#nvim-from-vim)
- [特性列表](https://neovim.io/doc/user/vim_diff.html#nvim-features)
- [Roadmap](https://neovim.io/roadmap/)
