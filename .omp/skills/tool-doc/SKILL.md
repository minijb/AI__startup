---
name: tool-doc
description: 为 CLI 工具或开发者工具创建安装与配置文档。当用户提到"添加工具"、"新建工具文档"、"记录工具配置"、"写安装指南"、"这个工具怎么装"、"帮我配置 XXX"、或者想要系统化地整理某个命令行工具的安装步骤和配置文件时，使用此 skill。即使没有明确说"文档"二字，只要涉及工具的安装、配置、整理，都应触发。
---

# 工具文档生成

为 `Tool/` 目录中的工具创建结构化的安装与配置文档。此 skill 遵循 `Tool_Template/` 中定义的文档模板，并**强制要求通过联网搜索**获取最新的安装方式与配置信息。

## 工作流程

### 第一步：理解工作区约定

在开始任何操作之前，先读取以下文件以了解文档结构和约定：

1. `AGENTS.md` — 工作区整体约定与文件用途
2. `Tool/Tool_Template/Desc.md` — 两种文档模式（完整模式 vs 精简模式）
3. `Tool/Tool_Template/Descript.md` — 工具概述模板
4. `Tool/Tool_Template/Startup.md` — 安装指南模板
5. `Tool/Tool_Template/Configs.md` — 配置说明模板
6. `Tool/Tool_Template/config/Desc.md` — 配置示例目录说明
7. `Environment.md` — 已有的包管理器与环境变量信息（避免重复）
8. `Tool_lib.md` — 已有的 CLI 工具目录（判断是否需要添加条目）

这些文件提供了文档骨架——你的任务是用准确的、经过联网验证的信息填充骨架。

### 第二步：确认工具信息

与用户确认以下信息，如果用户已经提供了部分信息则跳过对应问题：

- **工具名称**：精确的包名或项目名（如 `neovim`、`ripgrep`）
- **工具用途**：一句话描述这个工具做什么
- **文档模式**：需要完整模式还是精简模式？参考 `Tool/Tool_Template/Desc.md` 判断：
  - 完整模式：有复杂配置文件（如 Neovim、tmux、Alacritty）
  - 精简模式：配置简单或无配置（如 fd、fzf、bat）

如果用户没有明确指定模式，根据工具类型自行判断并在创建前告知用户。

### 第三步：联网搜索（必须执行）

**这一步不可跳过。** 不能仅凭记忆或训练数据中的信息来编写文档——工具版本、安装方式、配置格式会随时间变化。

对每个工具执行以下搜索，并交叉验证结果：

1. **官方信息**
   - `{工具名} official website` — 找到官网
   - `{工具名} github repository` — 找到代码仓库

2. **安装方式**
   - `{工具名} install Windows scoop` — Windows 包管理器安装
   - `{工具名} install Linux apt/dnf/pacman` — Linux 各发行版安装
   - `{工具名} install macos homebrew` — macOS 安装（如适用）
   - `{工具名} latest version 2025 2026` — 确认最新版本

3. **配置方式**
   - `{工具名} config file location` — 配置文件路径
   - `{工具名} configuration example` — 配置示例
   - `{工具名} setup guide` — 完整配置指南

搜索时注意：
- 优先采用官方文档中的信息
- 交叉验证多个来源，避免过时信息
- 注意区分不同主版本（v1 vs v2）的配置差异
- 记录信息来源的 URL，写入 `Descript.md` 的参考链接

### 第四步：创建工具文档目录

根据 `Tool_Template/` 的结构创建 `Tool/{工具名}/` 目录。

**完整模式**需要创建：

```
Tool/{工具名}/
├── Descript.md   # 工具概述与参考链接
├── Startup.md    # 按平台的安装指南
├── Configs.md    # 配置文件说明
└── config/
    └── Desc.md   # 配置示例目录说明
```

**精简模式**需要创建：

```
Tool/{工具名}/
├── Descript.md   # 工具概述与参考链接
└── Startup.md    # 安装指南
```

### 第五步：填充文档内容

按顺序填充每个文件，遵循以下规则：

#### Descript.md

- 用 2-3 句中文描述工具的功能和主要使用场景
- 参考链接部分必须包含搜索到的真实 URL，不得留空

#### Startup.md

- **前置依赖**：列出安装前需要的依赖。如果依赖已收录在 `Tool_lib.md` 或 `Environment.md`，通过相对路径引用而不重复内容
- **安装步骤**：按 `### Windows`、`### Linux` 分平台编写，优先使用 `Environment.md` 中已记录的包管理器（Windows 用 scoop，Linux 用发行版自带包管理器）
- **安装后配置**：PATH 设置、Shell 集成、服务启动等额外步骤
- **验证**：提供确认安装成功的命令（如 `{工具名} --version`）

关键原则：
- 命令行示例必须来自联网搜索结果，确认在当前最新版本下有效
- 区分不同发行版的命令差异（如 Ubuntu/Debian vs Fedora/CentOS vs Arch）
- 如有多种安装方式（包管理器、预编译二进制、源码编译），列出推荐方式并标注其他可选方式

#### Configs.md

- **配置文件位置**：在表格中列出 Linux 和 Windows 的默认配置路径，使用实际搜索到的路径而非猜测
- **配置文件说明**：为每个主要配置文件创建一个子章节，说明其作用、部署方式和依赖项
- 不要编造配置选项——只写搜索到的、有文档支持的配置

#### config/Desc.md（完整模式）

- 根据搜索结果更新示例文件名称和说明
- 如果配置格式非 Lua（如 YAML、TOML、JSON），更新文件扩展名

### 第六步：更新 Tool_lib.md

如果工具是 CLI 工具，在 `Tool_lib.md` 表格中添加一行：

```markdown
| {包名} | {一句话用途} | [Tool/{工具名}/](./{工具名}/) |
```

## 文档风格

遵循 `AGENTS.md` 中定义的风格规则：

- 平台章节使用三级标题：`### Windows`、`### Linux`
- Shell 代码块标注语言：` ```powershell `、` ```bash `
- 文件路径使用行内代码：`` `~/.config/nvim` ``
- 结构化数据使用表格
- 所有文档使用中文编写
- 遵循 markdown skill 中的 Markdown 书写规范

## 示例：添加 fzf 工具文档

用户说："帮我添加 fzf 的文档"

1. 读取 `Tool/Tool_Template/Desc.md`，判断 fzf 配置简单 — 使用**精简模式**
2. 搜索 `fzf install Windows scoop`、`fzf install Linux apt`、`fzf github repository`
3. 创建 `Tool/fzf/Descript.md` 和 `Tool/fzf/Startup.md`
4. 填充内容：fzf 是命令行模糊查找器，安装简单，配置主要通过环境变量
5. 更新 `Tool_lib.md`，将 fzf 的关联工具列指向 `./fzf/`
