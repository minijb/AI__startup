# Nerd Fonts 安装

## 前置依赖

无。Nerd Fonts 是纯字体文件（`.ttf` / `.otf`），不需要任何运行时依赖。

## 安装步骤

### Windows

#### 方式一：Scoop（推荐）

```powershell
scoop bucket add nerd-fonts
scoop install Hack-NF
```

> 将 `Hack-NF` 替换为其他字体名，如 `FiraCode-NF`、`JetBrainsMono-NF`、`CaskaydiaCove-NF` 等。
> 完整列表：`scoop search nerd-fonts`

#### 方式二：Chocolatey

```powershell
choco install nerd-fonts-hack
```

#### 方式三：oh-my-posh 内置安装

```powershell
oh-my-posh font install Hack
```

#### 方式四：手动下载安装

1. 从 [Release 页面](https://github.com/ryanoasis/nerd-fonts/releases) 或 [字体下载页](https://www.nerdfonts.com/font-downloads) 下载 `.zip` 或 `.tar.xz` 压缩包
2. 解压后，**全选所有 `.ttf` 文件 → 右键 → "为所有用户安装"**（或双击字体文件 → 点击"安装"）

### Linux

#### 方式一：手动下载安装（推荐）

```bash
# 以 JetBrainsMono 为例
mkdir -p ~/.local/share/fonts
cd /tmp
curl -OL https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.tar.xz
tar -xf JetBrainsMono.tar.xz -C ~/.local/share/fonts/
fc-cache -fv
```

#### 方式二：Arch Linux

```bash
sudo pacman -S ttf-hack-nerd
```

> 其他字体名如：`ttf-firacode-nerd`、`ttf-jetbrains-mono-nerd`、`ttf-meslo-nerd` 等。
> 查阅：https://archlinux.org/groups/any/nerd-fonts/

#### 方式三：Debian / Ubuntu

```bash
# 部分字体在官方仓库中（名称可能带 version 后缀）
sudo apt install fonts-hack-nerd
```

> 若无对应包，建议使用手动下载方式。

### macOS

```bash
brew install font-hack-nerd-font
```

> 其他字体名如：`font-firacode-nerd-font`、`font-jetbrains-mono-nerd-font` 等。

## 安装后配置

安装字体后，需要在终端模拟器中切换为新字体。

### Windows Terminal

1. 打开 **设置** (`Ctrl+,`)
2. 点击左侧 **"配置文件"** → 选择目标配置（如 PowerShell、Ubuntu）
3. 点击 **"外观"** → **"字体"**，输入字体名称

推荐字体名示例：

| 源字体 | Nerd Font 名称 |
|--------|---------------|
| Hack | `Hack Nerd Font` |
| Fira Code | `FiraCode Nerd Font` |
| JetBrains Mono | `JetBrainsMono Nerd Font` |
| Cascadia Code | `CaskaydiaCove Nerd Font` |
| Meslo | `MesloLGS Nerd Font` |

### Alacritty

编辑 `~/.config/alacritty/alacritty.toml`（或 `.yml`）：

```toml
[font]
size = 13

[font.normal]
family = "Hack Nerd Font"
```

### WezTerm

编辑 `~/.wezterm.lua`（或 `%USERPROFILE%\.wezterm.lua`）：

```lua
return {
  font = wezterm.font "Hack Nerd Font",
  font_size = 13,
}
```

## 验证

### Linux

检查字体是否被系统识别：

```bash
fc-list | grep -i "nerd"
```

预期输出示例：

```
/usr/share/fonts/TTF/HackNerdFont-Regular.ttf: Hack Nerd Font:style=Regular
/home/user/.local/share/fonts/JetBrainsMonoNerdFont-Regular.ttf: JetBrainsMono Nerd Font:style=Regular
```

### Windows & 通用

在终端模拟器的字体设置下拉列表中，搜索 `Nerd Font` 或具体字体名称。如果能找到并选中，即表示安装成功。

快速功能验证：在终端中执行以下命令，查看图标是否正常显示：

```bash
echo -e "\uf09b  \ue795  \uf31c  \uf17c  \ufc12"
```

预期显示：GitHub 图标、文件夹图标、Docker 图标、Python 图标等（取决于终端和 Shell 支持）。
