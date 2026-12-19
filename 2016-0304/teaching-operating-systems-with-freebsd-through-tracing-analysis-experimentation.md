# 用 FreeBSD 教授操作系统：跟踪、分析与实验

- 原文：[Teaching Operating Systems with FreeBSD through Tracing, Analysis, and Experimentation](https://freebsdfoundation.org/wp-content/uploads/2016/04/Teaching-Operating-Systems-with-FreeBSD-Through-Tracing-Analysis-Experimentation.pdf)
- 作者：**George V. Neville-Neil**、**Robert N. M. Watson**

![图 1. 教学用的 BeagleBone Black 开发板：单根 USB 线同时供电，并与实验工作站或学生笔记本电脑通信](../png/2016-0304/teaching-operating-systems-with-freebsd-through-tracing-analysis-experimentation-01.png)

许多人在大学学习计算机科学，第一回接触真正的大型系统，就是在操作系统课上。在此之前的项目都小而无外求，往往由一个人或三四人的小组完成。自 20 世纪 70 年代开出第一门操作系统课以来，这类课程的教法无非三种。本科阶段一种是“火中试炼”：让学生扩展或重建操作系统设计的经典要素，包括内核、进程、文件系统。这种课上，学生拿到一个非常庞大的系统，被期望做出虽小但可度量的改动。递给别人几百万行 C 代码，还指望他改上一百来行就能有所收获，这至少在直觉上说不通。第二种本科教法是“玩具系统”：几百万行被削减到几万行，整体更容易理解，但能出的题目类型大受限制；与真实部署的操作系统相比，保真度不足，学生往往学不到多少关于操作系统或一般大型系统的知识。研究生则通过研究阅读课学习操作系统：阅读、讲解、讨论并撰写经典研究，成绩由学期项目和一到多次考试评定。

至于从业者——已经离开大学的人，或者从其它领域转入计算机科学的人——可选项更少。面向在职软件工程师的课程，少数例子之一是 Marshall Kirk McKusick 的“FreeBSD 内核内幕”系列；本文两位作者都曾与他合作撰写《The Design and Implementation of the FreeBSD Operating System》最新版。在这门课里，学生跟着大量阅读、审阅 FreeBSD 操作系统的内部实现，但课程中并不修改系统。

对本科与研究生课程，我们都觉得应该有一条中间道路：用 FreeBSD 这样部署在全球产品中的真实产物，同时确保学生不会在眼前几百万行代码里迷失。

## 深入探索实验

2014 年起，Robert 与 George 着手打造一门“深入探索实验”课程：研究生课程由 Robert N. M. Watson 在剑桥大学讲授，从业者课程由 George Neville-Neil 在工业环境的会议上讲授。

深入探索课上，学生借助 DTrace 跟踪以及 **hwpmc(4)** 系统做性能分析，学习并分析特定的 CPU、操作系统与协议行为。用跟踪来教学，可以降低短课程中折腾操作系统内核的风险，又让学生面对真实系统而不是玩具。对研究生，我们瞄准研究技能，而不只是操作系统设计。深入探索课程之所以可行，靠的是 FreeBSD 中已有的集成跟踪与性能分析工具，包括 DTrace 和 CPU 性能计数器。

研究生课程的目标包括：通过讲授系统分析的方法与实践，培养理解当代操作系统并对其开展研究所需的方法、技能与知识；探索真实系统产物；培养科学写作能力；阅读精选的原始系统研究论文。

课程按模块组织。剑桥的学期只有 8 周，教学时间比美式 12 到 14 周学期少。不过，学生得在课外做大量工作，无论是阅读、写作还是实验。剑桥这门课有 6 次一小时的讲座，涵盖理论、方法、架构与实践，还有 5 次两小时的实验课。实验课另有 30 分钟额外教学，就产物、工具和实用技能做简短讲解，其余时间学生亲手测量与实验。课程照例布置阅读材料，包括模块教材的精选章节以及历史与当代研究论文。学生根据课内外实验写一系列实验报告。实验报告旨在打磨科学写作风格，使其适合系统研究。第一次练习会被评分并给出详细反馈但不计入成绩，随后两份报告计入成绩，占最终成绩的 50%。

课程使用三本教材：《The Design and Implementation of the FreeBSD Operating System》第 2 版作为核心操作系统教材；《The Art of Computer Systems Performance Analysis: Techniques for Experimental Design, Measurement, Simulation, and Modeling》教学生如何测量与评估实验；《DTrace: Dynamic Tracing in Oracle Solaris, Mac OS X and FreeBSD》讲解 DTrace 系统的用法。

如今许多课程都在虚拟机技术上教学，我们却认为让学生获得性能测量的经验很重要。我们没有置办一屋子服务器，而是决定用基于 ARM 系列处理器的新式廉价嵌入式板卡来教学。

![图 2. DTrace 是课程教学法的关键一环——学生跟踪内核与应用以理解其性能行为；还须在较高层面理解 DTrace 如何工作，才能推断“探针效应”对测量的影响](../png/2016-0304/teaching-operating-systems-with-freebsd-through-tracing-analysis-experimentation-02.png)

最初我们想用 Raspberry Pi，它流行、便宜，设计它的正是这门课最早开讲的大学。可惜当时能买到的 RPi 硬件上没有合适的性能计数器支持——芯片设计之初就漏掉了一项特性。RPi 出局后，我们选了 BeagleBone Black。它围绕 1 GHz、32 位 ARM Cortex A-8 构建，是一颗带 MMU 和 L1/L2 缓存的超标量处理器。每位学生都有一块这样的板子做实验。BBB 通过 USB 提供串口控制台和网络。我们提供装有软件镜像的 SD 卡，作为学生实验的基础。镜像里有 FreeBSD 操作系统、DTrace、板载 CPU 性能计数器支持，还有一组自定义微基准。基准用于实验课，覆盖 POSIX I/O、POSIX IPC、TCP 网络等领域。

![图 3. 学生不仅学习 UNIX “进程”的抽象概念，还要理解这一路数十年来的演进：动态链接、多线程，以及 FreeBSD 的“jemalloc”等当代内存分配器](../png/2016-0304/teaching-operating-systems-with-freebsd-through-tracing-analysis-experimentation-03.png)

## 八周，三段

八周课程分三大段。第一、二周广泛介绍操作系统内核与跟踪。我们希望学生对自己所用的系统、对将要使用的工具有个感觉。这两周里，学生接到第一个实验：考察 POSIX I/O 性能。I/O 性能用我们提供的合成基准测量，学生在固定总大小、可变缓冲区大小下考察文件块 I/O。传统观点认为，增大缓冲区会减少系统调用、提升整体性能，但学生会发现并非如此。缓冲区增大，工作集先溢出末级缓存，性能停止增长；随后又超过超级页大小，页面错误需要额外清零内存，性能反而明显下降。

第二段覆盖第三到第五周，专讲进程模型。进程模型几乎是所有现代编程系统的基础，是我们希望学生在课程中乃至日后自己做研究时能够理解和探究的核心内容。学习进程模型的同时，学生也第一次接触微架构测量实验，展示 IPC 对 L1、L2 缓存的影响。这个微架构实验是第一个计入最终成绩的实验。

课程最后一段讲网络，具体是传输控制协议（TCP）。第六到第八周，学生接触 TCP 状态机，并测量延迟对数据传输带宽的影响。

## 挑战与改进

研究生课程已在剑桥开过两轮，我们也联系了其它大学，商谈采用我们制作的教材。教学过程中，我们发现许多行之有效的做法，也发现一些需要克服的挑战，以便进一步打磨教材。我们可以确认，跟踪是教授复杂系统的极佳方式：学生交来了全面而扎实的实验报告与分析，这正是课程的总目标。学生能用缓存命中率与系统调用率的对比来解释 IPC 性能；能从跟踪输出画出 TCP 时间序列图，以及 TCP 状态机的图形版；他们的报告对有趣的现象给出了真正的解释，包括探针效应、超级页、DUMMYNET 定时器效应，甚至 DTrace 的缺陷。用嵌入式板卡平台的尝试相当成功——多数实验在虚拟机上根本做不了。

总体来说，实验难度合适，但实验问题太多导致报告不够聚焦——第二轮教学已针对这一点做了调整。

技术方面，我们本该统一选定 R、Python 或 iPython Notebook 中的一种供学生做实验评估与撰写报告。工具太多，每种都有小毛病，全都得解决，拖慢了学生的进度。第一次开课时还撞上若干平台问题，包括 USB 目标端问题、ARMv7 上的 DTrace 缺陷，以及 ARMv7 上 DTrace 只支持 4 个参数的限制。

![图 4. 课程第 3、4 个实验要求学生用 DTrace 跟踪 TCP 状态机与拥塞控制，并用 FreeBSD 的 DUMMYNET 流量控制设施模拟延迟对 TCP 行为的影响](../png/2016-0304/teaching-operating-systems-with-freebsd-through-tracing-analysis-experimentation-04.png)

## 面向从业者教学

教从业者与教大学生有几处不同。第一，可以假定他们有更多背景，包括一些编程知识以及 Unix 使用经验。第二，从业者往往带着真实问题来，这让他们更专注、更投入课程作业。当然不能什么都假定，多数学生没接触过内核内幕，对边角情形也谈不上深入理解。

从业者课程的目标，是让人熟悉将要使用的工具（包括 DTrace），并掌握应对自身问题的实用技巧。过程中我们会讲解操作系统如何工作，消除他们对“永远搞不懂它”的恐惧。与流行看法相反，教育的本意正是消除学生对某个主题的恐惧，让他们能更充分地欣赏、更深入地学习。

从业者课程目前是两个 8 小时的整天，平台是学生自己的笔记本或虚拟机。这门课最早在 AsiaBSDCon 2015 和 AsiaBSDCon 2016 讲授，下一站是 BSDCan 2016。

与研究生课程一样，这门课也分成若干节，叙事弧线大致相同。我们从几条简单却强大的 DTrace“单行命令”入手。DTrace 单行命令就是一条命令，却能给出有趣的结果。

下面的例子是一条单行命令，运行时显示系统上每一次名字查找：

```sh
dtrace -n 'vfs:namei:lookup:entry \
{ printf("%s", stringof(arg1));}'
```

```sh
CPU     ID FUNCTION:NAME
2  27847 lookup:entry /bin/ls
2  27847 lookup:entry /libexec/ld-elf.so.1
2  27847 lookup:entry /etc
2  27847 lookup:entry /etc/libmap.conf
2  27847 lookup:entry /etc/libmap.conf
```

主要模块与大学课程类似，涵盖锁、调度器、文件与文件系统，最后是网络。教材这样切分：每节一小时讲座之后跟 30 分钟实验，学生在笔记本的虚拟机上修改讲座示例，或解决指定问题。与能接触硬件的课程不同，这里学生不做 **hwpmc(4)** 性能测量，因为结果不可靠，也没什么参考价值。

从业者课程讲过几轮后，我们学到一些东西。最令人意外的或许是课堂真的把学生调动起来了。实验时在教室里走动，我们没看到一个人查邮件或刷社交媒体——他们真在解题。学生常常给出新颖的解法，而这时他们接触 DTrace 才几个小时。这些解法有趣到我们在下一节里反过来用作了教学材料。最后一点从一开始就很明显：把预装好的虚拟机交给学生，能大幅缩短开课准备时间，大家直接专注于手头任务，而不是折腾自己的环境。FreeBSD 项目每次发布都为流行的虚拟机系统提供镜像，所以让学生在课前预载虚拟机，或到现场时发一个 U 盘，都很方便。

## 全部上线！

这些课程整体上很成功，于是我们决定用宽松的、类似 BSD 的出版许可把所有教材放到网上。主页在 <http://www.teachbsd.org>，我们的 GitHub 仓库收录研究生与从业者课程的全部教学材料，地址是 <https://github.com/teachbsd/course>。你可以 fork 材料自用，也可以就新特性或内容中的缺陷给我们发拉取请求。欢迎你对课程提出反馈和改进建议——如果你正用它教学，也请告诉我们！

---

**George V. Neville-Neil** 以编写网络与操作系统代码为乐，也为生。他还讲授与编程相关的各类课程，兴趣包括代码探秘、操作系统、网络与时间协议。他与 Marshall Kirk McKusick、Robert N. M. Watson 合著了《The Design and Implementation of the FreeBSD Operating System》。十多年来，他一直以 Kode Vicious 的专栏为人所知。他在马萨诸塞州波士顿的东北大学获得计算机科学学士学位，是 ACM、Usenix 协会和 IEEE 的成员。他热爱骑行与旅行，现居纽约市。

**Robert N. M. Watson** 博士是剑桥大学计算机实验室系统、安全与架构方向讲师，FreeBSD 开发者、核心团队成员，FreeBSD 基金会董事会成员。他领导多个跨层研究项目，涵盖计算机体系结构、编译器、程序分析、程序变换、操作系统、网络与安全。近期工作包括 Capsicum 安全模型、用于 Junos 和 Apple iOS 等系统沙箱化的 MAC 框架，以及 FreeBSD 网络栈中的多线程。他是《The Design and Implementation of the FreeBSD Operating System》第 2 版的合著者。
