# Git 安装

## 前置依赖

无。Git 是独立工具，不依赖额外的运行时或库。

> 如需图形化工具，可参考 [Git GUI 客户端列表](https://git-scm.com/downloads/guis)。

## 安装步骤

### Windows

#### Scoop（推荐）

```powershell
scoop install git
```

#### Winget

```powershell
winget install Git.Git
```

#### 官方安装包

从 [git-scm.com/downloads](https://git-scm.com/downloads/) 下载 `.exe` 安装程序，按向导安装。

### Linux

#### Debian / Ubuntu

```bash
sudo apt update
sudo apt install git
```

#### Fedora

```bash
sudo dnf install git
```

#### Arch Linux

```bash
sudo pacman -S git
```

#### 从源码编译

```bash
# 安装编译依赖（以 Debian/Ubuntu 为例）
sudo apt install build-essential libssl-dev libcurl4-gnutls-dev libexpat1-dev gettext zlib1g-dev

# 下载源码
wget https://github.com/git/git/archive/refs/tags/v2.54.0.tar.gz
tar -xzf v2.54.0.tar.gz
cd git-2.54.0

# 编译并安装
make prefix=/usr/local all
sudo make prefix=/usr/local install
```

### macOS

```bash
brew install git
```

## 安装后配置

### 用户身份

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### SSH 密钥

```bash
# 生成 ED25519 密钥（推荐）
ssh-keygen -t ed25519 -C "your.email@example.com"

# 或使用 RSA（兼容旧系统）
ssh-keygen -t rsa -b 4096 -C "your.email@example.com"

# 启动 ssh-agent 并添加密钥
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# 将公钥添加到 GitHub / GitLab / Gitee
cat ~/.ssh/id_ed25519.pub
```

### 默认分支名

```bash
git config --global init.defaultBranch main
```

### 编辑器

```bash
# Visual Studio Code
git config --global core.editor "code --wait"

# Vim
git config --global core.editor vim

# Neovim
git config --global core.editor nvim

# Notepad++（Windows）
git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"
```

### 换行符处理

```bash
# Windows — 检出时转换为 CRLF，提交时转换为 LF
git config --global core.autocrlf true

# Linux / macOS — 提交时转换 CRLF 为 LF
git config --global core.autocrlf input
```

### 常用全局配置

```bash
# 颜色输出
git config --global color.ui auto

# 别名
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --decorate --all"

# 合并策略
git config --global pull.rebase true
git config --global merge.ff false
```

## 验证

```bash
git --version
```

预期输出示例：

```
git version 2.54.0.windows.1
```
