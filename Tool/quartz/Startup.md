# Quartz 安装

## 前置依赖

| 依赖 | 版本要求 | 说明 |
| - | - | - |
| Node.js | `>= 22` | JavaScript 运行时（必须） |
| npm | `>= 10.9.2` | Node.js 包管理器（通常随 Node.js 一起安装） |
| Git | — | 版本控制工具，用于部署和仓库管理 |

> 安装 Node.js 参见 [Tool/nodejs/Startup.md](../nodejs/Startup.md)。

## 安装步骤

Quartz 通过 npm/npx 进行安装和初始化。安装前请确认已安装 Node.js v22 或更高版本：

```bash
node -v
```

### Windows

使用 npx 直接初始化新项目（推荐）：

```powershell
npx jackyzha0/quartz create
```

也可以先克隆仓库再安装：

```powershell
git clone https://github.com/jackyzha0/quartz.git
cd quartz
npm install
npx quartz create .
```

### Linux

使用 npx 直接初始化新项目（推荐）：

```bash
npx jackyzha0/quartz create
```

或手动克隆并安装：

```bash
git clone https://github.com/jackyzha0/quartz.git
cd quartz
npm install
npx quartz create .
```

## 安装后配置

### 初始化项目

运行 `npx quartz create` 后，按交互式提示完成：

- 选择「空白项目」或从 Obsidian Vault 导入
- 配置站点标题、描述等基本信息

项目初始文件结构示例：

```
my-quartz/
├── quartz.config.yaml    # 主配置文件
├── quartz.ts             # TypeScript 覆盖入口
├── content/              # Markdown 内容（Obsidian 笔记存放此处）
├── public/               # 构建输出目录
└── package.json
```

### 安装插件

可通过 npx 安装额外插件：

```bash
npx quartz plugin install
```

### 本地预览

编写内容后，在 `content/` 目录中添加 Markdown 文件，然后启动预览：

```bash
npx quartz build --serve
```

服务器默认在本机启动，支持热重载（保存文件后自动刷新页面）。

### 同步/部署

Quartz 提供内置同步命令快捷发布至 GitHub：

```bash
npx quartz sync
```

更多部署方式见 [Quartz Hosting 文档](https://quartz.jzhao.xyz/hosting)。

## 验证

确认安装环境正确：

```bash
node -v   # 要求 >= v22
npx quartz --version
```

或在已初始化的项目内：

```bash
npx quartz build --dryRun
```
