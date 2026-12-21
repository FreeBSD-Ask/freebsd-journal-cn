# FreeBSD 13.0 工具链

- 原文：[FreeBSD 13.0 Tool Chain](https://freebsdfoundation.org/wp-content/uploads/2021/05/FreeBSD-13.0-Tool-Chain.pdf)
- 作者：**Ed Maste**

FreeBSD 13.0 标志着 FreeBSD 工具链演变的重要里程碑：完成了长达十年的迁移，为 FreeBSD 支持的所有架构换用现代、采用宽松许可证的编译器、链接器、调试器及其他各种二进制工具。

从一开始，FreeBSD 就依赖 GNU 工具链，包括 GCC 编译器、Binutils 链接器和二进制工具，以及 GDB 调试器。一群开发者（既有志愿者也有受薪开发者）定期更新这些工具。这一过程持续到 2007 年，当时 GNU 项目将这些工具的许可证更改为 GNU 通用公共许可证第 3 版（GPLv3），此后它们再未更新。

几年后，约二十名开发者齐聚 2010 年 BSDCan 大会的开发者峰会，规划工具链的未来，目标是迁移到现代、采用宽松许可证的工具链。许可证只是理由的一部分。新技术、实现新功能与定制功能的能力，以及促进开源工具竞争，也纳入了团队目标。

与此同时，多个工具链项目在 FreeBSD 项目内部和外部逐渐成形。峰会与会者注意到，LLVM 和 Clang 正在迅速成熟，并日益受到编译器研究社区的关注。采用 BSD 许可证的 ELF 工具链项目也在进行中，同时还有多个调试器项目。

团队设定了与这些工具链项目合作并迁移到新组件的目标。随着各个组件陆续可用，我们将其逐步加入 FreeBSD，通常与现有工具并存安装，但默认禁用。经测试和验证后，它们转为默认启用，有时还按架构逐个启用。最终，新工具在所有支持的架构上启用，旧工具则被移除。除调试器尚有一点小问题外，如今所有工具链组件在所有支持的架构上都已完成迁移。请继续阅读，了解详细信息。

## 编译器

编译器是工具链中最重要的组件之一，也是我们迁移的首个主要组件。Clang 编译器于 2007 年首次发布，并迅速成熟。Roman Divacky 于 2010 年 6 月将一个版本导入 FreeBSD 的 contrib 软件树，并在 FreeBSD 9.0 中仅面向 x86 和 PowerPC 架构提供了它（即 **/usr/bin/clang**）。

得益于 Clang 开发者的大力投入以及 Roman、Ed Schouten、Dimitry Andric 等人的集成工作，我们在 2012 年将 Clang 设为 i386 和 amd64 的默认编译器（**/usr/bin/cc**）。这一改动随 FreeBSD 10.0 发布。

2014 年，Clang 准备好成为小端 ARM 架构的默认编译器。它也在 PowerPC 上可用，但并非默认编译器。FreeBSD 11.0 发布时即为此配置。FreeBSD 11.0 还引入了对 64 位 ARM（AArch64）的支持，并且 Clang 是唯一可用的编译器。

在 FreeBSD 12.0 发布之前，编译器一直在更新，但架构支持保持不变。2019 年和 2020 年，Clang/LLVM 上游的架构改进显著，其余架构（包括 RISC-V 和 MIPS）都转为默认使用 Clang。Sparc64 是唯一仍依赖树内过时 GCC 版本的架构。随着 FreeBSD/sparc64 退役，树中不再需要保留 GCC，因此于 2020 年初将其移除。

工具链通常包括汇编器。从 FreeBSD 13.0 开始，我们使用 Clang 的集成汇编器（IAS）来汇编 FreeBSD 基本系统的部分代码，不再提供独立的 **/usr/bin/as**。

以 Clang 作为 FreeBSD 的标准编译器，使 FreeBSD 成为开展全系统研究颇具吸引力的平台。剑桥大学的时序增强安全逻辑断言（TESLA）和能力硬件增强 RISC 指令（CHERI）研究项目基于 Clang/LLVM，并受益于完整且由 Clang 构建的操作系统内核和用户空间。

## 链接器

链接器将目标文件和库合并成可执行文件或共享库。工具链项目启动时，尚没有哪个替代链接器有明确可行的发展路径。MCLinker 项目早期展现出一定势头，但最终未能支持 FreeBSD 构建所需的许多功能。

到 2015 年，LLVM 的 lld 进展顺利，我们在 2016 年导入了一个快照。最初，我们默认构建它，但安装时使用非默认文件名。可借助编译器选项 `-fuse-ld=lld` 使用它。

到了 FreeBSD 12.1，lld 已为除 sparc64 和 riscv64 外的所有架构构建，并成为 32 位和 64 位 ARM 以及 x86 的默认链接器。随着 lld 上游开发出 riscv64 支持以及 sparc64 退役，lld 成为 FreeBSD 13.0 中所有架构的唯一链接器。

## 二进制工具

工具链包括一些小工具，用于检查或处理目标文件、库和可执行文件——对 FreeBSD 而言即 ELF 目标文件。这类工具包括用于检查文件的 `size`、`strings` 和 `readelf`，用于转换或处理目标文件的 `objcopy`，以及用于创建和提取库归档的 `ar`。这一类还包括供其他工具解析目标文件的库——例如 `libelf` 和 `libdwarf`。

在较早版本的 FreeBSD 中，这些工具大多来自 GNU binutils，只有少数例外——例如，归档管理工具是基于 `libarchive` 的定制工具。FreeBSD 从 2006 年起还实现了自己的 `libelf` 和 `libdwarf`。

ELF 工具链项目于 2008 年作为独立项目启动，由 Joseph Koshy 主导。该项目导入了一些现有的 FreeBSD 工具和库，更多贡献者随后也加入了该项目。Kai Wang 实现了许多缺失的工具，包括 `elfcopy/objcopy` 和 `readelf`。

到了 2015 年，ELF 工具链版本的 `addr2line`、`elfcopy/objcopy`、`nm`、`size` 和 `strings` 已足够完善，我们便默认改用它们，并随 FreeBSD 11.0 发布。

这一工作没有涉及汇编器或链接器；ELF 工具链内部也已着手开发这两个工具，但目前它们都还不可用。我们改为依赖 Clang 的集成汇编器来解决汇编器问题，并将大多数架构的链接器切换为 LLVM 的 lld。Sparc64 是唯一依赖树内 GNU ld 的架构。随着 sparc64 支持的退役，我们得以在 FreeBSD 13.0 发布前将 binutils 从 FreeBSD 树中移除。

从 binutils 迁移后，FreeBSD 基本系统中也不再包含 `objdump`。`objdump` 提供的大部分信息也可以通过 `readelf` 获得（格式略有不同），并且 LLVM 提供了基本兼容的 `llvm-objdump`。该工具尚未在基本系统中默认安装，但很可能会在未来的版本中启用。当然，也可以通过安装 binutils 的 Port 或软件包来获取 GNU `objdump`。

## 源代码级调试器

剩下的工具链组件是调试器，LLVM 在这方面也提供了前进路径。LLDB 是 LLVM 的调试器，此前的《FreeBSD 期刊》文章曾详细介绍过。它基于 LLVM 组件进行反汇编，使用 Clang 作为表达式解析器，并支持用 Python 和 Lua 编写脚本。

2013 年，即 FreeBSD 10.0 发布之前，我们将 LLDB 作为实验性功能纳入构建，并在 2015 年对 amd64 和 arm64 默认启用，随 FreeBSD 11.0 发布。2017 年，Karnajit Wangkhem 提交了一个补丁，为 JIT 表达式引擎添加了 i386 支持，我们在 FreeBSD 12.0 中默认启用了它。

LLDB 包含对 32 位 ARM 以及 PowerPC 和 MIPS 的 FreeBSD 目标支持，尽管测试尚不充分。经过充分测试和集成后，这些构建可能会默认启用。LLDB 如今是 FreeBSD 上可用的用户空间调试器，但目前尚不支持内核调试。

在 FreeBSD 基金会的赞助下，Moritz Systems 最近修复了许多遗留 bug，改进了 arm64 目标支持，新增初步的跟随 fork 模式，并正在改进用户空间核心文件调试。实现运行时内核调试与内核事后核心转储支持的项目正在讨论中。我们还需要实现 RISC-V 目标支持。

## CTF 工具

FreeBSD 的 DTrace 支持使用了紧凑 C 类型格式（CTF），该格式提供所需的最小调试信息，使 C 语言类型能够在 DTrace 脚本中使用。目前，DTrace 支持使用三种工具，这些工具以通用开发与分发许可证（CDDL）发布。它们实现 CTF 版本 2，自 2008 年从 OpenSolaris 导入 DTrace 以来基本没有变化。

还有若干替代的 CTF 工具实现可供使用。现代 binutils 包含 `libctf`，即用于解析和编辑 CTF 数据的库。CTF 格式也扩展到了版本 3，最近又扩展到版本 4。此外，OpenBSD 的 Martin Pieuchot 实现了一套极简、以宽松许可证发布的 CTF 工具。未来的 FreeBSD 工具链工作还需要确定 CTF 工具的发展方向。

## 诊断工具

Valgrind 属于一组工具，用于内存访问与泄漏调试，并检查程序行为的其他方面。FreeBSD 对 Valgrind 的支持近二十年来一直在主 Valgrind 树之外维护，修补过的 Valgrind 可以从 Ports 和软件包中获取。多年来，许多开发者维护并更新了 FreeBSD 的 Port Valgrind；最近，Paul Floyd 将其更新到最新发布的版本 3.17.0，并正在努力将 FreeBSD 的更改提交到上游。

Clang 内置了对各种 sanitizer 的支持，这类工具能提供调试和诊断信息。AddressSanitizer 检测内存错误，如越界访问或释放后使用；使用基本系统中的 Clang 时，可以通过命令行标志 `-fsanitize=address` 启用。相关的 MemorySanitizer 则检测未初始化变量的读取。ThreadSanitizer 检测数据竞争，UndefinedBehaviourSanitizer 捕获运行时的未定义 C 行为（如有符号整数溢出）。还有其他 sanitizer，但要在 FreeBSD 上启用它们还需更多工作。

Clang 还包含静态分析器，通过 `scan-build` 前端调用。它包含在从 LLVM 软件包安装的 Clang 中，而非基本系统中的 Clang。静态分析器的作用与编译器警告相似，但层次高得多。

对于代码覆盖率分析，LLVM 提供了 `llvm-cov`。它也会以 `gcov` 的名称安装，并在通过别名调用时以兼容 GNU gcov 的模式运行。当程序以 `--coverage` 编译时，它退出时会生成 `.gcov` 文件，`gcov` 使用该文件显示源代码每行（或基本块）的执行次数。性能分析可以通过 BSD 许可的定制代码实现：`hwpmc` 内核支持和 `pmcstat` 用户空间工具。

## 后续工作

随着向 Clang/LLVM 的过渡完成，工具链团队正在研究如何在此基础上进一步扩展。其中一项是链接时优化（LTO），即在链接阶段执行的跨模块优化。本质上，LTO 使用包含 LLVM 中间表示（IR）的目标文件和库，而不是面向目标平台的二进制 ELF 目标文件。这样就能在链接时把这些文件组合起来，让 LLVM 优化 pass 作用于整个二进制文件，而不只是各个编译单元。LTO 需要注意的一点是，`nm` 和 `ar` 工具需要能够解析 LLVM IR 符号表，而基本系统使用的 ELF Tool Chain 版本不具备此功能。我们需要扩展 ELF Tool Chain 中的 `nm` 和 `ar` 工具，或改用 LLVM 版本的这些工具。

Clang 提供的另一个工具链特性是控制流完整性（CFI）。CFI 广义上指编译器采用的一类技术，用以防止取得执行权限的恶意软件在运行时设法破坏程序预定的操作（控制流）。Clang 的 CFI 支持需要 LTO，并包含多项独立检查，用于检测各种类型转换错误和无效的间接调用。

CHERI 项目为 FreeBSD 工具链的未来工作提供了另一个机会。CheriBSD 是 FreeBSD 的衍生版本，实现了 CHERI 内存保护与软件分区隔离，并维护在外部仓库中。CHERI 还包含基于 LLVM 的工具链，支持多种 CHERI 增强型指令集架构（ISA）。

---

**Ed Maste** 负责 FreeBSD 基金会的项目开发。他也是经选举产生的 FreeBSD 核心团队成员。除了 FreeBSD，他还为多个其他开源项目贡献过代码，包括 LLVM、ELF Tool Chain、QEMU 和 Open vSwitch。他与妻子 Anna 以及孩子 Pieter 和 Daniel 住在加拿大基奇纳-滑铁卢。
