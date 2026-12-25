# FreeBSD 时间轴

- 原文：[FreeBSD Timeline](https://freebsdfoundation.org/wp-content/uploads/2023/06/FreeBSD_timeline.pdf)

![FreeBSD 30 年时间轴海报](../png/2023-0506/freebsd-timeline-01.png)

海报按时间顺序排出了 FreeBSD 的前史与大事。下面按海报条目整理成文字，年份取自条目自身的表述。

**1962 · 分时操作系统（Timeshare OS）**：20 世纪 60 年代初，分时系统开始出现，最早之一是用于 Atlas 品牌计算机的 Atlas supervisor（由英国曼彻斯特项目设计）。那个年代说“分时”，意思往往是两个人共用同一套系统，常常要排一张逐小时的时刻表，轮流接管计算机。

**1964 · Multics**：Multics 的初始规划与开发于 1964 年在马萨诸塞州剑桥启动。最初是由 MIT（Fernando Corbató 主持的 Project MAC）、通用电气和贝尔实验室共同领导的项目，该系统在专为它设计的 GE 645 计算机上开发；第一套完整系统于 1967 年 1 月交付 MIT。

**1969 · Unix**：在贝尔实验室退出 Multics 项目之前，Dennis Ritchie 和 Ken Thompson 已领略到 Multics 的潜力。他们从贝尔实验室法务部门争取到经费，购置了一台更强的 PDP-11/20。1969 年，Ken Thompson、Dennis Ritchie 等人开始开发一个充分利用这台更强计算机全部能力的新程序，名为 Unics（Uniplexed Information and Computing Service）。

**1972 · Unix 代码改用 C**：Dennis Ritchie 觉得他们需要一种面向 UNIX 的高级汇编器，语句能对应两三条指令，由此开发出 C 语言。UNIX 第四研究版用 C 重写，从此可移植，永久改变了操作系统的历史。

**1974 · Unix 走进加州大学伯克利分校**：1974 年，加州大学伯克利分校的 Bob Fabry 教授从 AT&T 取得 UNIX 源码许可。他 1973 年在 ACM 操作系统原理研讨会上见过 UNIX 4，很想把它引入学校。计算机系统研究组开始修改和改进 AT&T Research Unix，并把改版称为“Berkeley Unix”或“BSD”。

**1978 · 1BSD 发布**：Berkeley Software Distribution（1BSD）基于 UNIX 创建。1BSD 是 Version 6 Unix 的附加组件，本身并非完整的操作系统。这一版约发行了 30 份。

**1979 · 2BSD 发布**：第二版 BSD（2BSD）于 1979 年 5 月发布，包含 1BSD 软件的更新版本，以及 Bill Joy 的两个新程序——vi 文本编辑器（ex 的可视版）和 C shell，二者在 Unix 系统上沿用至今。这是 Bill Joy 为 PDP-11 做的最后一个 BSD 版本，约发出 75 份。

**1980 · DARPA 资助**：1980 年初，DARPA 在寻找一款能协助当时军事项目的操作系统。Bill Joy 一篇论述 UNIX（尤其是 BSD）能力的论文引起他们注意，1980 年 6 月起开始资助伯克利的工作。

**1983 · 4.2BSD 发布**：正式的 4.2BSD 于 1983 年 8 月发布。它是 Bill Joy 1982 年离开、联合创办 Sun Microsystems 之后发布的第一个版本；也是 BSD 守护进程吉祥物首次登场——John Lasseter 的这幅画出现在 USENIX 分发的印刷手册封面上。这一版发行了 1000 多份，装遍大量计算机。

**1988 · 4.3BSD-Tahoe**：随着开发者逐渐离开老化的 VAX 平台，4.3BSD-Tahoe 面向 Power 6/32 平台（TAHOE）发布。这一版很有价值，因为它在 BSD 中把依赖机器的代码与不依赖机器的代码分离开来，改善了系统日后的可移植性。

**1991–1992 · 386BSD 与 Net/2**：Keith Bostic 发起一个项目，不使用 AT&T 代码重新实现大部分标准 Unix 工具，成果是 Networking Release 2（Net/2）——一个几乎完整、可自由分发的操作系统。Net/2 是两个移植到 Intel 80386 架构的 BSD 的基础：William Jolitz 的免费 386BSD，以及 Berkeley Software Design（BSDi）的专有 BSD/386（后改名 BSD/OS）。386BSD 本身寿命不长，却成了随后启动的 NetBSD 与 FreeBSD 项目的初始代码库。

**1992–1994 · USL 诉讼**：BSDi 很快与 AT&T 的 Unix System Laboratories（USL）子公司陷入法律纠纷，后者当时持有 System V 版权和 Unix 商标。USL 诉 BSDi 于 1992 年提起，导致 Net/2 被禁发。诉讼于 1994 年 1 月和解：伯克利发行版 18,000 个文件中，只有 3 个必须移除，70 个被修改以显示 USL 版权声明。

**1993 · FreeBSD 诞生**：386BSD 的开发进展缓慢，在一段无人过问之后，一群 386BSD 用户决定另起炉灶创建 FreeBSD，以便让操作系统持续更新。1993 年 6 月 19 日，项目选定了 FreeBSD 这个名字。第一个版本于 1993 年 11 月发布。

**1994 · FreeBSD Ports**：FreeBSD Ports 与软件包集合为用户和管理员提供了简单的软件安装方式。Ports 如今收录 34,000 多个 Port；它始于 1994 年，Jordan Hubbard 把为软件包安装套件“Makefile”配套的“Port make 宏”提交进 FreeBSD CVS 仓库。

**1994 · ipfw**：ipfirewall 包过滤器随 FreeBSD 2.0-RELEASE 引入，“首个匹配”式防火墙自此成为 FreeBSD 的标配。ipfw 还曾作为 Mac OS X 的内置防火墙。

**1996 · FreeBSD 2.1.5 发布**：FreeBSD 2.1.5 于 1996 年 8 月发布，很快在互联网服务提供商（ISP）和商业社区中流行起来。这一版对 FreeBSD 而言是重大成功。

**1998 · soft updates**：FreeBSD 于 1998 年 5 月采用了 soft updates。它通过跟踪并强制更新之间的依赖关系，即使断电也能保持文件系统元数据的完整性。

**1998 · FreeBSD 3.0-RELEASE**：1998 年 10 月 16 日宣布，为 i386 带来最初的对称多处理（SMP）支持，并默认使用通用访问方法（CAM）处理 SCSI。

**1998 · FreeBSD 2.2.8-RELEASE**：1998 年 11 月 29 日发布，比 3.0 晚一个月。FreeBSD 2 的最后一个分支同时包含 sendfile 和 dummynet，这两项关键特性延续到后续版本。

**1999 · 首届 BSD 会议**：第一届 FreeBSD 会议 FreeBSDCon'99 在加州伯克利举行，来自世界各地的 300 多名开发者与用户参加，是操作系统普及度与影响力的重要里程碑。

**2000 · FreeBSD Jail**：Jail 机制于 2000 年初出现，是操作系统级虚拟化的一种实现，允许把一套 FreeBSD 系统划分成若干独立的小系统或“Jail”。这让系统管理员在保障安全、优化 FreeBSD 系统方面有了更大的施展空间。

**2000 · FreeBSD 4.0-RELEASE**：2000 年 3 月 14 日宣布，带来一大批新特性与工具：基于 KAME 代码的早期 IPv6 支持与 IPsec、OpenSSH、accept() 过滤器，以及带基本 802.11b WiFi 支持的 **wi(4)**。

**2000 · FreeBSD 基金会成立**：2000 年 3 月 15 日由 Justin Gibbs 创立，是美国的 501(c)(3) 注册非营利组织，致力于支持 FreeBSD 项目、开发与社区。资金来自个人与企业捐赠，用于资助开发者开展特定工作、购置硬件与网络基础设施，以及为开发者峰会提供差旅补助。

**2000 · kqueue(2)**：它作为 select/poll 的创新替代，随 FreeBSD 4.1-RELEASE 于 2000 年 7 月 27 日引入。这个可扩展的事件通知接口启发了 Linux 的 epoll()。

**2000 · 首届核心团队选举**：此前存在一个自我推选的核心团队，首次核心团队选举于 2000 年 9 月举行，选出 9 名成员，此后每两年选举一次。

**2001 · EuroBSDCon**：EuroBSDCon 2001 于 2001 年末在英国布莱顿举行。随着社区在全球扩张，EuroBSDCon 旨在汇聚使用、开发 BSD 操作系统家族的用户与开发者。

**2003 · FreeBSD 5.0-RELEASE**：开发近 3 年，备受期待，引入了先进的多线程内核，从而带来更好的 SMP 支持。

**2004 · amd64 磁盘镜像**：5.1 中先有实验性构建，5.2-RELEASE 正式加入 amd64 支持，成为首个 Tier-1 64 位平台。

**2004 · 首届 AsiaBSDCon 与 BSDCan**：继 EuroBSDCon 成功之后，首届 AsiaBSDCon 于 2004 年 3 月 12 日开幕，首届 BSDCan 紧随其后于 5 月 13 日举行。FreeBSD 社区壮大，对全球 BSD 会议的需求也随之增长。

**2004 · libarchive**：libarchive 最初为 2004 年末发布的 FreeBSD 5.3 开发，是一个提供多种归档格式流式访问的 C 编程库。

**2005 · 首任执行总监**：Deb Goodkin 于 2005 年加入基金会，出任首任执行总监。此前她在数据存储设备的市场、销售与开发领域工作了 20 多年。

**2006 · PF 移植**：原本为 OpenBSD 设计的 Packet Filter 被移植到 FreeBSD，随 5.3-RELEASE 提供。

**2005 · jemalloc**：2005 年 Jason Evans 开发了内存分配器 jemalloc。差不多同时，FreeBSD 正需要可扩展的 SMP 分配器，Evans 便把 jemalloc 集成进 FreeBSD 的 libc，随后改进了它的可扩展性与碎片行为。

**2005 · ZFS**：2005 年 Sun Microsystems 也在开发新文件系统，其成果 ZFS 集文件系统与逻辑卷管理器于一身，可扩展，并有大量数据保护与压缩能力。ZFS 于 2008 年初加入 FreeBSD 树。

**2005 · 谷歌编程之夏（GSoC）**：基金会在 GSoC 首年就开始参与。GSoC 让新开发者有机会参与当前的开源编码项目，许多学生结业后成为 FreeBSD 提交者。

**2005 · 新 FreeBSD 徽标**：举办了一场徽标设计竞赛，最终 Anton K. Gural 设计的现用徽标胜出。

**2005 · FreeBSD 6.0-RELEASE**：2005 年 11 月 4 日发布，是首个向 **sys/arm/arm** 提交代码的版本，带来 32 位 Arm 支持；802.11 WiFi 支持升级，加入更多高级功能；并通过引入 **libthr(3)** 及进一步的内核改动，加入 1:1 用户级线程。

**2008 · FreeBSD 7.0-RELEASE**：当时担心 ULE 调度器来不及就绪，7.0 便把它作为内核可调参数提供；它在下一个稳定版成为默认调度器。7.0 还加入 SCTP，并在网络、音频与 SMP 性能方面带来大量更新。

**2008 · CVS 迁至 Subversion**：项目从一开始用 CVS 管理源码、Ports 与文档，并在 CVS 周围搭了 cvsup、CVSWeb 等基础设施。日子一久，CVS 显出局限，项目从 2008 年 5 月起把源码仓库迁往 Subversion。

**DTrace**：Sun Microsystems 为实时排查生产系统上的内核与应用问题而开发了 DTrace。该程序最初为 Solaris 开发，后来成为 FreeBSD 的标准组成部分，FreeBSD 对其提供完整支持。

**2009 · FreeBSD 8.0-RELEASE**：2009 年 11 月 11 日宣布，带来 XEN domU 支持、虚拟化网络栈（VNET）、透明超级页、改进的 ZFS 支持，以及支持 USB 3.0 的新 USB 栈。

**Capsicum**：Capsicum 是轻量级的操作系统能力与沙箱框架，可用于应用程序隔舱化，把大型软件拆分为相互隔离的组件，并限制软件漏洞的影响。它由剑桥大学开发，在 FreeBSD 9.0 中作为可选特性首次提供，在 FreeBSD 10.0 中成为默认特性。

**Clang / LLVM**：LLVM 项目汇集了模块化、可复用的编译器与工具链技术。Clang 项目为 LLVM 提供 C 语言前端与工具基础设施。这些程序目前是 FreeBSD 的编译基础设施。

**2012 · FreeBSD 9.0-RELEASE**：2012 年 1 月 12 日发布，包含新安装器 bsdinstall，关键特性还有 soft updates journaling（SUJ）、NFSv4 与模块化拥塞控制。索尼也基于这一版开发 PlayStation 4 的操作系统（Orbis OS）。

**2012 · CHERI**：2012 年剑桥大学开始开发 Capability Hardware Enhanced RISC Instructions（CHERI），这是早期 Capsicum 项目的延伸。CHERI 把 Capsicum 的混合能力模型搬进 CPU 架构，允许在进程地址空间内做细粒度隔舱化，同时继续支持现有软件设计。

**2013 · OpenZFS 项目启动**：OpenZFS 是 OpenSolaris 的衍生物。2013 年 9 月 17 日，OpenZFS 项目宣布 OpenZFS 是 ZFS 的后继，并成立正式社区以继续开发与支持。

**Poudriere**：Poudriere 利用 Jail 测试 Port，后来也用于构建 FreeBSD 镜像，它被加入了 Ports 树。

**2014 · FreeBSD 10.0-RELEASE**：2014 年 1 月 20 日宣布，带来一大批新特性与工具。10.0 随 **pkg(7)** 提供并转向 pkgng，用户从此不必手动编译 Port；还包含 FUSE 实现、支持 target（服务端）与 initiator（客户端）的高级 iSCSI、VirtIO 驱动、bhyve 管理程序，以及 amd64 上的 UEFI 支持。

**2014 · 第一期《FreeBSD Journal》**：首期于 2014 年 1/2 月刊发行，聚焦 FreeBSD 10。

**2016 · FreeBSD 11.0-RELEASE**：2016 年 10 月 10 日宣布，包含无线网络的诸多改进和 UDP-lite 的整合；最重要的是加入 aarch64（arm64）支持，最初列为 tier-2 架构。

**2018 · 首届“FreeBSD Day”**：“FreeBSD Day”是每年的庆祝活动，纪念 FreeBSD 的开创性与持续影响。

**2018 · FreeBSD 12.0-RELEASE**：2018 年 12 月 11 日发布，改进了对 AMD CPU 的支持，并大幅升级现代显卡支持。RISC-V 这一开放指令集架构也在支持之列。

**2021 · Git 迁移完成**：2021 年 4 月 6 日，从 Subversion 到 Git 的迁移完成。这一进程始于 2019 年 5 月，当时 DevSummit 上成立了 Git 工作组。

**2021 · FreeBSD 13.0-RELEASE**：AArch64 自 FreeBSD 11 起获得支持，在 13.0-RELEASE 中升为 Tier-1，是首个达到此级别的非 x86 平台。13.0 还包含内核 TLS offload、clang 与 LLVM 的升级，以及废弃库与工具的移除。

**2023 · FreeBSD 迎来 30 岁**：FreeBSD 是用来驱动现代服务器、桌面与嵌入式平台的操作系统，庞大的社区持续开发它三十多年。它在网络、安全与存储方面的先进特性，使 FreeBSD 成为许多最繁忙的网站以及最广泛部署的嵌入式网络与存储设备的首选平台。
