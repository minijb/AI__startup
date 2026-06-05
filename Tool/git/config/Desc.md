# Git 配置示例

`config/` 目录存放示例 `.gitconfig` 文件，按用途组织。

## 示例文件说明

### 全局配置（`~/.gitconfig` 或 `%USERPROFILE%\.gitconfig`）

推荐的最小全局配置：

```ini
[user]
  name = Your Name
  email = your.email@example.com

[core]
  editor = code --wait
  autocrlf = input

[init]
  defaultBranch = main

[pull]
  rebase = true

[push]
  autoSetupRemote = true
```

完整的全局配置可包含别名、凭据助手、颜色、差异工具、合并策略等更多设置。

### 仓库级配置（`.git/config`）

仓库级配置由 `git config` 自动维护，一般不需要手动编辑。典型内容包含远程仓库地址、分支跟踪信息等：

```ini
[remote "origin"]
  url = git@github.com:user/repo.git
  fetch = +refs/heads/*:refs/remotes/origin/*

[branch "main"]
  remote = origin
  merge = refs/heads/main
```

### 按场景的条件配置（`includeIf`）

可利用 `includeIf` 按仓库路径、分支名、远程 URL 加载不同配置。常见场景：个人与工作项目使用不同的用户名和邮箱。

`~/.gitconfig` 示例：

```ini
[user]
  name = Personal Name
  email = personal@example.com

[includeIf "gitdir:~/work/"]
  path = ~/.gitconfig-work

[includeIf "gitdir:~/oss/"]
  path = ~/.gitconfig-oss
```

`~/.gitconfig-work`：

```ini
[user]
  name = Work Name
  email = work@company.com
```

`~/.gitconfig-oss`：

```ini
[user]
  name = Open Source Name
  email = oss@example.com
```
