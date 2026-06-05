# fzf 安装

## 前置依赖

- [fd](../Tool_lib.md)（可选）— 作为 `FZF_DEFAULT_COMMAND` 的高性能替代，提供更好的文件过滤体验

## 安装步骤

### Windows

通过 Scoop 安装（推荐，包管理器配置见 [Environment.md](../../Environment.md)）：

```powershell
scoop install fzf
```

或使用 Chocolatey：

```powershell
choco install fzf
```

或使用 Winget：

```powershell
winget install junegunn.fzf
```

### Linux

#### Debian / Ubuntu

```bash
sudo apt update
sudo apt install fzf
```

#### Fedora

```bash
sudo dnf install fzf
```

#### Arch Linux

```bash
sudo pacman -S fzf
```

#### 通用安装（Git + 官方脚本）

如果发行版仓库版本过旧，可通过官方安装脚本：

```bash
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install --all
```

该脚本可自动配置键绑定和补全功能。

### macOS

```bash
brew install fzf
$(brew --prefix)/opt/fzf/install
```

## 安装后配置

### Shell 集成

fzf 提供官方的 Shell 集成脚本，启用后可以使用快捷键和功能补全。

#### 新版集成方式（fzf 0.48+，推荐）

在 Shell 配置文件中添加对应命令：

| Shell | 配置文件 | 命令 |
|-------|---------|------|
| Bash | `~/.bashrc` | `eval "$(fzf --bash)"` |
| Zsh | `~/.zshrc` | `source <(fzf --zsh)` |
| Fish | `~/.config/fish/config.fish` | `fzf --fish \| source` |

示例（Bash）：

```bash
# ~/.bashrc
# 设置 fzf 键绑定和模糊补全
eval "$(fzf --bash)"
```

#### 旧版集成方式（fzf < 0.48）

若系统包管理器提供的 fzf 版本较旧，从安装目录手动引用脚本：

```bash
# Bash
source /usr/share/doc/fzf/examples/key-bindings.bash
source /usr/share/doc/fzf/examples/completion.bash

# Zsh
source /usr/share/doc/fzf/examples/key-bindings.zsh
source /usr/share/doc/fzf/examples/completion.zsh
```

路径因发行版而异，常见位置：

| 发行版 | 键绑定路径 | 补全路径 |
|--------|-----------|---------|
| Debian/Ubuntu | `/usr/share/doc/fzf/examples/` | `/usr/share/doc/fzf/examples/` |
| Fedora | `/usr/share/fzf/shell/` | `/usr/share/fzf/shell/` |
| Arch | `/usr/share/fzf/` | `/usr/share/fzf/` |

### 键绑定功能

启用 Shell 集成后，以下快捷键可用：

| 快捷键 | 功能 |
|--------|------|
| `Ctrl-T` | 将选中的文件或目录插入当前命令行 |
| `Ctrl-R` | 在历史记录中模糊搜索并执行过往命令 |
| `Alt-C` | 快速跳转到选中的子目录 |
| `**` + `Tab` | 模糊补全路径（如 `vim **<Tab>`） |

#### 禁用特定键绑定

如果不需要某些快捷键，可在加载前将对应变量设为空：

```bash
# Bash — 禁用 Ctrl-R 和 Alt-C，保留 Ctrl-T
FZF_CTRL_R_COMMAND= FZF_ALT_C_COMMAND= eval "$(fzf --bash)"

# Zsh — 同上
FZF_CTRL_R_COMMAND= FZF_ALT_C_COMMAND= source <(fzf --zsh)
```

### 环境变量配置

将以下内容添加到 Shell 配置文件（如 `~/.bashrc`、`~/.zshrc`）：

```bash
# ── 默认搜索源 ──
# 使用 fd 替代默认的 find（需要预先安装 fd）
export FZF_DEFAULT_COMMAND='fd --type f --strip-cwd-prefix --hidden --follow --exclude .git'

# ── 默认选项 ──
# 控制 fzf 的界面行为
export FZF_DEFAULT_OPTS='--height 40% --layout=reverse --border'

# 也可以将选项写入文件并通过环境变量指向它
# export FZF_DEFAULT_OPTS_FILE=~/.fzfrc

# ── 快捷键覆盖 ──
# Ctrl-T 使用的文件列表命令
export FZF_CTRL_T_COMMAND="$FZF_DEFAULT_COMMAND"

# Alt-C 使用的目录列表命令
export FZF_ALT_C_COMMAND='fd --type d --strip-cwd-prefix --hidden --follow --exclude .git'

# ── 快捷键额外选项 ──
# Ctrl-T 带文件预览（需要 bat）
export FZF_CTRL_T_OPTS="--walker-skip .git,node_modules,target --preview 'bat -n --color=always {}' --bind 'ctrl-/:change-preview-window(down|hidden|)'"

# Ctrl-R 历史搜索显示命令序号，支持复制
export FZF_CTRL_R_OPTS="--bind 'ctrl-y:execute-silent(echo -n {2..} | pbcopy)+abort' --color header:italic --header 'Press CTRL-Y to copy command into clipboard'"

# Alt-C 带目录预览（需要 tree）
export FZF_ALT_C_OPTS="--walker-skip .git,node_modules,target --preview 'tree -C {}'"

# ── 补全选项 ──
# 修改补全触发序列（默认是 **）
export FZF_COMPLETION_TRIGGER='**'

# 补全界面的额外选项
export FZF_COMPLETION_OPTS='--border --info=inline'
```

> `fd` 配置参见 [Tool_lib.md](../../Tool_lib.md)。
> `bat` 作为代码高亮预览工具，详见 [Tool_lib.md](../../Tool_lib.md)。

### 高级：自定义补全源

可以在 Shell 配置中定义函数，覆盖特定命令的补全行为：

```bash
# 自定义路径补全的文件遍历器
_fzf_compgen_path() {
  fd --hidden --follow --exclude ".git" . "$1"
}

# 自定义目录补全的目录遍历器
_fzf_compgen_dir() {
  fd --type d --hidden --follow --exclude ".git" . "$1"
}

# 按命令名称分配不同的预览和行为
_fzf_comprun() {
  local command=$1
  shift

  case "$command" in
    cd)           fzf --preview 'tree -C {}' "$@" ;;
    export|unset) fzf --preview "eval 'echo \$'{}" "$@" ;;
    ssh)          fzf --preview 'dig {}' "$@" ;;
    *)            fzf "$@" ;;
  esac
}
```

## 验证

确认安装成功：

```bash
fzf --version
```

预期输出示例（版本号以实际安装为准）：

```
0.73.1 (e00016e)
```

快速体验：

```bash
# 在命令历史中搜索
history | fzf

# 在文件列表中查找
cat ~/.bash_history | fzf

# 或使用快捷键体验
#   Ctrl-R   搜索历史命令
#   Ctrl-T   插入文件路径
#   Alt-C    跳转到子目录
```
