# Neovim 配置示例

存放 Neovim 参考配置文件。按功能组织：

- `base.lua` — 跨平台通用基础配置（行号、缩进、搜索、剪贴板等 `vim.opt` 选项）
- `keymaps.lua` — 通用键位映射
- `plugins.lua` — lazy.nvim 插件列表示例
- `lsp.lua` — 内置 LSP 客户端配置（lspconfig + mason 自动安装）

这些文件为起点参考，不直接作为生产配置使用。部署时根据实际需求选取片段到 `~/.config/nvim/`（Linux/macOS）或 `%LOCALAPPDATA%\nvim\`（Windows）。
