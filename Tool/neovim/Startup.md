# Neovim 安装

## 前置依赖

Neovim 本身为静态链接的可执行文件，无需额外运行时依赖即可启动。但部分插件生态功能需要以下工具：

- [tree-sitter CLI](../Tool_lib.md) — Treesitter 语法解析器编译（`TSInstall` 等指令依赖）
- [Nerd Font](../Tool_lib.md) — 图标字体（插件图标/状态栏符号渲染需要）
- [gcc](../Tool_lib.md) — Treesitter parser 的 C 编译（Windows 下推荐 MSYS2 MinGW-w64 或 Scoop 安装）
- [unzip](../Tool_lib.md) — 部分 LSP server 自动安装脚本解压依赖
- [git](../Tool_lib.md) — 插件管理器（lazy.nvim / packer.nvim）及 LSP 安装需要

> 以上为插件生态的前置依赖。若仅使用 Neovim 核心编辑功能，上述均非必需。

## 安装步骤

### Windows

#### 方式一：Scoop（推荐）

包管理器配置见 [Environment.md](../../Environment.md)：

```powershell
scoop bucket add main
scoop install neovim
```

或多版本选择（如安装 nightly）：

```powershell
scoop bucket add versions
scoop install neovim-nightly
```

#### 方式二：Winget

```powershell
winget install Neovim.Neovim
```

#### 方式三：手动下载

从 [GitHub Releases](https://github.com/neovim/neovim/releases) 下载 `nvim-win64.zip`，解压后将 `nvim-win64\bin` 目录加入系统 `PATH`。

### Linux

各发行版包管理器直接安装：

```bash
# Debian / Ubuntu
sudo apt install neovim

# Fedora
sudo dnf install neovim

# Arch Linux
sudo pacman -S neovim

# openSUSE
sudo zypper install neovim

# Gentoo
sudo emerge app-editors/neovim

# Void Linux
sudo xbps-install neovim
```

> 部分发行版仓库版本较旧。如需最新稳定版，推荐使用 AppImage 或 [GitHub Releases](https://github.com/neovim/neovim/releases) 下载预编译包。

#### AppImage（通用，无需 root）

```bash
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.appimage
chmod +x nvim-linux-x86_64.appimage
sudo mv nvim-linux-x86_64.appimage /usr/local/bin/nvim
```

#### 源码编译

需要 CMake 和 C 编译器。详见 [BUILD.md](https://github.com/neovim/neovim/blob/master/BUILD.md)：

```bash
git clone https://github.com/neovim/neovim.git
cd neovim
make CMAKE_BUILD_TYPE=RelWithDebInfo
sudo make install
```

### macOS

```bash
brew install neovim
```

## 安装后配置

### PATH 检查

确保 `nvim` 所在目录在 `PATH` 中：

```bash
# Linux / macOS
which nvim        # 应输出 /usr/bin/nvim 或 /usr/local/bin/nvim

# Windows PowerShell
Get-Command nvim  # 应输出可执行路径
```

### 设为默认编辑器

在 Shell 配置文件中设置 `EDITOR` 和 `VISUAL` 环境变量：

```bash
# ~/.bashrc / ~/.zshrc / ~/.profile
export EDITOR='nvim'
export VISUAL='nvim'
```

PowerShell Profile（`$PROFILE`）中：

```powershell
$env:EDITOR = 'nvim'
$env:VISUAL = 'nvim'
```

### Shell 集成

Neovim 提供 `:terminal` 内嵌终端，无需额外 Shell 集成即可在编辑器内使用终端。如需在外部终端中获得更好的 Nvim 与 Shell 的交互（如 `<C-z>` 挂起/恢复），参考 `:help nvim-from-vim`。

### 创建配置目录

Neovim 不会自动创建配置目录，首次使用前需手动创建：

```bash
# Linux / macOS
mkdir -p ~/.config/nvim

# Windows (PowerShell)
mkdir $env:LOCALAPPDATA\nvim
```

## 验证

```bash
nvim --version
```

预期输出包含版本号、构建信息和特性列表：

```
NVIM v0.12.2
Build type: RelWithDebInfo
LuaJIT 2.1.1736786542
...
```

快速启动测试：

```bash
nvim --clean     # 无配置启动，验证核心功能正常
# 退出：<Esc> :q <Enter>
```

检查健康状态（安装插件后执行）：

```vim
:checkhealth
```
