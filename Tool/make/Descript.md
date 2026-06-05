# make

GNU Make 是一个构建自动化工具，通过读取名为 `Makefile` 的规则文件来控制程序源文件的编译和链接过程。它根据文件的修改时间自动判断哪些目标需要重新构建，并确定正确的构建顺序。

Make 不局限于特定编程语言——makefile 中的规则本质上是 Shell 命令的集合，可以运行编译器、链接器、文档生成器，也可以用于安装/卸载软件包、生成标签表等任何需要自动化的重复性任务。

主要使用场景：C/C++ 项目的编译构建、多步骤任务的自动化编排、软件包的安装与部署。

## 参考链接

- [官方网站](https://www.gnu.org/software/make/)
- [官方手册](https://www.gnu.org/software/make/manual/)
- [Savannah 项目页](https://savannah.gnu.org/projects/make/)
- [GNU Coding Standards — Makefile 约定](https://www.gnu.org/prep/standards/html_node/Makefile-Conventions.html)
