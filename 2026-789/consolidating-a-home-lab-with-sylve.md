# 用 Sylve 整合家庭实验室

- 原文：[Consolidating a Home Lab with Sylve](https://freebsdfoundation.org/our-work/journal/browser-based-edition/production-deployments/consolidating-a-home-lab-with-sylve/)
- 作者：**Sven Rüdiger**

## 面向 FreeBSD 上 bhyve、Jail 与 ZFS 的浏览器管理平面

多年来，我一直在找一条“省事的路”，好在自己的 FreeBSD 服务器上原生跑虚拟机。零件其实都齐了：bhyve 是称职的管理程序，ZFS 有 ZFS 的本事，FreeBSD 的网络栈更不用推销。可要把它们天天凑在一起用，仍然得靠我手工维护的 shell 脚本和配置文件。始终没有一个界面，能安安静静地架在我已有的系统之上，而不试图反客为主。

我在 [bhyveCon 2025](https://bhyvecon.org/) 上看了[关于 Sylve 的演讲](https://www.youtube.com/watch?v=wo4oD5UON30&pp=ygUVIlN5bHZlIiBiaHl2ZUNvbiAyMDI10gcJCaMLAYcqIYzv)，听完当天就试了。当晚，我的一台开发服务器上已经跑起了 Windows 客户机，我还[写了一篇短博客](https://hackacad.net/post/windows-10-on-freebsd-with-sylve/)，主要是因为我实在不敢相信出错的地方竟这么少。

本文讲的是我如何用 Sylve 收拾一个失控的家庭实验室，它为什么契合我原有的 FreeBSD 使用方式，以及我把最后一台独立机器迁上去之后的结果。文末有分步安装指南。

### 我要解决的问题

我的实验室像多数家庭实验室一样长大（只是快了一点），也就是说，没什么计划。多年来我一直把 Home Assistant 直接跑在 FreeBSD 上。它本来没事，直到有一天不行了。大约两年前，每次升级都要为 Python 依赖打一场移植仗，维护它耗费的夜晚越来越多，越来越不划算。Home Assistant 在这方面并不特殊；不少项目实际上只认 Linux 主机，而我悄悄攒下了一小批同样处境的工作负载。

虚拟化是显而易见的解法。我以前摆弄过 bhyve，老实说，问题大多出在我身上，而不是管理程序。手工管理它们很痛苦，vm-bhyve 只帮了一点小忙。我没有硬来，而是绕了个弯：把 Linux 工作负载放到树莓派 CM4 板上，一块板干一件事。这法子管用，但我有了一小排单用途机器，叫作 ComputeBlades。后来 CM5 的支持迟迟不来，这条路的前景就说不清了。

我真正想要的，是把这些 Linux 工作负载拉回自己熟悉的 FreeBSD 主机，连同一台 Intel NUC 上那一两个甩不掉的专有 Windows 工具也一并带回来，而且不丢掉这些年积累的经验。补上这个缺口的，就是 Sylve。

### 为什么 Sylve 适合以 FreeBSD 为先的环境

我最喜欢 Sylve 的一点，是它不想当平台本身。它驱动的一切本来就活在 FreeBSD 的基本系统里。bhyve 负责虚拟化，ZFS 负责存储，网络栈负责管道。Sylve 只管这些部件，通过 Go 后端和 REST API 编排虚拟机、Jail、数据集、虚拟交换机和 DHCP。底下的操作系统原封不动。

这也正是为什么不选 Proxmox 这类东西。Proxmox 是好产品，可用它就意味着放弃 FreeBSD，连同我每天依赖的习惯和肌肉记忆一起丢掉。Sylve 让我保住自己的主机。我在意的功能留在基本系统里，那里的一切都清楚明白。Sylve 只是坐在上面的管理者，就像 Bastille 之于 Jail，我也只希望它做到这一步。我不需要为了一个界面就搬来整套管理程序发行版，ZFS 快照和复制仍然是原汁原味的 ZFS，而不是埋在厂商抽象层底下的东西。

### 初印象与早期开发

我很早就用上了 Sylve，但从没后悔。界面有 bug，软件也有常见的毛边，对一个年轻的实验性项目来说，这完全在预料之中。让我意外的是，这些问题没碰到虚拟机。哪怕我把 Sylve 安装搞砸了，底下的工作负载照跑不误。因为 Sylve 管理的是基本系统的部件，而不是替换它们，界面坏了，虚拟机也不会死。正是管理层与实际工作负载之间的这道缝隙，让我决定把它真正用起来，而不是当玩具。从那以后它走了很远。刚开始我得从 GitHub 源码构建；如今它有了软件包，安装过程短多了。

### 实际整合

Sylve 一就位，清理就快了。开几台 Linux 客户机不费工夫，我又加了一台 Windows 客户机，用来跑一款没有 FreeBSD 版本的专有安全软件。手工搭 bhyve 时怎么也顺不起来的流程，忽然好使了，因为现在它只是一张表单：CPU、内存、数据存储、交换机，再加一个盯着安装程序的控制台。几周前，我把最后一台独立机器也迁进了 Sylve，那一排单用途机器就此折叠成几台能干的 FreeBSD 主机。

有一点值得说明，因为它很好地体现了 Sylve 在一个有历史包袱的系统上的表现。它自带 Jail 管理器，可我用 Bastille 跑了几十个 Jail，已经很久了。我不想迁移，结果也发现根本不必迁。两者相安无事。我让现有的 Jail 留在 Bastille，把虚拟机交给 Sylve。把旧 Jail 留在原本就正常运转的地方，意味着不必为迁移多花时间。那对我毫无好处，还能让整套配置尽可能保持简单。随之而来的是我一贯的做法：依赖越少越好，让每个工具干它真正擅长的那部分。

维护也是同样的思路。底下有 pkgbase，还有可以回退的启动环境，让平台保持最新很容易。我可以在一套全新的启动环境里预演升级，一旦出问题就回滚；又因为 Sylve 并不占有基本系统，更新主机不会变成与管理层的拉锯。

### 结果

长话短说：我从散落一地的单用途机器、树莓派板和 NUC，收缩到几台 FreeBSD 服务器。那些逼我绕道 CM4 的 Linux 工作负载，回到了我最熟悉的硬件和操作系统上，Windows 虚拟机也在内。我的 Bastille Jail 原封未动。

还有一点得说清楚：Sylve 也能以集群方式运行。写这篇文章时，主机间迁移虚拟机的功能刚刚发布，它基本可用，限制不多，比如两台主机上的 ZFS 池必须同名。对我的家庭实验室来说，一键迁移已经是很好的支持了。

如果你是 FreeBSD 用户，一直在等一个能与你的系统配合的 bhyve 界面，Sylve 很可能就是你找的工具。

### 安装 Sylve

#### 系统要求

Sylve 只需要 **FreeBSD 15.0 或更高版本**，外加一个可用的 **ZFS 池**。只跑 Jail 的主机，一颗 CPU、512 MB 内存就够；但要跑 bhyve 虚拟机，至少得准备 **2 个 vCPU、4 GB 内存**，以及 20 GB 以上的 ZFS 池。有件事值得知道：许多 VPS 实例不支持嵌套虚拟化，那里可能跑不了 bhyve 虚拟机。话说回来，何必在虚拟机里再套一层管理程序？Jail 在哪儿都能跑。

#### 安装软件包

Sylve 如今已打包，在 FreeBSD 15 或更新版本上，安装就是一条命令：

```sh
pkg install sylve
```

开箱即用时，Sylve 用自带的证书通过 HTTPS 启动，装完就能直接访问界面，无需生成任何东西。它也能提供纯 HTTP，但我把这一项从配置里去掉，只留 HTTPS。如果你不想用随附的证书，又没有自己的 CA，可以通过 Sylve 界面创建自签名证书。

证书是自签名的，浏览器第一次会报警；接受例外，或者把证书导入信任库，就能让它安静下来。对于能从外部访问的主机，尽可使用内置的 Let's Encrypt 或任何公共 CA，但请记住，你未必愿意把管理程序的管理界面放到公网上，尤其是对于这么年轻的项目。

#### 创建配置

Sylve 读取一份 JSON 配置文件。编辑 **/usr/local/etc/sylve** 下默认的 `config.json`，填好基本项；若使用自己的证书与密钥，再填上它们的路径：

```sh
{ "environment": "production", "proxyToVite": false, "auth": { "enablePAM": true }, "admin": { "email": "admin@sylve.local", "password": "your-strong-password" }, "logLevel": 0, "port": 8181, "raft": { "reset": false } }
```

这里说明几点。配置里故意没有 `httpPort`：加上它 Sylve 就会提供纯 HTTP，但我只要 HTTPS，所以不写。`enablePAM` 为 true，可用系统账户登录——如果只允许 admin 用户（以及你日后在界面里添加的人）进入，就设为 false。`logLevel` 为 0 时，搭建期间记录一切；稳定之后改为 3，只留错误。集群至少需要三个节点。把 raft 的 `reset` 设为 true，就能轻松重建集群，虚拟机不会丢失。

#### Loader 与内核可调项

如果计划使用 Jail 和 ZFS，把这些加进 **/boot/loader.conf**，让 ZFS 加载、资源统计开启：

```sh
zfs_load="YES"
kern.racct.enable=1
```

我还会给 ZFS ARC 设个上限，免得它饿着客户机。在 4 GB 的机器上，512 MB 是个合理的起点，但应通过 Sylve 界面按工作负载调整。太小，ZFS 会变慢；太大，它会把内存吃掉。

#### 启用并启动 Sylve

软件包已经把 rc.d 脚本装好了，剩下的就是启用服务并启动它：

```sh
sysrc sylve_enable=YES
service sylve start
```

换作我，到这里会直接重启，而不是只启动服务，一来验证 loader 可调项是否生效，二来确认 Sylve 能自行启动。无论哪种方式，它随后都应在 `https://<你的服务器IP>:8181` 上响应。用 `config.json` 里的 admin 凭据登录。

#### 创建虚拟交换机

创建第一台虚拟机之前，得先有一个可供它接入的虚拟交换机。在界面里依次进入 Network → Switches → Standard → + New；对多数家庭环境来说，记得在上面启用 DHCP。此后创建的虚拟机和 Jail，网络都挂在这台交换机上。

#### 第一台虚拟机：Windows

下面是在 Sylve 上运行 Windows 的简要步骤，摘自我在博客里写的文章。

先从存储开始：在 Datacenter → 你的主机 → Storage → ZFS → Datasets → Volumes → + New 下为虚拟机创建 ZFS 卷，大小随你。然后准备一个 Windows 10 ISO（LTSC 评估版挺方便），通过 Utilities → Downloader → + New 粘贴下载链接把它拉进来。

接下来点 Create VM。在 Storage 选项卡上，选 ZFS 和你刚创建的卷；Windows 10 的磁盘总线选 NVMe（Windows 11 目前对 AHCI 更满意）。在 Network 选项卡上，选好交换机和 VirtIO 模拟。若想从外部 VNC 客户端连接控制台，在 Advanced 选项卡上复制 VNC 密码。创建之后，打开 Summary，点 Start。

要进入安装程序，要么及时抓住启动提示，要么进入 UEFI shell 自行启动：

```sh
fs0:
cd EFI\BOOT        # 或者 EFI\Microsoft\Boot，视 ISO 而定
BOOTX64.EFI        # 或者 bootmgfw.efi
```

Windows 起来之后，安装 VirtIO 驱动。同样用 Downloader 下载，在 Windows 里挂载该 ISO，再运行安装程序。如果 Windows 看不见磁盘或网卡，几乎总是缺了 VirtIO 驱动，安装过程中或安装后补上即可，问题自会解决。

#### 结语

Sylve 帮我把家庭实验室里运行的 FreeBSD 节点从 16 个缩减到 4 个。如今一切都跑在几台 FreeBSD 主机上：Linux 工作负载、Windows 虚拟机，还有我原有的 Bastille Jail，彼此并排，互不干扰。

唯一的缺点是功耗——Intel 硬件的空闲功耗比一摞 ARM 板子高。不过随着节点数增加，这个差距会缩小。主机上的带外管理是个不错的额外好处，便于维护节点固件，也能应对故障（哪怕有启动环境，故障照样可能发生）。

接下来的事，主要是看着 Sylve 的集群功能成熟起来，尤其是实时迁移。写完这篇文章时，0.3.0 刚刚发布，带来了基本的迁移功能和更完善的文档：<https://sylve.io/>。

---

**Sven** 自 2000 年起就是 FreeBSD 用户，对开源技术怀有深厚的热情。过去十年，他一直积极为 FreeBSD Ports 集合做贡献，最近五年则担任 Port 维护者。他拥有数据科学硕士学位，乐于把大数据与数据科学工具带进 FreeBSD 生态。
