# Neovim 配置

## 配置文件位置

Neovim 遵循 XDG Base Directory 规范：

| 平台 | 配置目录 |
|------|----------|
| Linux | `~/.config/nvim/` |
| macOS | `~/.config/nvim/` |
| Windows | `%LOCALAPPDATA%\nvim\`（通常为 `C:\Users\<用户名>\AppData\Local\nvim\`） |

> 注意：Windows 使用 `%LOCALAPPDATA%` 而非 `%APPDATA%`，与 Vim 的 `%USERPROFILE%\_vimrc` / `%USERPROFILE%\vimfiles\` 不同。详见 `:help base-directories`。

## 目录结构

```
~/.config/nvim/
├── init.lua          # 入口配置文件（Lua）
├── lua/              # Lua 模块目录
│   ├── plugins/      # 插件配置
│   ├── settings/     # 编辑器全局设置
│   └── keymaps/      # 键位映射
├── after/            # 延迟加载的覆盖配置
│   └── ftplugin/     # 按文件类型覆盖
├── plugin/           # 自动加载脚本（Vimscript/Lua）
├── ftplugin/         # 文件类型插件
└── spell/            # 拼写检查字典
```

## 关键文件

### `init.lua`

配置入口文件。Neovim 启动时优先加载 `init.lua`，若不存在则回退到 `init.vim`（Vimscript）。

典型内容结构：

```lua
-- 基本设置
vim.opt.number = true
vim.opt.mouse = 'a'

-- 插件管理器
require('lazy').setup('plugins')

-- 键位映射
vim.keymap.set('n', '<leader>w', '<cmd>w<cr>')
```

### `lua/` 目录

存放可复用的 Lua 模块。通过 `require()` 加载。推荐将插件配置、全局设置、键位映射拆分为独立模块：

- `lua/plugins/init.lua` — 插件列表与配置
- `lua/settings/options.lua` — `vim.opt` 选项
- `lua/keymaps/init.lua` — 键位映射

### `after/` 目录

`after/` 下的文件在标准运行时路径加载**之后**加载，用于覆盖默认设置或插件配置。结构镜像标准运行时路径：

```
after/
├── ftplugin/     # 覆盖文件类型插件
├── syntax/       # 覆盖语法高亮
└── colors/       # 覆盖配色方案
```

## 插件管理器

Neovim 插件生态依赖插件管理器，主流选择：

### lazy.nvim（推荐）

特性：懒加载、模块化管理、内置性能分析、简洁的声明式语法。

安装片段（放入 `init.lua`）：

```lua
local lazypath = vim.fn.stdpath('data') .. '/lazy/lazy.nvim'
if not vim.loop.fs_stat(lazypath) then
  vim.fn.system({
    'git',
    'clone',
    '--filter=blob:none',
    'https://github.com/folke/lazy.nvim.git',
    '--branch=stable',
    lazypath,
  })
end
vim.opt.rtp:prepend(lazypath)

require('lazy').setup('plugins')
```

### packer.nvim

特性：声明式配置、懒加载、`packer compile` 预编译提速。

> packer.nvim 已进入维护模式，新项目建议使用 lazy.nvim。

### vim-plug

特性：极简、单文件、Vim/Neovim 兼容。

> 不如 lazy.nvim/packer.nvim 功能丰富，但简单可靠，适合保守配置。

## 配置示例

`config/` 目录中存放示例配置文件，供参考和改编。
