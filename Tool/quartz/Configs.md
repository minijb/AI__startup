# Quartz 配置

## 配置文件位置

Quartz 的配置以**项目根目录**为基准，没有固定系统级配置路径。

| 文件 | 路径（项目根目录） |
| - | - |
| `quartz.config.yaml` | `{项目根}/quartz.config.yaml` |
| `quartz.ts` | `{项目根}/quartz.ts` |
| `content/` 内容目录 | `{项目根}/content/` |
| 构建输出目录 | `{项目根}/public/` |

## 配置文件说明

### `quartz.config.yaml`

- **作用**：主配置文件，包含站点标题、插件流水线、主题、布局等大部分配置
- **部署方式**：在项目初始化时自动生成，直接编辑即可
- **依赖项**：无（YAML 格式，Quartz 核心解析）

主要配置区块：

| 区块 | 说明 |
| - | - |
| `configuration` | 全站通用配置（`pageTitle`、`locale`、`baseUrl`、`analytics`、`theme` 等） |
| `plugins` | 插件流水线（`source` 数据源 → 变换器 → 过滤器 → 发射器，`enabled` 开关，`options` 插件参数） |
| `theme` | 配色与字体（`typography`、`colors`） |
| `layout` | 页面布局模板（通过 `byPageType` 为不同页面类型覆盖模板） |

### `quartz.ts`

- **作用**：高级 TypeScript 入口文件，用于覆盖 YAML 无法表达的复杂插件选项（如回调函数 `mapFn`）
- **部署方式**：编辑项目根目录下的 `quartz.ts`，Quartz 会自动加载并与 YAML 配置合并
- **依赖项**：TypeScript 编译依赖（npm 已管理）

行为说明：

- `loadQuartzConfig()` 加载 `quartz.config.yaml`
- 在 `loadQuartzConfig()` 之前注入的字段会覆盖 YAML 中的值
- `loadQuartzLayout()` 定义布局相关逻辑

> **提示**：直接使用 `loadQuartzConfig` 进行字段覆盖或注入。`quartz.ts` 中的配置会覆盖 YAML 中的同名字段。

示例配置文件存放在 `config/` 目录中。
