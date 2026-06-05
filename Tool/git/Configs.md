# Git 配置

## 配置文件位置

| 作用域 | 级别 | Windows | Linux |
| - | - | - | - |
| System | 系统级 | `%PROGRAMDATA%\Git\config` | `/etc/gitconfig` |
| Global | 用户级 | `%USERPROFILE%\.gitconfig` | `~/.gitconfig` |
| Global (XDG) | 用户级（XDG） | — | `$XDG_CONFIG_HOME/git/config`（默认 `~/.config/git/config`） |
| Local | 仓库级 | `.git/config` | `.git/config` |
| Worktree | 工作树 | `.git/config.worktree` | `.git/config.worktree` |

优先级（从高到低）：Local → Global (XDG) → Global → System。

通过环境变量可覆盖配置路径：

- `GIT_CONFIG_GLOBAL` — 指定全局配置文件路径
- `GIT_CONFIG_SYSTEM` — 指定系统配置文件路径
- `GIT_CONFIG_NOSYSTEM` — 设为 `1` 跳过系统配置文件

## 核心配置段

### `[user]` — 用户身份

| 键 | 说明 | 示例 |
| - | - | - |
| `name` | 提交者姓名 | `git config --global user.name "Zhang San"` |
| `email` | 提交者邮箱 | `git config --global user.email "zhangsan@example.com"` |

### `[core]` — 核心行为

| 键 | 说明 | 示例 |
| - | - | - |
| `editor` | 默认编辑器 | `git config --global core.editor "code --wait"` |
| `autocrlf` | 换行符自动转换 | `git config --global core.autocrlf true`（Windows） |
| `ignorecase` | 文件名大小写敏感 | 默认 `true`（Windows/macOS），`false`（Linux） |
| `pager` | 分页器 | `git config --global core.pager "less -F -X"` |

### `[init]` — 仓库初始化

| 键 | 说明 | 示例 |
| - | - | - |
| `defaultBranch` | 默认分支名 | `git config --global init.defaultBranch main` |

### `[alias]` — 命令别名

```ini
[alias]
  co = checkout
  br = branch
  ci = commit
  st = status
  unstage = reset HEAD --
  last = log -1 HEAD
  lg = log --oneline --graph --decorate --all
  df = diff
  amend = commit --amend --no-edit
```

设置方式：

```bash
git config --global alias.lg "log --oneline --graph --decorate --all"
```

### `[credential]` — 凭据管理

| 键 | 说明 | 示例 |
| - | - | - |
| `helper` | 凭据助手 | `git config --global credential.helper cache` |
| `helper` | 凭据助手（系统钥匙串） | macOS: `osxkeychain`，Windows: `manager`，Linux: `libsecret` |

常用凭据助手：

```bash
# 缓存凭据（默认 15 分钟，timeout 以秒为单位）
git config --global credential.helper 'cache --timeout=3600'

# Windows 凭据管理器
git config --global credential.helper manager

# macOS 钥匙串
git config --global credential.helper osxkeychain

# Linux GNOME 钥匙串（需要 libsecret）
git config --global credential.helper libsecret
```

### `[pull]` / `[merge]` — 拉取与合并

| 键 | 说明 | 示例 |
| - | - | - |
| `pull.rebase` | pull 时使用 rebase 代替 merge | `git config --global pull.rebase true` |
| `merge.ff` | 合并时是否仅快进 | `git config --global merge.ff false` |
| `merge.tool` | 冲突解决工具 | `git config --global merge.tool vimdiff` |

### `[diff]` / `[color]` — 差异与颜色

| 键 | 说明 | 示例 |
| - | - | - |
| `color.ui` | 终端颜色输出 | `git config --global color.ui auto` |
| `diff.tool` | 差异对比工具 | `git config --global diff.tool vscode` |

### `[push]` — 推送行为

| 键 | 说明 | 示例 |
| - | - | - |
| `push.autoSetupRemote` | 自动设置上游分支 | `git config --global push.autoSetupRemote true` |
| `push.default` | 默认推送行为 | `simple`（默认），`current`，`upstream` |

### `[rerere]` — 冲突重用记录

| 键 | 说明 |
| - | - |
| `enabled` | 启用冲突解决方案重用 | `git config --global rerere.enabled true` |

## 配置操作命令

```bash
# 查看所有配置
git config --list

# 查看特定级别配置
git config --system --list
git config --global --list
git config --local --list

# 查看配置来源（含文件路径）
git config --list --show-origin

# 查看当前生效的配置值（show scope/层级）
git config --list --show-scope

# 查看特定键的值
git config --get user.name

# 编辑配置文件
git config --global --edit
```

示例配置文件存放在 `config/` 目录中。
