# unzip 安装

## 前置依赖

无。

## 安装步骤

### Windows

Windows 系统自带 `Expand-Archive` PowerShell cmdlet，可直接解压 `.zip` 文件，无需额外安装：

```powershell
Expand-Archive -Path archive.zip -DestinationPath .\output
```

如需完整的 `unzip` 命令行工具，可通过 Scoop 安装：

```powershell
scoop install unzip
```

也可安装 7-Zip（包含 `7z` 命令，支持 zip 解压）：

```powershell
scoop install 7zip
```

### Linux

#### Debian / Ubuntu

```bash
sudo apt install unzip
```

#### Fedora

```bash
sudo dnf install unzip
```

#### Arch Linux

```bash
sudo pacman -S unzip
```

## 安装后配置

无。

## 验证

确认安装成功：

```bash
unzip -v
```

或：

```bash
unzip --version
```

预期输出示例（版本号以实际安装为准）：

```
UnZip 6.00 of 20 April 2009, by Info-ZIP.  Maintained by C. Spieler.  Send
bug reports using http://www.info-zip.org/zip-bug.html; see README for details.

Usage: unzip [-Z] [-opts[modifiers]] file[.zip] [list] [-x xlist] [-d exdir]
  Default action is to extract files in list, except those in xlist, to exdir;
  file[.zip] may be a wildcard.  -Z => ZipInfo mode ("unzip -Z" for usage).
...
```
