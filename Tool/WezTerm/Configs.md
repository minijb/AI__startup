# WezTerm 配置

## 配置文件位置

| 平台 | 路径 |
| - | - |
| Linux / macOS | `~/.wezterm.lua` 或 `~/.config/wezterm/wezterm.lua` |
| Windows | `%USERPROFILE%\.wezterm.lua` 或 `%XDG_CONFIG_HOME%\wezterm\wezterm.lua` |

> **说明**：单文件配置使用 `~/.wezterm.lua`（Windows 为 `%USERPROFILE%\.wezterm.lua`）；多文件模块化配置使用 `~/.config/wezterm/wezterm.lua`（Windows 为 `%XDG_CONFIG_HOME%\wezterm\wezterm.lua`）。Linux 下支持 `$XDG_CONFIG_HOME/wezterm/wezterm.lua` 路径。

## 配置文件说明

### wezterm.lua

- **作用**：WezTerm 的主配置文件，使用 Lua 语言编写，控制字体、配色、快捷键、窗口行为、标签栏等所有终端行为
- **部署方式**：将配置文件放置于上述路径之一，WezTerm 启动时自动加载；可通过符号链接指向版本控制仓库中的配置文件
- **依赖项**：无外部依赖，配置通过 `wezterm` 全局对象和 `local config = wezterm.config_builder()` 构建配置表

### 常见配置项

| 类别 | 配置项 | 说明 |
| - | - | - |
| 字体 | `font`、`font_size`、`font_rules` | 设置字体族、大小和按样式规则的字体回退 |
| 配色 | `colors`、`color_schemes` | 内置主题或自定义颜色方案 |
| 标签栏 | `enable_tab_bar`、`tab_bar_at_bottom`、`hide_tab_bar_if_only_one_tab` | 控制标签栏显示位置和可见性 |
| 窗口 | `window_padding`、`window_decorations`、`initial_cols`、`initial_rows` | 窗口内边距、装饰和初始尺寸 |
| 滚动 | `scrollback_lines`、`enable_scroll_bar` | 回滚行数和滚动条可见性 |
| 键盘 | `keys`、`key_tables` | 自定义快捷键绑定和键表 |
| 背景 | `background`、`window_background_gradient` | 背景图片、渐变等高级效果 |

示例配置文件存放在 `config/` 目录中。
