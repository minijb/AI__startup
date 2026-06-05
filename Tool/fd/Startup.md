# fd 安装

## 前置依赖

无需额外依赖。`fd` 为静态链接的独立二进制文件。

## 安装步骤

### Windows

三种包管理器均可安装：

```powershell
# Scoop（推荐，见 Environment.md）
scoop install fd

# Chocolatey
choco install fd

# Winget
winget install sharkdp.fd
```

也可以在 [GitHub Releases](https://github.com/sharkdp/fd/releases) 下载预编译的 `.zip` 包，解压后将 `fd.exe` 所在目录加入 `PATH`。

### Linux

包名因发行版而异，注意 Debian/Ubuntu 下二进制名为 `fdfind`：

```bash
# Ubuntu / Debian —— 注意：二进制名为 fdfind
sudo apt install fd-find
# 创建 fd 符号链接（推荐）
ln -s "$(which fdfind)" ~/.local/bin/fd

# Fedora / RHEL / AlmaLinux / Rocky Linux
sudo dnf install fd-find
# 或使用 Copr 仓库（更新更快）
dnf copr enable tkbcopr/fd
sudo dnf install fd

# Arch Linux
sudo pacman -S fd

# openSUSE
sudo zypper install fd

# Alpine
sudo apk add fd

# Void
sudo xbps-install -S fd
```

从 GitHub Releases 下载静态二进制（`*-x86_64-unknown-linux-musl.tar.gz`）也是跨发行版的通用选项。

### macOS

```bash
brew install fd
```

或通过 MacPorts：

```bash
sudo port install fd
```

## 安装后配置

### 忽略文件（`.fdignore`）

`fd` 支持 `.fdignore` 文件，语法与 `.gitignore` 一致，用于排除不需要的搜索结果：

| 层级 | 说明 |
|------|------|
| 项目级 `.fdignore` | 放置于项目根目录，仅对该目录树生效 |
| 全局忽略文件 | `~/.config/fd/ignore`（Linux/macOS）或 `%APPDATA%\fd\ignore`（Windows） |

示例 `~/.config/fd/ignore`：

```
.git/
*.bak
node_modules/
/mnt/external-drive
```

`fd` 也兼容 ripgrep 的 `.ignore` 文件。

### Shell 补全

安装完成后生成 Shell 补全文件：

```bash
# Bash
fd --gen-completions bash > ~/.local/share/bash-completion/completions/fd

# Zsh（确保 ~/.zfunc 在 fpath 中）
fd --gen-completions zsh > ~/.zfunc/_fd

# Fish
fd --gen-completions fish > ~/.config/fish/completions/fd.fish

# PowerShell
fd --gen-completions powershell >> $PROFILE
```

### fzf 集成

将 `fd` 设为 `fzf` 的默认文件搜索后端：

```bash
export FZF_DEFAULT_COMMAND='fd --type file --follow --hidden --exclude .git'
export FZF_CTRL_T_COMMAND="$FZF_DEFAULT_COMMAND"
```

### 常用环境变量

| 变量 | 用途 |
|------|------|
| `LS_COLORS` | 控制文件类型着色（通常由 `dircolors` 设置） |
| `NO_COLOR` | 设为任意值以禁用颜色输出 |

## 验证

```bash
fd --version
```

预期输出示例：

```
fd 10.4.2
```

确认查找功能正常：

```bash
fd --help              # 查阅完整选项列表
fd . ~                 # 递归列出 home 目录下所有文件（需要一定时间）
fd -e md               # 查找当前目录下所有 .md 文件
```

以上信息来自 [fd README](https://github.com/sharkdp/fd#installation)，于 2026-06-04 验证。
