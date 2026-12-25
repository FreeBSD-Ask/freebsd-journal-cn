# 实用 Port：如何设置 Apple 时间机器

- 原文：[How to Set Up an Apple Time Machine](https://freebsdfoundation.org/wp-content/uploads/2022/04/Practical-Ports.pdf)
- 作者：**Benedict Reuschling**

苹果的时间机器问世已有多年，用于通过网络备份 Mac。它设置简单，在后台运行，不会太打扰用户。用户可以从文件系统的先前版本中取回文件，甚至可以把整台计算机恢复到新机器上，继续之前的工作。

最初，苹果为此任务提供了称为 Time Capsule 的独立硬件，但近年来，他们更多地专注于备份到付费的 iCloud 解决方案。

一些用户可能不愿把文件系统的内容托付给某台遥不可及、不在自己控制之下的计算机。幸运的是，仍支持把 FreeBSD 系统用作本地网络上的 Time Capsule。本文将带你了解这样一个方案。

Time Capsule 本质上是一项服务，它监听来自时间机器协议的传入连接，然后将提交的数据（最新的备份增量）存储在本地文件系统中。OpenZFS 的爱好者相信内置的数据完整性功能可以让数据保持完好，这就是为什么我们将时间机器和 OpenZFS 结合使用。既然我们要把 Mac 上最宝贵的文件托付给 FreeBSD 系统，就希望确保在某个急需取回它们的关键时刻还能恢复它们。

还要考虑噪音和功耗。由于这个本地 Time Capsule 系统需要 7×24 小时运行以备份和恢复文件，我们不希望选择噪音大、功耗高的解决方案。当然，你可以将服务限制为仅在我们清醒并且实际使用 Mac 的时段运行。有些人出于冗余考虑，在工作单位另备一台时间机器，这样就可以把服务限制在通常的 9 点到 5 点工作时间。不过，我们不想让电费大幅增加。同样，在家里或办公室桌子下运行带有噪音风扇的时间机器会打扰到同事和家人。解决这两个问题的办法是使用 ARM 嵌入式板完成这项任务。它们不仅便宜，而且外形小巧，不像大型服务器那样占地方。几乎所有的 ARM 板都没有风扇，运行时几乎没有噪音。由于 ARM 在设计芯片时专注于能效，你会惊讶于这些板子只需要极低的功耗。最后，运行时间机器服务器不需要强大的计算能力，因为它主要处理 I/O。我还应该提到成本因素：购买小型 ARM 板加上外部存储设备应该仍然比购买苹果的 Time Capsule 便宜。也许你想把节省下来的钱捐赠给你选择的 BSD 基金会，以支持操作系统的持续开发？

我在连接了外部存储的树莓派 3 上运行了时间机器备份一段时间，期间没有出现任何问题。你可以在 FreeBSD 支持的任何较新的 ARM 板上搭建这个方案（即能启动、能安装软件包），它不一定非得是树莓派。所需的配置并不复杂，配置好之后，你就可以忘记它，因为它不需要持续关注。只要你有一些外部存储，就可以从 Mac 向它开始备份。之所以使用外部存储，是因为板上的闪存通常容量有限，并且在频繁写入时可能会磨损。你可以先用一块外部磁盘，等到下次工资到账时，再创建 ZFS 镜像。当 FreeBSD Time Capsule 的磁盘空间不足时，时间机器协议会自动删除旧的备份以腾出空间。无需干预，一切都能自行运行。

本文假设你的板子已经运行 FreeBSD，并且已连接到网络和外部存储。它的性能应该足以运行 ZFS，这是我首选的方案。如果你的板卡硬件性能不足以支撑 ZFS，可以使用 UFS，它同样运行良好。先按 FreeBSD 手册所述创建 ZFS 池，即可开始。之后我们将在其上创建必要的数据集，作为设置的一部分。

首先，我们需要安装两个主要的软件包及其依赖项，以提供时间机器服务。

```sh
# pkg install netatalk3 avahi-app
```

Avahi 让时间机器服务在本地网络上易于发现。时间机器基于 Apple 文件服务器协议，即 AppleTalk 版本三。二者配合使用，使配置好的 Time Capsule 在网络上可用，Mac 可以找到并自动将数据备份到它。安装过程应该不会太长，具体取决于你的 ARM 服务器（或运行该服务的任何服务器）的性能。你也可以选择在 jail 中运行该服务，为备份专门分配一个 jail 内的数据集。为了保持本文简洁，我将这个任务留给你作为练习。

来自 Mac 的备份文件应该按用户存储在各自的目录中。这样，我们可以将不同用户的备份分开，并且允许其他人也备份。假设我们的 ZFS 池名为 `backup`（名字有什么关系呢？）。以下命令将创建新数据集，用于存储所有用户的备份文件，并将它们保存在各自的目录中。

```sh
# zfs create backup/timemachine
```

我们还设置了一些 ZFS 选项，以防它们尚未在池上设置。

```sh
# zfs set atime=off backup/timemachine
# zfs set refquota=1T backup/timemachine
# zfs set refreservation=1T backup/timemachine
# zfs set compression=zstd backup/timemachine
```

第一个选项禁用了文件系统访问时间，而成功运行时间机器并不需要它。选项 `refquota` 和 `reservation` 确保为备份只分配 1 TB 的池存储空间，同时无论池中非时间机器文件占用多少空间，这部分空间都有保障。根据你的池大小和需求调整这一设置。不过，不要设置得太低，否则你将无法备份太多内容，而且旧的备份会被更频繁地删除。最后一个选项启用数据集压缩。请注意该选项所用的压缩算法。你的 ARM 板 CPU 性能可能不足以支撑压缩，因此可以改用其他算法，或完全禁用压缩。在我的时间机器上，压缩比很低（目前为 1.01x），但这可能取决于你从 Mac 备份的文件类型以及它们可压缩的程度。

接下来，创建名为 `timemachinists` 的组，让组成员可以使用时间机器服务。你不希望吵闹的邻居用你的时间机器备份，但也许可以允许办公室里的新同事备份她的 Mac。

```sh
# pw groupadd timemachinists
# pw groupmod timemachinists -m bcr
```

使用 `pw groupshow timemachinists` 检查此操作的结果。目前我是该组中的唯一用户。你也可以选择不同的组名，只要在后面展示的配置文件中引用它即可。每个用户应该有自己的数据集，因此我先为自己创建一个，并设置适当的权限：

```sh
# zfs create backup/timemachine/bcr
# chown bcr:timemachinists /backup/timemachine/bcr
# chmod 0700 /backup/timemachine/bcr
# chmod 0777 /backup/timemachine
```

我只允许自己访问 `bcr` 数据集，其他 `timemachinists` 组成员才获准偷看我宝贵的备份。尽管这些文件以数据库格式存储，而不是像在我的 Mac 上那样，但我不敢掉以轻心。**/backup/timemachine** 数据集上的权限更宽松，以便服务能正确访问它。现在看看如何在时间机器配置文件中引用这个组和挂载点。配置文件位于 **/usr/local/etc/afp.conf**，包含主要的时间机器设置。开始时，应做以下配置更改：

```ini
[Global]
afp listen = 10.20.30.40
uam list = uams_dhx.so,uams_dhx2.so
mimic model = TimeCapsule6,116
disconnect time = 1
unix charset = UTF8
cnid scheme = dbd
file perm = 0640
directory perm = 0750
hostname = "Time Machine"
hosts allow = "10.20.30.0/24"
zeroconf = yes
log file = /var/log/afp.log
log level = default:info
vol preset = TimeMachine
vol dbpath = /var/netatalk/CNID/$u/$v/

[TimeMachine]
path = /backup/timemachine/$u
time machine= yes
valid users = @timemachinists
```

以下是各个选项逐行的解释，从“Global”部分开始：

“afp listen”行定义了运行服务并监听传入连接的那台机器的主机名或 IP 地址。这是用户稍后在 Mac 上的时间机器设置中配置的地址。这里我们选择了 **10.20.30.40** 作为示例，你需要根据自己的本地网络进行调整。

“uam list”指定了允许的用户访问方法。我们在这里使用的是默认选项，允许使用 Diffie-Hellman 交换协议（版本 1 和 2）编码的密码。其他可能的选项允许访客访问（大多数人不希望启用）和 Kerberos V，这在企业环境中可能会有用。

如果你在乎连接的 Mac 上显示什么图标，“mimic model”选项适合你。如果你怀旧，可以在这里显示 PowerBook（它比时间机器早问世几年）。不过，使用 Time Capsule 选项最合适。

更有用的选项是“disconnect time”。有时连接可能会中断，而时间机器服务仍然保持会话开启，后续连接尝试会报“卷正在使用”错误。此选项会在 1 小时后清理断开的会话。如果你经常遇到此错误，可以调整此值，但使用这里的设置，你应该很少遇到它。

“unix charset”选项将服务器字符集指定为默认的 UTF8。只有在确定需要时才应更改此选项，否则请保持不变。

“cnid scheme”指定了卷后端所使用的方案。这是一个数据库，用来追踪备份了哪些文件、它们是否以及何时发生更改，还有其他管理信息。运行时间机器服务并不需要你对此了解太多，对大多数人来说保持默认的 dbd 即可。

“file perm”和“directory perm”两个选项分别规定了来自连接客户端的文件和目录以何种权限存储。这些权限可能比原始权限更严格或更宽松，但它们会带来比止痛药能缓解的更多麻烦，因此请沿用我们这里给出的建议。

“hostname”参数是你的时间机器的描述，Mac 用户在正确配置后点击状态栏中的时间机器图标时会看到该描述。如果你在这里选择有趣的描述，将会在两次备份之间显示类似“Last backup on black hole”的状态消息。你很容易就被逗乐了，是吧？

记得那个不该使用你宝贵时间机器存储的吵闹邻居吗？“hosts allow”选项把服务限制到特定的主机或网络，其他人一律排除在外。周围的同事再怎么抱怨，只要设置得当，也只有与你同处四面墙内的人才能备份。

我们希望用“zeroconf”省去手动帮计算机发现服务的麻烦，因此将此选项设置为 yes。

记录 Time Capsule 的活动，是调试用户尝试使用服务时可能遇到的问题的好办法。“log file”指定了日志文件的位置，“log level”指定了日志消息的详细程度和数量。我们在这里使用的设置适合日常操作，同时也不会因为写入过多而磨损板卡存储。在调试问题时，你可以临时将其设置为警告或错误以获取更多详细信息，并重启服务。

通过“vol preset”，我们在同一配置文件中定义了与卷相关的设置。通过这种方式可以在同一配置文件中配置多个卷，但对我们而言，一个卷就足够了。

“Global”部分的最后一个选项是“vol dbpath”。还记得将来可能会有其他用户使用这个服务吗？使用此设置，每个用户将在子目录中获得自己的独立设置。我的卷可能叫做“bcrvol”，它的设置会存储在 **/var/netatalk/CNID/bcr/bcrvol/** 下（其中的变量分别替换为我的用户名和卷名）。按用户和卷分离，而不是为所有用户使用同一目录，好处是即使发生损坏，也只会影响一个用户。这种情况不会经常发生，但还是“预防胜于治疗”（尤其是涉及备份时）。

这个文件还没有配置完，但最后几个选项都很简单明了。此处从 [Global] 部分引用的这一节，涉及谁可以访问以及允许他们访问哪里。

“path”选项是某个用户的备份存储位置。由于我们无法预知将来会有哪些用户，也不想每来一个新用户就调整这个文件，所以此处使用了变量 `$u`。这样，我自己的文件将存储在 **/backup/timemachine/bcr** 中，并与我们之前创建的数据集相对应。不要搞混：路径是从 Mac 备份的文件最终存放的文件系统路径。同样使用了变量的“vol dbpath”选项，则是存放备份管理数据库和元信息的地方。更好的是，服务运行起来后，你完全不需要访问这两个目录，可以忘记它们。

“valid users”行指定了允许访问的用户，或者在我们这种情况下，是 `timemachinists` 组（用前缀 `@` 与用户区分）。是不是很灵活？将来，当我们想要允许 Susan Sunshine 也备份她的 Mac 时，我们只需要为她创建用户，将其添加到 `timemachinists` 组中，并在 **/backup/timemachine** 下创建数据集并为她设置适当的权限。

```sh
# pw groupmod timemachinists -m susan
# zfs create backup/timemachine/susan
# chown susan:timemachinists /backup/timemachine/susan
# chmod 0700 /backup/timemachine/susan
```

不需要再修改这个配置文件，因为变量和组定义会自动识别新用户。如果你确实还需要查看，每行配置的详细说明见 **afp.conf(5)**。现在，我们保存并关闭这个文件。

就像 Darth Vader 在昔日师父面前感受到原力的震颤一样，我们希望通过 Avahi 自动向 Mac 客户端通告你的时间机器服务。为此，我们在以下位置创建新文件：

**/usr/local/etc/avahi/services/afp.service**

并添加如下内容：

```xml
<?xml version="1.0" standalone='no' ?><!--*-nxml-*-->
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
<name replace-wildcards="yes">%h</name>
<service>
 <type>_afpovertcp._tcp</type>
 <port>548</port>
</service>
</service-group>
```

这基本上定义了 AFP 协议在哪里监听（来自 `afp.conf` 的“afp listen”行加上这里定义的端口 548）。有了这个文件，我们只需启用并启动服务，就可以完成服务器端的设置。

```sh
# service dbus enable
# service avahi_daemon enable
# service netatalk enable
```

如果你在想，dbus 是在安装软件包时作为依赖项引入的。它需要与其他服务一起运行：avahi 用于网络发现，netatalk 则是因为时间机器仅支持 Apple 文件协议（AFP）。

立即启动这些服务，然后转到客户端配置。

```sh
# service dbus start
# service avahi_daemon start
# service netatalk start
```

检查输出：

```sh
# sockstat -l
```

查看各守护进程是否在相应端口上监听，并检查 **/var/log/afp.log** 中是否有错误。

在需要由新建时间机器备份的 Mac 上，我们需要确保时间机器能识别这个（非苹果官方的）网络卷。为此，请在 Terminal.app 中运行以下命令：

```sh
$ sudo defaults write com.apple.systempreferences TMShowUnsupportedNetworkVolumes 1
```

接下来，前往 Finder，按 CMD-K（或从菜单中选择“前往”，然后选择“连接到服务器...”），并输入以下内容：

```sh
afp://10.20.30.40
```

用你在 `afp.conf` 中配置的地址或主机名替换我的示例，然后点击连接按钮。输入你在时间机器服务器上的用户名和密码（在我的例子中是 bcr）。如果一切顺利，共享文件夹将通过网络挂载，并在 Finder 的左侧边栏中显示为空驱动器。如果映射失败，请再次检查服务器的日志文件，确保你输入了正确的 IP 地址和用户凭据。

打开系统偏好设置中的时间机器，点击“添加或移除备份卷”。在这里，你应该能看到来自服务器的挂载共享。选择它，并为了额外的保护，勾选“加密备份”选项。这是唯一一次可以这样做，之后就无法更改了！是的，你也可以对数据集使用 ZFS 加密，但就我的备份需求而言，这个设置已经够用。

时间机器现在将开始创建初始备份，耗时长短取决于你 Mac 上文件的数量和大小。你可以阅读本期杂志中的其他文章来打发时间。待初始备份完成，服务会自动断开连接，然后定期重新连接，复制发生更改的文件。创建一个小的文本文件来测试备份，等它备份完成后再删除。假装自己刚刚不小心删除了重要文件，再用时间机器对话框把它恢复，夸张地松了口气。就这样，恭喜你拥有了便宜、安静又节能的新备份服务。

---

**Benedict Reuschling** 是 FreeBSD 项目的文档提交者，也是文档工程团队的成员。他是 FreeBSD 基金会董事会的副主席。过去，他曾任两届 FreeBSD 核心团队成员。他在德国达姆施塔特应用技术大学管理一个大数据集群，还为本科生教授“Unix for Developers”课程。Benedict 也是每周 bsdnow.tv 播客的主持人之一。
