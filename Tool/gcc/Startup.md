# GCC 安装

## 前置依赖

- Windows：无额外依赖（MinGW-w64 自包含）；MSYS2 路径下需 MSYS2 环境本身
- Linux：各发行版包管理器自动处理依赖

## 安装步骤

### Windows

三种主流方式，按推荐度排序：

#### 方式一：MSYS2（推荐）

MSYS2 提供最新 MinGW-w64 GCC，与 Linux 体验最接近。

1. 从 [msys2.org](https://www.msys2.org/) 下载安装 MSYS2
2. 打开 **MSYS2 UCRT64** 终端，安装 GCC：

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc
```

3. 将 MSYS2 的 `ucrt64\bin` 目录加入系统 `PATH`（默认路径：`C:\msys64\ucrt64\bin`）

如不需要 MSYS2 的 Unix 工具链，可仅作交叉编译环境，从普通 PowerShell/CMD 调用。

#### 方式二：Scoop

通过包管理器安装（包管理器配置见 `Environment.md`）：

```powershell
# 添加 main bucket（如未添加）
scoop bucket add main

# 安装 GCC（基于 MinGW-w64）
scoop install gcc
```

#### 方式三：WinLibs（独立构建）

从 [WinLibs](https://winlibs.com/) 下载预编译的 MinGW-w64 GCC，解压后将 `bin` 目录加入 `PATH`。

### Linux

各发行版使用自带包管理器即可：

```bash
# Ubuntu / Debian
sudo apt install build-essential
# 或单独安装：sudo apt install gcc g++

# Fedora / RHEL / CentOS
sudo dnf install gcc gcc-c++

# Arch Linux
sudo pacman -S gcc

# openSUSE
sudo zypper install gcc gcc-c++
```

`build-essential`（Debian 系）还会附带 `make`、`libc-dev` 等基础编译工具，推荐首次安装使用。

如需特定版本（如 GCC 14），部分发行版提供版本化包名：

```bash
# Ubuntu
sudo apt install gcc-14 g++-14

# Fedora
sudo dnf install gcc14 gcc14-c++

# Arch
sudo pacman -S gcc14
```

## 安装后配置

### 编译器选择（多版本共存）

通过 `update-alternatives`（Debian 系）或手动设置 `CC` / `CXX` 环境变量：

```bash
# Debian / Ubuntu — 设置默认编译器版本
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-14 140
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-14 140
sudo update-alternatives --config gcc
```

```powershell
# Windows — 通过环境变量指定编译器（项目级）
$env:CC = "gcc"
$env:CXX = "g++"
```

### 常用环境变量

GCC 本身没有用户级配置文件，行为通过环境变量和命令行参数控制：

| 变量 | 用途 |
|------|------|
| `CC` | 默认 C 编译器 |
| `CXX` | 默认 C++ 编译器 |
| `CFLAGS` | C 编译默认选项 |
| `CXXFLAGS` | C++ 编译默认选项 |
| `CPATH` | 头文件搜索路径（`-I` 等效） |
| `LIBRARY_PATH` | 库文件搜索路径（`-L` 等效） |
| `TMPDIR` | 临时文件目录 |

详细列表见 [GCC 环境变量文档](https://gcc.gnu.org/onlinedocs/gcc/Environment-Variables.html)。

## 验证

```bash
gcc --version
g++ --version
```

预期输出示例：

```
gcc (GCC) 14.2.0
Copyright (C) 2024 Free Software Foundation, Inc.
```

确认编译功能正常：

```bash
echo 'int main() { return 0; }' > test.c
gcc test.c -o test && ./test && echo "OK"
rm test.c test   # Linux
# del test.c test.exe   # Windows
```
