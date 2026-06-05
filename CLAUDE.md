# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 提供工作区指引。

## 工作区用途

个人开发环境工作区，用于管理工具配置、环境搭建指南以及跨 Windows / Linux 平台的 CLI 工具目录。

这不是代码项目——没有构建命令、测试或包清单。所有变更均为 Markdown 文档编辑和文件/目录操作。

## 目录结构

```
.
├── AGENTS.md            # AI Agent 工作区约定
├── CLAUDE.md            # Claude Code 指引（本文件）
├── Environment.md       # 系统环境：包管理器、环境变量、平台差异
├── Tool_lib.md          # CLI 工具与基础库目录
├── Tool/                # 各工具的文档目录
│   ├── Desc.md          # 描述 Tool/ 目录用途
│   ├── Tool_Template/   # 新建工具文档的模板
│   └── {工具名}/         # 各工具文档（从 Tool_Template/ 复制后填写）
```

## 文件用途

| 文件 | 用途 |
| ---- | ---- |
| `Desc.md` | 描述其所在目录的用途（非工具概述 — 工具概述用 `Descript.md`） |
| `Descript.md` | 工具概述：功能说明、主要场景、参考链接 |
| `Startup.md` | 安装与配置指南，按平台组织 |
| `Configs.md` | 配置文件说明：路径、用途、部署方式、依赖项 |
| `config/Desc.md` | 描述示例配置文件目录 |

## 约定

### 添加新工具

1. 将 `Tool/Tool_Template/` 复制为 `Tool/{工具名}/`
2. 填写 `Descript.md` — 工具概述与参考链接
3. 填写 `Startup.md` — 按平台编写安装步骤
4. 填写 `Configs.md` — 配置文件说明
5. 将示例配置文件放入 `config/`

### 交叉引用

- 引用 `Environment.md` 中的包管理器命令，避免重复编写
- 工具的依赖库如已收录在 `Tool_lib.md`，直接引用对应条目
- 关联工具之间互相链接

### 文档风格

- 平台章节使用三级标题：`### Windows`、`### Linux`
- Shell 代码块标注语言：` ```powershell `、` ```bash `
- 文件路径使用行内代码：`` `~/.config/nvim` ``
- 结构化数据使用表格：配置路径、软件包列表、环境变量
- 配置文件路径使用对应平台的分隔符
