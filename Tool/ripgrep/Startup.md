# ripgrep 安装

## 前置依赖

无需额外依赖。ripgrep 为静态链接的独立二进制文件。

## 安装步骤

### Windows

三种包管理器均可安装：

```powershell
# Scoop（推荐，见 Environment.md）
scoop install ripgrep

# Chocolatey
choco install ripgrep

# Winget
winget install BurntSushi.ripgrep.MSVC
```

也可以在 [GitHub Releases](https://github.com/BurntSushi/ripgrep/releases) 下载预编译的 `.zip` 包，解压后将 `rg.exe` 所在目录加入 `PATH`。

### Linux

各发行版包名均为 `ripgrep`：

```bash
# Ubuntu / Debian
sudo apt install ripgrep

# Fedora / RHEL
sudo dnf install ripgrep

# Arch Linux
sudo pacman -S ripgrep

# openSUSE
sudo zypper install ripgrep
```

如需最新版本，可从 [GitHub Releases](https://github.com/BurntSushi/ripgrep/releases) 下载 `x86_64-unknown-linux-musl` 静态二进制，放置到 `~/.local/bin/`。

### macOS

```bash
brew install ripgrep
```

或通过 MacPorts：

```bash
sudo port install ripgrep
```

## 安装后配置

### 配置文件

ripgrep 通过 **单个配置文件** 设置默认选项。配置文件不会自动识别，需通过环境变量指定路径：

| 平台 | 环境变量 | 建议路径 |
|------|----------|----------|
| Linux | `RIPGREP_CONFIG_PATH` | `~/.config/ripgrep/config` 或 `~/.ripgreprc` |
| Windows | `RIPGREP_CONFIG_PATH` | `%APPDATA%\ripgrep\config` 或 `%USERPROFILE%\.ripgreprc` |

配置文件格式：

- 每行一个命令行参数（首尾空白自动去除）
- `#` 开头的行视为注释
- 带值的参数使用 `=` 或分成两行

示例 `~/.ripgreprc`：

```
# 限制输出列宽，超出显示预览
--max-columns=150
--max-columns-preview

# 默认搜索隐藏文件（如 .dotfiles）
--hidden

# 智能大小写：全小写模式时不区分大小写
--smart-case

# 排除特定目录
--glob=!.git/*

# 设置颜色
--colors=line:none
--colors=line:style:bold
```

调试配置加载情况：

```bash
rg --debug pattern
```

### Shell 别名

常用别名建议：

```bash
# 搜索时排除 node_modules 等大型依赖目录
alias rgi='rg --no-ignore --hidden'
alias rgf='rg --files'          # 列出所有被搜索文件
alias rgl='rg --line-number'    # 强制显示行号
```

在 PowerShell 中：

```powershell
function rgi { rg --no-ignore --hidden @args }
function rgf { rg --files @args }
```

## 验证

```bash
rg --version
```

预期输出示例：

```
ripgrep 15.1.0

features:+pcre2
simd(compile):+SSE2,-SSSE3,-AVX2
simd(runtime):+SSE2,+SSSE3,+AVX2

PCRE2 10.45 is available (JIT is available)
```

确认搜索功能正常：

```bash
echo "hello world" > /tmp/test.txt
rg hello /tmp/test.txt    # 应输出：hello world
rg --files | head         # 列出当前目录下所有非忽略文件
```

以上信息来自 [ripgrep README](https://github.com/BurntSushi/ripgrep#installation) 和 [GUIDE](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md#configuration-file)，于 2026-06-04 验证。
