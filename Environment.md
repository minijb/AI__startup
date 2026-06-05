# 环境配置

基础系统环境 — 包管理器、环境变量以及平台差异。工具的 `Startup.md` 应引用此文件中的包管理器命令，避免重复编写。

## Windows

### 包管理器

#### Scoop

Windows 命令行安装器。

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh | iex
```

#### Bun

高性能 JavaScript 运行时与包管理器。

```powershell
powershell -c "irm bun.sh/install.ps1 | iex"
```

### 环境变量

| 变量 | 作用域 | 用途 |
| - | - | - |
| `XDG_CONFIG_HOME` | 用户 | 基础配置目录（默认：`%APPDATA%`） |
| `PATH` | 用户/系统 | 可执行文件搜索路径 |

## Linux

### 包管理器

各发行版自带的包管理器（`apt`、`dnf`、`pacman`）默认可用。补充包管理器：

#### Bun

```bash
curl -fsSL https://bun.sh/install | bash
```

### 环境变量

| 变量 | 典型值 | 用途 |
| - | - | - |
| `XDG_CONFIG_HOME` | `~/.config` | 基础配置目录 |
| `XDG_DATA_HOME` | `~/.local/share` | 用户数据文件 |
| `PATH` | `$HOME/.local/bin:...` | 可执行文件搜索路径 |
