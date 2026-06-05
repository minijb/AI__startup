# WezTerm 安装

## 前置依赖

- GPU 驱动：WezTerm 依赖 GPU 加速渲染，需确保系统已安装对应显卡驱动
- 字体：推荐安装 [Nerd Font](../nerd-font/) 以获得图标和特殊符号支持
- 包管理器：Windows 使用 [Scoop](../../Environment.md#windows) 或 winget，Linux 使用发行版自带包管理器

## 安装步骤

### Windows

通过 Scoop 安装（包管理器配置见 `Environment.md`）：

```powershell
scoop bucket add extras
scoop install wezterm
```

通过 winget 安装：

```powershell
winget install wez.wezterm
```

通过 Chocolatey 安装：

```powershell
choco install wezterm -y
```

手动安装：从 [GitHub Releases](https://github.com/wezterm/wezterm/releases) 下载 `setup.exe` 安装程序（需管理员权限，自动注册 PATH），或下载 ZIP 压缩包解压后直接运行 `wezterm.exe`（无需管理员权限）。

### Linux

#### Ubuntu / Debian

添加官方 APT 仓库后安装：

```bash
# 导入 GPG 密钥并添加仓库（参考 https://wezfurlong.org/wezterm/install/linux.html 获取最新仓库地址）
curl -fsSL https://apt.fury.io/wezterm/gpg.key | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/wezterm.gpg
echo "deb [signed-by=/etc/apt/trusted.gpg.d/wezterm.gpg] https://apt.fury.io/wezterm/ /" | sudo tee /etc/apt/sources.list.d/wezterm.list
sudo apt update
sudo apt install wezterm
```

也可下载预编译 `.deb` 包手动安装：

```bash
sudo apt install -y ./wezterm-<版本>.deb
```

#### Fedora

通过 Copr 仓库安装：

```bash
sudo dnf copr enable wezfurlong/wezterm-nightly
sudo dnf install wezterm
```

Fedora Atomic / Silverblue：

```bash
sudo rpm-ostree install wezterm
```

#### Arch Linux

从 Extra 仓库安装：

```bash
sudo pacman -S wezterm ttf-nerd-fonts-symbols-mono
```

#### openSUSE Tumbleweed

```bash
zypper install wezterm
```

#### Void Linux

```bash
sudo xbps-install -S wezterm nerd-fonts-ttf
```

#### Flatpak（通用）

```bash
flatpak install flathub org.wezfurlong.wezterm
flatpak run org.wezfurlong.wezterm
```

#### AppImage（通用）

从 [GitHub Releases](https://github.com/wezterm/wezterm/releases) 下载 AppImage 文件，添加执行权限后运行：

```bash
chmod +x WezTerm-<版本>.AppImage
./WezTerm-<版本>.AppImage
```

#### Linuxbrew

```bash
brew tap wezterm/wezterm-linuxbrew
brew install wezterm
```

## 安装后配置

- **Shell 集成**：WezTerm 支持通过 Shell 集成获取当前工作目录和命令状态，在 Shell 配置文件中添加 `eval "$(wezterm shell-completion --shell bash)"`（bash）或对应 Shell 的集成脚本
- **桌面快捷方式**：Windows 和 Linux（Flatpak / 包管理器安装）会自动创建桌面入口；AppImage 方式需手动创建 `.desktop` 文件
- **字体**：安装 [Nerd Font](../nerd-font/) 以获得完整的图标支持

## 验证

确认安装成功的命令：

```bash
wezterm --version
```
