# 通过 iSCSI 导入 ZFS ZIL——不要在工作中这样做——就像我做的那样

- 原文：[Importing a ZFS ZIL via iSCSI: Don’t do this at work — like I did](https://freebsdfoundation.org/wp-content/uploads/2022/01/Importing-a-ZFS-ZIL-via-iSCSI.pdf)
- 作者：**Benedict Reuschling**

---

本专栏介绍 FreeBSD 的 Ports 和软件包，它们或有用，或独特，或有其他值得了解之处。Ports 扩展了基本系统的功能，帮你把事情做成，或者单纯让你会心一笑。跟我们一起看看吧，也许你会发现些新东西。

---

我在 FreeBSD 虚拟机上运行我们计算机科学系的 PostgreSQL 服务器已有多年，效果很好。该服务器主要用于数据库课程和需要数据库后端的项目。我在 vBSDcon 2019 上做过一次关于该服务器的演讲，你可以在 YouTube 上找到视频。

最近，托管这台虚拟化服务器的部门把底层存储换成了 Ceph，让 I/O 在校园内三栋不同建筑之间同步，为他们带来了更大的容量和冗余。与此同时，数据库课程的教授设计了新的实验，帮助学生熟悉大量数据。其中一项实验是创建大量数据并插入数据库表，测量有表索引和无表索引时的执行时间。一切看起来都很好，但该实验开始不久，教授和学生就开始抱怨性能不佳。有些情况下，学生笔记本上的本地 PostgreSQL 安装比我们的服务器还快，尽管服务器有更多的 CPU 和内存。例如，对大约 1000 万行数据执行 `SELECT COUNT(*) from bigtable;`，平均耗时 2 分 5 秒。本地笔记本则只需约 1 秒。第二次执行同一查询，服务器只用了 1 秒，说明结果来自快得多的主内存缓存。

我开始排查 PostgreSQL，调整了 `postgresql.conf` 里的一些参数并重启服务器。收效甚微，大家仍然抱怨插入和查询时间过长。既然有证据表明 PostgreSQL 的默认设置性能更好，问题必定出在存储或 I/O 上。创建虚拟机时，底层那部分 Ceph 存储转换成了 ZFS 池，其中大部分又作为数据集提供给 PostgreSQL 数据库。很多学生插入相同的数据之后再查询，ZFS ARC 便直接从内存提供这些数据。并非所有数据都能放进 ARC，有些还会被其他查询挤出 ARC。一旦写入落到磁盘，面对用户生成的大量数据，性能下降就显而易见了。

为了验证底层存储就是问题所在这一怀疑，我从大数据集群里挑了一台服务器，配 64 个 CPU、384 GB 内存和 4 块 512 GB NVMe，并在上面安装了 FreeBSD。然后用 `zfs send` 把承载 PostgreSQL 服务器的数据集复制到这台新服务器上。启动 postgres 服务后，我就有了完整的服务器副本，可以在更强悍的硬件上随意操作。在新服务器上运行同样的 `COUNT(*)` 查询，结果和学生的笔记本一样快（甚至更快），即便学生笔记本也装了 SSD。显然，问题出在虚拟服务器的性能上。但这个问题并不好解决：我们的 IT 部门没法简单给这台虚拟机接一块 SSD 或 NVMe 来提速。采购并安装到服务器上（这意味着停机）所需的时间，比这学期剩下的时间还长。

我的想法是通过 iSCSI 把刚测试过的那台服务器上的一块 NVMe 硬盘导出给虚拟机，用来创建表空间。表空间让数据库管理员可以定义数据库对象在文件系统中的存放位置。借助 iSCSI，一台服务器上的存储（称为目标）可以经网络送到另一台计算机（称为发起者），由后者导入。与网络共享不同，iSCSI 协议让存储在导入端计算机上呈现为本地块存储，这是一个重要的区别。这块新存储的处理方式和其他存储无异，可以像本地接入的设备一样分区，并格式化为新的文件系统。

FreeBSD 默认内置了 iSCSI，配置时只需改动几个配置文件。以下是导出 NVMe 的服务器上的配置：

首先，我在其中一个 NVMe 驱动器上创建了一个 200 GB 的卷，命名为 iscsi_export：

```sh
# zfs create -V 200g nvme/iscsi_export
```

接下来，我编辑了 **/etc/ctl.conf** 文件，使其包含以下内容：

```ini
portal-group pg0 {
    discovery-auth-group no-authentication
    listen ip.address.of.initiator
}

target iqn.dns-name-of-initiator:nvme {
    portal-group pg0
    chap postgres verysecurepasswordgoeshere
    lun 0 {
        path /dev/nvme/iscsi_export
        size 200G
    }
}
```

我把这个文件的所有者和权限改为 root，因为它包含了明文密码。

服务器重启后，iSCSI 发起器应会再次启动，因此我把 `ctld_enable="YES"` 写进了 **/etc/rc.conf**：

```sh
# sysrc ctld_enable=yes
```

为了启动发起器，我启动了服务：

```sh
# service ctld start
```

这大体沿用了 FreeBSD 手册中 iSCSI 一节的说明。在导入存储磁盘的虚拟机上，我往 **/etc/iscsi.conf** 中加入了以下内容：

```ini
TargetAddress = ip.address.of.initiator
TargetName = iqn.dns-name-of-initiator:nvme
AuthMethod = CHAP
chapIName = postgres
chapSecret = verysecurepasswordgoeshere
}
```

postgres 用户要通过 SSH 登录这台服务器来运行 PostgreSQL 的命令行工具 psql，因此保证文件中的密码不被窥探很重要。先 `chmod 0700`，再用 `chown` 把所有者和组设为 root 和 wheel，就能解决。要在重启时启动存储导入，还必须在 **/etc/rc.conf** 中加一条配置（稍后详述）：

```sh
# sysctl iscsid_enable=yes
```

接下来，启动服务即可导入磁盘：

```sh
# service iscsid start
```

成功导入后，一个新设备（可能是 da0 或类似的）出现在 **/dev** 中。在该设备上创建了一个独立的 ZFS 池：

```sh
# zpool create nvme_ts /dev/da0
```

是的，它并不冗余，但就我们的基准测试而言已经够用。在 postgres 这一端，以数据库超级用户身份登录 psql 后，可以用以下语句定义表空间（详情见 <https://www.postgresql.org/docs/current/manage-ag-tablespaces.html>）：

```sql
psql#>CREATE TABLESPACE nvme LOCATION '/nvme';
```

再次确认访问权限；命令完成后，postgres 数据库用户就可以使用该表空间，把数据库对象（如表）放在上面。既可以显式指定数据的存放位置：

```sql
psql#>CREATE TABLE nvme_powered_table(i int) TABLESPACE nvme_ts;
```

也可以把表空间设为默认：

```sql
psql#>SET default_tablespace = nvme_ts;
```

在这套新配置下（先清除缓存），把一批新的 10 GB 数据重新加载到 nvme_powered_table，虚拟机上的数据库插入性能提升到了 7 秒（原来超过 2 分钟）。有 NVMe 表空间固然不错，但我们还想更进一步。也正是这时，麻烦开始了……

## 没有考虑周全

我们决定把导出的存储用作 ZIL（ZFS Intent Log），以加速后端为 Ceph 的池上较慢的写入。ZIL 会向应用程序（数据库）确认写入已经落到稳定存储，并在数据库继续工作的同时，稍后把数据写入较慢的磁盘。ZIL 通常不必很大，因为其中的数据很快就会被淘汰。我们缩小了 iSCSI 发起器中导出的磁盘空间，并在数据库虚拟机里重新导入磁盘。然后，我们用以下命令把 iSCSI 磁盘配置成 ZIL：

```sh
# zpool add pgpool log da0
```

设备立即出现并正常工作。现在池上的 I/O 很快就能得到“已写入”的确认，数据库无需等待即可继续工作。ZIL 再把写请求一点点送到更慢的 Ceph 存储。数据库性能因此大幅提升，我们随即将系统投入生产。

## 别在工作中尝试这个

当时我没有意识到的是，这种方式与启动过程的集成有多么糟糕。FreeBSD 从纯 ZFS 文件系统启动时，会尝试检测池中包含的所有存储设备。启动到这一步时，网络还没配置好，因此没有可用的 iSCSI 服务来导入外部设备。至于 ZIL 设备，事实证明 ZFS 要正常启动就需要它，一旦缺失，ZFS 就会报错说池中少了一块磁盘。即便池的主 vdev 可用（但 ZIL 不可用），启动也会在这个早期阶段中止。你可以想象，这在生产服务器上不会顺利，只有服务器自身的管理控制台才显示出到底出了什么事。

请注意，这种情况可能以两种方式发生：要么 iSCSI 目标（导出存储的服务器）宕机或失去连接，要么发起者（导入设备的客户端）出问题。老练的系统管理员都知道，这类中断在平常的一天里随时可能发生，往往毫无预兆、出人意料。这事迟早会发生；既然真的发生了，我们就得尽快找到办法解决。

接下来，我们用 FreeBSD ISO 镜像重启服务器，并在安装程序中选择 Live-CD 选项。在 Live-CD 的 shell 环境中，我们可以像这样把缺少 ZIL 设备的池挂载到 **/mnt**：

```sh
# zpool import -R /mnt -m pgpool
```

导入完成后，我们可以检查池中剩余的设备：

```sh
# zpool status
```

输出显示了缺失的缓存设备及其一长串唯一的数字标识符。下一步是把 ZIL 设备从池中移除：

```sh
# zpool remove pgpool <verylongnumericidentifier>
```

输入这一长串标识符，而不是短得多的设备名，正好提醒我们以后避免这种情况。完成之后，`zpool status` 的输出也确认了移除，我们便再次导出池。通常重启时会自动导出，但我们不想冒险。

```sh
# zpool export pgpool
```

机器重启后，我们高兴地看到它这次顺利完成了启动，重新给出了熟悉的登录提示。灾难算是躲过去了，但底层的性能问题依然存在。

## 幸福的结局

显然，iSCSI 导出太过危险，可能再次失败。虽然整个学期我们都这么跑着，但按墨菲定律，这种事准会在最糟糕的深夜时刻发生，通常是在系统管理员本该睡觉的时候。当然，可以写脚本在每次关机时安全地移除 ZIL，但只要涉及 iSCSI 导出的任一台机器断电或崩溃，脚本就无能为力了。幸运的是，我们的 IT 部门终于为这台机器提供了以 SSD 为后端的 Ceph 存储作为替代方案。导入方式与 iSCSI 相似，但更稳定，也不容易崩溃。

Ceph 在 FreeBSD 上能用，但导入这个设备的过程却相当……有趣。Ceph 在 FreeBSD 上只通过 `geom_gate` 支持这类导入，这与 iSCSI 相似。安装 `net/ceph14` 包后，就能用 `rbd-ggate` 命令了（`rbd` 即 Ceph 的 Rados Block Device）。**rbd-ggate(8)** 的手册页相当简短，只列了几个命令和开关。我一开始有点担心，因为它最早是 2014 年的东西，近年又没有更新，很可能因为较新 FreeBSD 版本的某项改动而失效。不过，事实证明这个担心是多余的。我们只需处理 Linux 和 FreeBSD 在命令行参数处理上的一些差异。Linux 上习惯用 `--option`，而在 FreeBSD 上更常见的是单短横线的 `-option`。最初的命令看起来像这样：

```sh
# rbd map -t ggate volumes/ssdvolume
```

**volumes/ssdvolume** 是 IT 部门交给我们的 SSD Ceph 存储路径，成功导入后会映射出 geom gate 设备。命令失败，是因为没有提供执行导入的用户的 `--id`（这份存储靠用户名和密码保护，防止他人未经授权导入）。问题就出在单短横线与双短横线的混用上：基于 Linux 的 `rbd` 命令拒绝把 `--id` 和单短横线的 `-t` 参数混用。我们的解决办法是把 ID 作为环境变量传入，如下所示：

```sh
CEPH_ARGS='--id postgresdb' rbd map -t ggate volumes/postgresdb
```

这样组合后，命令成功运行，并输出：

```sh
ggate0 created
```

查看 **/dev/ggate0** 即可确认。这就是从 Ceph 导入的设备，现在我们可以用它创建一个新的 ZFS 池：

```sh
# zpool create ssdpool /dev/ggate0
```

吸取上次的教训，我们试着重启机器，看看它在启动时如何应对这个设备。很高兴，系统重启没有问题，随后我们用以下命令重新导入这个新池：

```sh
# zpool import ssdpool
```

接着，我们写了一个小启动脚本，在系统启动完成后自动重新导入这个池，并激活其中的 postgres 数据库。postgres 数据库是从较慢的旧池上通过快照和 `zfs send` 克隆、再在更快的 ssdpool 上接收而来的。这个方法效果很好，性能差异确实明显。写这篇文章时，第一批学生小组已经在用了（他们并不知情），我还没有收到任何投诉。

## 经验教训

测量性能损失发生的位置，隔离瓶颈。用不同的测试用例验证关于问题所在的各种假设。投入生产前先测试。处理通过网络传输的存储时，要确保解决方案经得起导出端和导入端两台机器重启的考验。手边常备 FreeBSD Live-CD ISO 镜像，以便灾难发生时修复。为自己和同事记录每一步、每个命令，这样当系统已在生产环境、用户不停打电话催着恢复功能、旁人又盯着你时，你能随时查到。做好实验准备，勇于尝试新事物。最后，不妨信赖 FreeBSD 作为存储领域的坚实基础，它足够灵活，也提供了多种组合不同方案的选择。

---

**Benedict Reuschling** 是 FreeBSD 项目的文档提交者，也是文档工程团队的成员。他在 FreeBSD 基金会董事会担任副主席。过去他曾在 FreeBSD 核心团队任职两届。他在德国达姆施塔特应用技术大学管理大数据集群，还为本科生讲授“Unix for Developers”课程。Benedict 也是每周 bsdnow.tv 播客的主持人之一。
