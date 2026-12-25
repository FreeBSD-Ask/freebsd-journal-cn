# 使用 FreeBSD 计算资源开展云运维

- 原文：[Cloud Operations Using FreeBSD Compute](https://freebsdfoundation.org/our-work/journal/browser-based-edition/production-deployments/cloud-operations-using-freebsd-compute/)
- 作者：**Jason Tubnor**

## 在云 IaaS 中实现操作系统多样化，FreeBSD 是极佳的选择

现代云已经存在大约二十年。亚马逊率先想到把计算服务（EC2）当作商品提供，AWS 由此成立，出租这批计算资源，并经营对象存储、数据库等其他服务。微软的 Azure、谷歌的 GCP、甲骨文的 OCI 等也相继加入，为客户提供多样的一级云基础设施。

最初，能用的只有 Linux，主要原因是技术限制和半虚拟化（KVM 之前），其他操作系统的内核跑不起来。

不过，情况开始变化。2008 年，也就是 AWS EC2 公开可用两年后，FreeBSD 开发者 Colin Percival 开始把 FreeBSD 操作系统移植到 AWS。两年的辛苦有了回报：2010 年 12 月，Colin 成功在 AWS EC2 基础设施上启动 FreeBSD。再经过五年打磨，2015 年 4 月，FreeBSD 成为 EC2 的标准选项。

工作并未止步。FreeBSD 继续改进，进入了其他一级云厂商的市场，也出现在一些二级云厂商那里。遗憾的是，二级厂商对不少操作系统选项都有所收缩，FreeBSD 也不例外。不过现在，只要你愿意自行提供支持，有些厂商已经让自带 ISO（BYO ISO）变得方便。这类厂商通常用 VirtIO 框架呈现设备，而 VirtIO 已内置于 FreeBSD 基本系统，因此在这样的环境里启动一套原版通用系统很容易。

在云基础设施即服务（IaaS）环境中实现操作系统多样化，FreeBSD 是极佳的选择。和任何技术一样，某些部分应当多样化，以便某个平台出了 bug 时服务仍能延续。FreeBSD 给了你这份保障：设备驱动为原生实现，近来又加入了开放容器倡议（OCI），你可以用现有工具管理 FreeBSD IaaS 计算实例上的工作负载。

云上的 FreeBSD 镜像还带有其他特性：支持 IPv6，有些还支持 ZFS，或者只支持 UFS。后者或许适合你只需要一台基本 FreeBSD 设备的情况；但如果应用与管理需要“根文件系统放在 ZFS 上”，ZFS 也可用。

FreeBSD 出现在各家云市场的另一个好处，是使用和在其上构建都免费。没有持续的订阅费用，开一台实例还是上千台都行。除了计算资源，花费为零。有些市场确实会要求你走与订阅制操作系统相同的流程，但按下订阅按钮时并不会产生费用。

等等，还有。你打算跑在 ARM64 架构上？FreeBSD 也能应付。自 2024 年起，AWS 等厂商已为其 Graviton ARM CPU 提供 ARM64 选项，用户可以选择成本更低、功耗更小的平台。随着越来越多组织转向环境可持续模式，运营的各个环节都需要减少碳足迹，这又是 FreeBSD 与 ARM 计算能帮上忙的地方。

要启动一台 FreeBSD 计算实例，可以通过 Web 控制台，也可以通过 AWS CLI API 工具。

FreeBSD 桌面用户很容易获得控制各家云厂商租户的 CLI 工具。从 FreeBSD 软件包仓库安装即可：

```sh
# pkg install py312-awscli
```

安装完成后，用你的 AWS 管理控制台凭据认证：

```sh
$ aws login
```

此时你会在一段时间内保持已认证状态，直到因不活动而自动登出。

这里假定你已经定义好 SSH 公钥、安全组和子网。实例创建并启动后，这些是尽量缩小暴露面的必要条件。完成 EC2 创建还需要一些信息：实例类型、数量，以及你希望它位于哪个区域。

创建实例，执行：

```sh
$ aws ec2 run-instances --image-id ami-[freebsd AMI ID] --count 1 --instance-type t4g.micro --region ap-southeast-2 --key-name key-[my SSH public key ID] --security-group-ids sg-[security group ID] --subnet-id subnet-[subnet ID]
```

这取决于你的安全组和子网。如果设成公开可用，你就能从工作站直接 SSH 连上去：

```sh
$ ssh -I .ssh/id_awsec2 ec2@mynewhost.example.com
```

cloud-init 在启动时对主机做最基本的设置，让它跑起来。要 root 权限，执行 su 即可。注意：实例的安全加固不在本文讨论范围之内。

FreeBSD 计算实例能与云厂商的其他 PaaS 服务交互。需要 ZFS 存储时，可以挂上多块块存储卷。FreeBSD 的 NFS 客户端可以挂载弹性文件系统，访问按用量计费的文件存储。FUSE 文件系统能把 S3 对象存储挂到实例上。再不然就走网络，让 FreeBSD 实例上的应用去连托管数据库。FreeBSD 提供的底座只包含你需要的组件，搭出的系统攻击面小、活动部件少，每交付一台主机的成本也随之下降；大型项目需要成千上万台主机时，这笔开销相当可观。

本文只触及选用 FreeBSD 作为计算操作系统的功能与灵活性的一角，但希望在你需要把“下一个大事物”部署进云里时，能给你一点启发。

---

**Jason Tubnor** 在 IT 行业有 28 年以上的经验，涉猎众多领域，目前担任 Latrobe Community Health Service（澳大利亚维多利亚州）的 ICT 高级安全主管。他在 1990 年代中期接触 Linux 与开源，2000 年又认识了 OpenBSD，此后一直用这些工具解决不同行业组织里的种种问题。Jason 同时是 [BSDNow Podcast](https://www.bsdnow.tv/) 的联合主持人。
