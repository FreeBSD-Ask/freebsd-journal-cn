# EuroBSDCon 2023

- 原文链接：[EuroBSDCon 2023](https://freebsdfoundation.org/our-work/journal/browser-based-edition/development-workflow-and-ci/eurobsdcon-2023/)
- 作者：**Olivier Certner**

![会议报告配图](../png/2024-0304/eurobsdcon-2023-01.png)

去年 9 月，我有幸前往葡萄牙科英布拉，参加一年一度的欧洲 BSD 技术大会 EuroBSDCon。

葡萄牙我去过几次——波尔图附近的杜罗河谷、波尔图市区、里斯本——却一直没机会了解科英布拉。这座城市在近千年前曾是葡萄牙王国的首都，如今是重要的文化中心，也是因大学而闻名的活力之城，那里的大学是世界上最古老的大学之一。所在地区人口在葡萄牙排第三，人均收入位居全国前列。科英布拉市区地势起伏，当地人称“Baixa”，满是壮丽的古建筑，尤其是大学的历史建筑。会场离老城只有几分钟路程，即便行程紧凑的与会者也能瞥见这座迷人中世纪城市的建筑与气息。

能与众多开发者当面交流，令我十分兴奋，这方面我的运气也特别好。我参加的演讲和报告都很精彩。下面依据我的个人笔记作简要回顾，希望能勾起你的兴趣。多数演讲的幻灯片见大会网站 <https://2023.eurobsdcon.org/slides/>，录像见 EuroBSDCon 的 YouTube 频道。

## FreeBSD 开发者峰会

多亏 FreeBSD 基金会的 Joseph Mingrone，我作为新签约的通用开发者受邀参加了周四、周五的开发者峰会。在开场自我介绍环节，约 30 人介绍了自己以及与本项目的渊源。其中近半数我早已知名，有几位的视频或电话会议我见过，但从未与任何一位当面接触。奇怪的是，2017 年巴黎 EuroBSDCon 是我此前参加过的唯一一次 BSD 大会，我却记不起在那里见过他们中的任何人。说到这里，我要向 Jean-Sébastien Pédron 补一句迟到的致谢：正是他在那次大会上花时间把我介绍给了不少人。

基金会来了一个不小的团队，Netflix 和 Beckhoff 也派了代表，此外还有若干自由开发者、教职人员，以及白天并不做 FreeBSD 相关工作、却在社区里相当活跃的专业人士，例如元老之一、EuroBSDCon 基金会成员 Guido van Rooij——感谢他的热情欢迎。

第一场是基金会及其在研项目的汇报：改进安装器（Pierre Pronchéry）、Wi-Fi 支持（Bjoern Zeeb、En-Wei Wu）、RISC-V 支持（Mitchell Horne）、bhyve（John Baldwin、Mark Johnston）、修复紧迫的安全问题（John Baldwin）、用 SIMD 重写 libc 的字符串函数（Robert Clausecker）、实现 SU+J 快照（Kirk McKusick）、改进 CI 并修 Ports（Moin Rahman）、让 FreeBSD 成为 Cloud-Init 平台（Mina Galić）、在基本系统中导入 OpenSSL 3（Pierre Pronchéry）、修复 **rtprio(2)** 并理顺应用层与内核内部的调度优先级（由我本人负责，撰文时仍在进行中）。说实话我记不全所有项目，如有遗漏请见谅；感兴趣的读者可查阅基金会博客（<https://freebsdfoundation.org/blog>）与开发者峰会的 wiki 页面（<https://wiki.freebsd.org/DevSummit/202309>）。

随后是 Justin Gibbs 的主题演讲，畅想未来 30 年（你一定知道，FreeBSD 去年刚满 30 岁）。他回顾自己参与项目技术与基金会创建的经历，主旨是鼓励“先试，才谈得上成功”的态度，并向所有人发问：“如果不怕失败，你会做什么？”这引发了与会者的交流，许多想法被摆上桌面，包括：

- 成为智能手机、物联网及各类移动计算的操作系统。
- 成为运行 AI 负载的最佳操作系统。
- 成长为一个能互相扶助的大群体（导师制、教学）。
- 让预算有限的 20 岁以下年轻人也能在廉价硬件上装上 FreeBSD。
- 做一个点选式的 Jail 部署系统，替代 Docker。
- 传播上游优先的文化，说服相关企业认识到这符合自身利益，让它们允许资深开发者更多地参与社区。
- 加强 CI 与自动化回归测试，总之要更多测试。

这份清单由我归纳，若有遗漏或误解，还请见谅。

接着 Sergio Carlavilla Delgado 展示了他正在做的新项目网站，并请大家反馈。活动后约一个月，一个更成熟的首页通过邮件列表发布，看到它的进展以及它与现有网站的差距，实在令人振奋。

基金会合作伙伴与研究主管 Greg Wallace 主持了一场 SWOT（优势、劣势、机会、威胁）讨论，同样碰撞出大量想法。全部罗列于此篇幅过长，Greg 已整理成文档，可在 <https://wiki.freebsd.org/DevSummit/202309> 查阅（向下找到 “community SWOT” 一行，附有 PDF）。

之后是一场意外的演讲：Jordan Hubbard 出现。如果我没记错，他“碰巧”在科英布拉附近待了几天（这真能信吗？）。我记得那既是对项目历史的精彩勾勒，也聚焦于他从自身角度（他在 NVIDIA 工作）看当前要紧的事，以及他认为 FreeBSD 应当积极拥抱的方向。我只记了几笔，恐怕难以还原其精彩，大意如下：AI 如今就是“那个”市场，正如当年的网络与移动。AI 中任何有意义的工作都无法在单块 GPU 上完成，更不可能在单个节点上完成。因此通信速度至上。CPU 与 GPU、CPU 与 DPU 之间的直接通信必须由内核支持。UCX（见 openucx.org）是 Infiniband verbs 的后继。此外，AI 推理将发生在边缘。

第一晚我先是和 Ruslan Bukin 聊天，起初聊他最初的 FreeBSD RISC-V 移植，后来转到各种非技术话题，比如特殊的（多为低脂的）饮食，以及法国工程在自行车零件上的高质量。聊着聊着，我竟被拉去了 Netflix 的晚餐，同桌有 Jonathan Looney、Warner Losh、Gleb Smirnoff、John Baldwin（当然还有 Ruslan）。我大部分时间都在听他们聊，同时享用美味海鲜。我不知道 Ruslan 是怎么做到的，但非常感谢他把我拽了进去。

第二天以 Bojan Novkovic 的演讲开场，介绍一个实验性的内核基准测试框架“kbench”。它通过标准化若干用例的流程，帮助以多种方式测试内核、检查可复现性、捕捉性能回退，也可作为研究项目的载体。其 Python 脚本从预先组装好的集合中取用、构建并运行基准测试。Bojan 的短期目标是扩充基准集合，并增加更多指标的跟踪（**dtrace(1)**、基于 **libxo(3)** 的工具、**pmc(3)**）。更长远的一步是简化所收集数据的后处理。框架见 <https://github.com/bnovkov/kbench>。

与上一场略有关联的是 Ruslan Bukin 介绍他的硬件追踪框架 **hwt(9)**。它依赖 CPU 内置的专用硬件支持，即 Intel 的 Processor Trace（PT），以及 ARM 的 CoreSight 与 Statistical Profiling Extensions（SPE）。框架内核部分约 3500 行，含调度器与 `mmap()` 钩子、基于 ioctl 的追踪上下文管理、支持 **/dev/hwt** 设备的代码，以及多个后端。**hwt(1)** 可用来选择工作模式、配置地址范围过滤，并执行进程管理与符号查找。CoreSight 是 ARM 最早的技术，每个 CPU 只提供单条数据流。它的后端在源码树 **sys/arm64/coresight** 下，功能完整。支持 Intel PT 的部分代码已有。ARM 公司正在开发 SPE 后端。

话题转到 Ports 与软件包，Michael Reim 介绍了“Ravenports”——John Marino 于 2017 年发起的又一套 Ports 系统的最新形态。Michael 使用它，是因为他在德国一家小型托管公司工作，公司起步于 FreeBSD，如今主要用 Linux。其核心特性包括：高并发构建系统与高度自动化（小规模维护团队所必需）、支持子包与变体（大致相当于 FreeBSD 的 flavor）、多平台支持（各类 BSD、Linux；Solaris 暂停，macOS 已放弃）、自包含（含工具链，基于 GCC，目前是 13.2），并带二进制引导与非常新的软件版本。与 FreeBSD Ports 相比的不足是：目前无法移植到冷门或过时的指令集架构（我猜这与拿不到基于 GNAT 的 Ada 编译器有关）、测试覆盖较浅、Port 数量少得多。

当晚我联系 Joe 询问他的安排，他回信邀我参加 core 团队与基金会会议的后续晚餐。席间我与基金会的 Deb Goodkin、Greg Wallace、Li Wen-Hsu、Ed Maste，以及 core 团队的 Mateusz Piotrowski 交谈，他们都非常友善热情。

## 大会正篇

EuroBSDCon 基金会 CTO（这里读作“首席吐槽官”）Henning Brauer 以幽默、亲切的方式开场，并给出了实用的信息：哪里取饮料、各房间与功能区怎么走。他引出了 Paula Alexandra Silva 的主题演讲“推动变革：在计算机科学中拥抱性别多样性”。

第一场技术演讲是 John Baldwin 的 FreeBSD 项目中的 NVMe over Fabrics（NVMe-oF）。这项技术旨在让 NVMe 接口（更高并行度、更低延迟）也能用于并非物理直连本机的设备，而是通过 TCP、RDMA 或光纤通道访问的设备。由于一个我已记不清的原因，我遗憾地错过了大纲部分。只能根据笔记勉强整理如下要点，或许仅供参考。FreeBSD 的实现采用三层设计，中间是处理 capsule（数据缓冲区）的传输抽象层。得益于此，你只需分配一个队列对，无需操心传输细节。用户态库 libnvmf 以简洁和便于调试为设计目标（非线程安全、对套接字做阻塞 I/O），提供了 TCP 实现。还有部分功能的用户态实现：主机侧（nvmfdd，对远端控制器上的单个 namespace 做 I/O）与控制器侧（支持多个 namespace，后端可以是文件、字符设备或内存缓冲区）。内核数据路径同样镜像这套传输抽象，但为性能改用异步回调而非阻塞。**nvmf(4)** 是内核内的 Fabrics 主机端，它创建 **/dev/nvmeX** 设备（这样 **nvmecontrol(8)** 就能用），并支持通过 CAM 访问磁盘（**/dev/ndaX**）。后续工作是加入内核内控制器、支持 RDMA 与光纤通道，并为 TCP 队列对加上 TLS 保护。当前代码见 <https://github.com/bsdjhb/freebsd.git> 的 nvmf2 分支。此工作由 Chelsio 赞助。

接着我去听 Kristof Provost 讲 **if_ovpn(4)**，很高兴发现，尽管如今 Wireguard 风头正劲，仍有人在改进 OpenVPN 的性能。**if_ovpn(4)** 是干净实现的内核内 OpenVPN 客户端，只支持部分功能：仅提供 AES-GCM 与 ChaCha 两种加密算法（其余都太老），不支持二层网络（以保持内核接口简单），且仅支持 UDP（支持 TCP 需要多得多的功课）。用户态处理控制通道，内核处理数据通道。两者共用一个套接字，连接建立时把它的文件描述符传给内核。内核把无法识别的（即控制类）数据包上交用户态。用户态通过 **ioctl(2)** 与 **nvlist(9)** 驱动内核，以便扩展（Linux 用 netlink，而本工作进行时 netlink 尚未集成进 FreeBSD）。密钥轮换分两阶段：先声明新密钥，稍后切换，期间流量不中断。vnet 对测试帮助很大（见 **/usr/tests/sys/net/if_ovpn**）。**if_ovpn(4)** 数据通道卸载（DCO）的性能在 Netgate 4100 上测过：配合 QAT（Intel QuickAssist 技术）卸载可达 1Gbit/s，配合 AES-NI 约 750Mbit/s，纯软件加密约 210Mbit/s；作为对比，OpenVPN 走 if_tun 但用 AES-NI 加密约 210Mbit/s。开发由 Netgate 赞助。

午餐时因天气关系，大家聚在室外一处类似凉廊的地方拍合影，这成了大量闲聊的绝佳由头，还出现了意外的亮点：EuroBSDCon 基金会的 Katie McMillan 穿着一件别致的 T 恤，戏仿 AC/DC 某张著名专辑封套，上书“UNIX, Highway to Shell”。随后闲聊与技术讨论在大学餐厅继续。

下午场对我而言始于 Hiroki Sato 关于 USB DbC（Debug Capability）的演讲。串口控制台让调试固件或早期启动成为可能，但现代硬件没有串口，服务器上只剩 BMC（基板管理控制器）这类传统接口。USB 取代了所有这些传统接口，却不允许两台主机直连，必须采用分层星形拓扑。因此 USB 调试的做法，是把主机（“目标主机”）的一个端口变成由调试主机管理的 USB 设备。同类调试技术还有 IEEE 1394（FireWire，已过时），它支持点对点与物理内存访问（见 **dcons(4)**）；以及 USB 2.0（见 EHCI 规范），但需要特殊的转发硬件。调试主机上，普通的 USB 3 协议栈就够了。目标主机上，新增的实验性驱动 **udbc(4)** 把该端口当作设备来管理，用于简单的串口通信。它不需要完整 USB 协议栈，只需管理两条 USB 管道上的 TRB（Transfer Request Block）环形缓冲；DbC 的设计定位就是承载更复杂的调试协议（如 JTAG、Intel DCI）的简单传输层。物理上需要一根 A 对 A 的 USB 3.0 交叉线，根集线器的所有端口中只有一个能切换为对调试主机呈现设备身份。代码与安装镜像见 <https://people.allbsd.org/~hrs/FreeBSD/udbc/20230915>。待收集足够的兼容性反馈后会提交补丁。本工作不含任何 x86 专有内容，移植到其他 BSD 应当容易。**udbc(4)** 还可扩展为模拟其他类型的 USB 设备（例如大容量存储设备）。

接下来我去听 Warner Losh 讲用 LinuxBoot 配合 loader.kboot 引导 FreeBSD。这里不展开细节，因为演讲信息密集，且幻灯片已公开。LinuxBoot 由谷歌于 2017 年发起（当时叫 NERF），目标是提供统一的引导环境，并在很大程度上摆脱 UEFI。它让一个底层引导加载器只把机器初始化到足以启动 Linux 的程度，再由 Linux 运行脚本，通过 `kexec()` 决定最终引导什么。它周边有个很好的社区。底层引导加载器可以是 UEFI（PEI）、coreboot romstage、U-Boot SPL 或 Slim bootloader。本演讲只涉及 UEFI 及其 EDK2 实现——LinuxBoot 把它裁剪到只剩 PEI（Pre-EFI Interface，负责初始化内存、时钟等底层细节）与运行时服务。采用 LinuxBoot 后，设备驱动只需写一次，且是为 Linux 而非 UEFI DXE 而写，好处不少：上市更快，启动往往更快，安全性更强（贡献者十万计，而 Grub/EDK2 只有一两百）。FreeBSD 需要移植到 LinuxBoot 有几个理由。在 amd64 与 aarch64 上，内核启动需要内存映射之类的元数据，其中一些由系统固件（BIOS、UEFI）提供，而内核不一定能访问。这些数据通常由我们的 **loader(8)** 准备，因此第一步是把它移植为 Linux 二进制，并加入“stand”设备以便从其中访问宿主资源。此外，Linux 已通过 UEFI 的 `SetVirtualAddressMapping()` 设好虚拟地址映射，而该调用只能进行一次。这要求改动 FreeBSD 内核以支持非平凡的虚拟地址到物理地址映射（aarch64 上还有 GICv3 中断控制器的问题）。这项工作之后，FreeBSD 成为在 x86 与 aarch64 上唯一能在 LinuxBoot 下完整启动的、既非 Linux 也不依赖 GRUB 的 UEFI 操作系统。

第一天最后一场是 Toshaan Bharvani 讲在 OpenPOWER 上运行 FreeBSD。这是个令人兴奋的架构，机器可用完全开放的固件启动。POWER 上的移植工作正转向小端序，因为许多桌面应用（如 Firefox、JS）在大端架构上无法正常运行。开放固件包括由 skiboot 实现的 OPAL（Open Power Abstraction Loader），它会启动运行 petitboot 引导器的 Linux；也包括 LibreBMC、OpenBMC 等开放 BMC 实现。目前的开发者有 Alfredo Dal'Ava Junior、Leandro Lupori、Andre Fernando da Silva 等。要做的事还很多，欢迎报名！现有硬件仍贵，IBM AC922 开发者机器或 Talos II 入门开发系统约 5000 欧元。也有基于 FPGA 的“软”硬件，如 Microwatt 与 LibreSOC。OpenPOWER HUB 计划（<https://openpowerfoundation.org/hub>）提供多种 OpenPOWER 硬件的使用机会。下一代硬件价格应会好得多：先是 2024 年初的入门级 PowerISA 3.1 机架，随后是工作站（预计 1000 至 1500 美元）、PowerPi! 这类单板计算机（多种版本与代次）、开发者使能平台（或许 500 美元左右）、微控制器系统，以及基于 FPGA 的设备。所以，请来为 BSD 添把力！

当天以一场美好的社交活动收尾。地点离历史中心不远，在蒙德古河对岸一家有超大房间、足以容纳我们所有人的餐厅。我记不清是怎么发生的，很快我就坐在了 John Baldwin 与 Mark Johnston 之间。这两位巨擘一谈技术，听他们说话总是享受。那个夜晚很愉快，丰盛的自助餐旁有许多非正式交谈的机会。最难忘的一幕，是一群身着传统黑色学位服的男子表演“科英布拉法多”（Fado de Coimbra），其感染力根本无法用文字描述。

大会第二天也是最后一天，对我而言始于 Eirik Øverby 讲 Modirum 如何使用 FreeBSD（以及其他开源软件），以及为什么这个社区对他们如此可贵。那些关于 Jail、ZFS 上的 MySQL、`SO_REUSEPORT_LB`、epair 与 relayd 的各式实战故事引人入胜，Eirik 讲得生动活泼。幻灯片见大会网站。

Christos Margiolis 介绍他在 DTrace 上做任意指令追踪的工作，我非常感兴趣。DTrace 是强大的实时调试工具，我用得还远远不够；Christos 为它新增了一个名为 kinst（“kernel instructions”）的提供者。基础的 FDT 提供者（Function Boundary Tracing）只能追踪未被内联的内核函数的入口与返回点。kinst 则能追踪函数中的全部指令、某条特定指令，或内联函数的入口与返回点。选定的探针信息经 **dtrace(1)** 传给 libdtrace，再经 **/dev/dtrace/kinst** 传给 kinst。kinst 随后反汇编该函数，用断点指令覆写目标指令，从而创建所需探针。执行时，断点处理器调用 `dtrace_invop()`，后者调用 `kinst_invop()`。被断点替换的指令仍须执行，才能保证执行结果正确。由于模拟既繁琐又易错，这些指令被复制到一段跳板中，再手动把执行转移过去。此法的主要难点在于 RIP/PC 相对寻址的指令仍须重新编码（amd64）或模拟（arm64、riscv）。内联函数追踪的大部分繁重工作由 libtrace 完成（使用 ELF 与 DWARF 信息）。若探针指向的函数并未内联，kinst 会转交 FBT 处理，以免代码重复。每个内核模块都要检查是否存在内联函数，目前这一过程慢得让人难受。

下午场开始时，我去听 Kirk McKusick 讲 **gunion(8)**。Kirk 很善于清晰、循序渐进地表达想法，看他 YouTube 上的演讲录像便知。他先复习 GEOM 框架，再介绍 **gunion(8)** 这个工具：它在可写磁盘上跟踪对只读磁盘的改动。这类似 **unionfs(5)** 对文件与目录所做的，但层面更低，是块设备上的块。上层磁盘（可写）容量须不小于下层磁盘（只读）。联合的元数据只在联合存在期间有效（目前没有持久化）。**gunion(8)** 提供 create、destroy 命令，以及 revert（丢弃上层磁盘中的改动）与 commit（把上层磁盘的改动写回下层磁盘）。它的用途之一是尝试修复文件系统损坏的磁盘，既不必担心弄得更糟，也无需先做备份：修复失败就用 revert，成功则可 commit 并继续用原盘。**gunion(8)** 还可用来实现简易克隆。实现期间，**gnop(8)** 对测试错误恢复、延迟与乱序 I/O 处理起了关键作用。

当天最后一场，我照旧整天待在“Auditorio”厅，看 Michael Dexter 讲“FreeBSD 应用设备”。他先给出受维基百科启发的软件设备定义：在通用硬件上运行某个应用所需的“刚好够用的操作系统”（JeOS）。演讲有两条主线。第一，说明 FreeBSD 为何适合此任（内置 OpenZFS、Jail、bhyve），以及相对 illumos 或 Linux 的一些优势。“JeOS”在打包基本系统（packaged base）之后或许会更实际，但如今已可通过构建选项排除几乎所有组件，产出几秒内即可启动的可用系统，即“OccamBSD”（见 github.com/michaeldexter/occambsd）。再基于“OccamBSD”制作定制镜像，可用于裸机或管理程序之下。第二，展示 FreeBSD 14.0 引入的一些新特性，借此了解近期进展。

我原本想去听 Mateusz Piotrowski 关于 ZFS 目录扩展的演讲，后来改了计划，与基金会的 Ed Maste 碰面，讨论我手头的项目以及如何推进最新的提交。

我周一早上才离开，所以当晚本打算出门，便问 Mateusz Piotrowski 有什么安排。我被指到一家西班牙小吃店，在那儿遇到 David Cottlehuber，以及一群后来一起吃饭的好心人，包括 Christos Margiolis、Luca Pizzamiglio、Mohamed 和 Peter。最后我和 Peter 等人在一家爱尔兰酒吧待到记不清几点。所幸回程的火车不算太早……

这充实的四天里，我见了许多人，听说了许多出色的技术项目。我如今盼着下一次 BSD 大会，想必你不会意外。如果你还没参加过、又有机会，那就去体验一下，我想你不会后悔。

---

**Olivier Certner** 于 2004 年偶然接触 FreeBSD：当时一次灾难性的系统崩溃毁掉了他的主 ext3 硬盘，他在寻找比 Linux 更可靠的替代品。此后他在一切可能的场合使用它，并私下在系统各处维护小改动约 15 年。他最近开始参与社区与开源开发，目前正着手重做调度优先级（由此产生了 AsiaBSDCon 2024 的一篇论文），已开始分析一些古怪的 OOM 行为，并计划在不久的将来处理一些深层的 VFS 问题，包括重新设计 unionfs。他的大部分公开工作由 FreeBSD 基金会赞助。
