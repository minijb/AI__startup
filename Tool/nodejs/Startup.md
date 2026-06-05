# Node.js 安装与配置

## 前置依赖

- 无

---

## Windows

### 方案一：fnm（推荐，快且轻量）

```powershell
# 通过 winget 安装 fnm
winget install Schniz.fnm

# 或通过 scoop 安装
scoop install fnm

# 安装最新 LTS 版本
fnm install --lts

# 设置默认版本
fnm default lts-latest
```

### 方案二：scoop 直接安装 nodejs

```powershell
# 安装 nodejs（自带 npm）
scoop install nodejs
```

### 方案三：winget 直接安装

```powershell
winget install OpenJS.NodeJS.LTS
```

### 方案四：官方安装程序

从 https://nodejs.org/en/download/ 下载 `.msi` 安装包，图形化安装。

---

## Linux

### 方案一：fnm（推荐）

```bash
# 安装 fnm（需要确保 ~/.local/bin 在 PATH 中）
curl -fsSL https://fnm.vercel.app/install | bash

# 或通过包管理器
# Arch: yay -S fnm-bin
# macOS: brew install fnm

# 安装最新 LTS
fnm install --lts
fnm default lts-latest
```

### 方案二：nvm

```bash
# 安装 nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# 安装最新 LTS
nvm install --lts
nvm alias default lts/*
```

### 方案三：系统包管理器

```bash
# Debian / Ubuntu
sudo apt install nodejs npm

# Fedora / RHEL
sudo dnf install nodejs npm

# Arch Linux
sudo pacman -S nodejs npm
```

> **注意**：系统包的 Node.js 版本通常较旧，生产环境推荐使用版本管理器。

---

## 安装后配置

### fnm PATH 配置

fnm 需要在 shell 配置文件中添加初始化脚本（`~/.bashrc`、`~/.zshrc` 等）：

```bash
# 安装时通常自动追加，手动添加：
eval "$(fnm env --use-on-cd)"
```

Windows（PowerShell）配置：

```powershell
# 在 PowerShell 配置文件中添加：
fnm env --use-on-cd | Out-String | Invoke-Expression
```

### npm 全局路径配置

```bash
# 创建全局目录（可选，避免权限问题）
mkdir -p ~/.npm-global

# 设置 npm 全局 prefix
npm config set prefix ~/.npm-global

# 将全局 bin 目录加入 PATH（追加到 ~/.bashrc 或 ~/.zshrc）
export PATH="$HOME/.npm-global/bin:$PATH"
```

### .npmrc 常用配置

```bash
# 设置镜像源（中国大陆用户推荐）
npm config set registry https://registry.npmmirror.com

# 或直接编辑 ~/.npmrc
echo "registry=https://registry.npmmirror.com" >> ~/.npmrc
```

---

## 验证安装

```bash
node --version
# 应输出版本号，如 v24.16.0

npm --version
# 应输出版本号，如 11.x.x
```
