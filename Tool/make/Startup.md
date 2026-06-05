# make 安装

## 前置依赖

- 无强制依赖。若用于 C/C++ 编译任务，需额外安装编译器（如 gcc、clang）。

## 安装步骤

### Windows

通过 Scoop 安装（推荐，包管理器配置见 [Environment.md](../../Environment.md)）：

```powershell
scoop install make
```

或通过 MSYS2：

```bash
pacman -S make
```

或通过 Chocolatey：

```powershell
choco install make
```

### Linux

#### Debian / Ubuntu

```bash
sudo apt install build-essential
```

> `build-essential` 包含 make、gcc、g++ 及常用开发工具。若仅需 make，可使用 `sudo apt install make`。

#### Fedora

```bash
sudo dnf install make
```

#### Arch Linux

```bash
sudo pacman -S make
```

## 安装后配置

make 本身无需配置文件，所有行为由项目中的 `Makefile` 定义。

可按需在 Shell 配置中添加别名：

```bash
# ~/.bashrc 或 ~/.zshrc
alias mk='make'
alias mkj='make -j$(nproc)'   # 并行构建
alias mkc='make clean'
```

## 验证

确认安装成功：

```bash
make --version
```

预期输出示例（版本号以实际安装为准）：

```
GNU Make 4.4.1
Built for x86_64-pc-linux-gnu
Copyright (C) 1988-2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
```
