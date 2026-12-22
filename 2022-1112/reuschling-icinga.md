# 基于证书的 Icinga 监控

- 原文：[Certificate-based Monitoring with Icinga](https://freebsdfoundation.org/wp-content/uploads/2023/01/Reuschling_Icinga.pdf)
- 作者：**Benedict Reuschling**

Icinga 是流行的 Nagios 主机和服务监控软件的继任者。其目标是成为可直接替换 Nagios 并向后兼容的替代品，同时提供一些新功能。本文介绍如何设置一台中央 Icinga 主机，通过证书以自上而下的配置同步方式监控端点系统。

自上而下描述的是检查（如磁盘已满、平均负载过高等）在远程机器上的执行方式。在自上而下的监控中，中央 Icinga 主机（称为父节点）负责将配置文件同步到被监控的节点（称为子节点）。在这些子节点上，配置更改后无需手动重启，因为同步、验证和重启都会自动完成。检查会直接在子节点的调度程序上定期执行。主机被组织在一个全局区域中，每个主机（父节点和子节点）都被定义为该区域中的一个端点。每个子节点都必须验证自己是监控区域的一部分，方式是在票据中创建证书签名请求，父节点随后会验证并签署该请求。这建立了信任，确保机器以加密方式通信，并且父节点接收到的监控数据在传输过程中没有被篡改。

本文介绍的设置使用 FreeBSD 作为父节点，监控另一台 FreeBSD 主机作为子节点。当然，其他操作系统如 Linux 或 Windows 也同样可行，但本文不再涉及，因为篇幅已经较长。虽然为了降低复杂性，文中描述的设置是直接在主机上运行，但作者实际上把它放在 jail 里跑着，还很开心——到目前为止没有问题。

## 准备工作

我们假设所有主机已经安装完毕，能够在同一网络上找到彼此，并且它们之间已经建立了基本的 SSH 连接。中央监控服务器命名为 monitor.example.org，稍后要设置的客户端主机命名为 client.example.org（你看我起的名字多有创意）。命令前的提示符会指示该命令要在哪台主机上执行。

先来准备中央监控主机（父节点）：

- 确保各机器上的时钟已同步。这对之后正确生成证书很重要。通常运行 `monitor# ntpdate -b pool.ntp.org` 即可。
- 在这台中央 FreeBSD 主机上，我们希望使用 Icinga 和其他软件包的最新版本，而不是季度版本。编辑 **/etc/pkg/FreeBSD.conf** 文件，将以 `url:` 开头的行中的 `quarterly` 改为 `latest`。然后保存并退出。
- 要更新软件包仓库并获取较新的软件包，请运行

```sh
monitor# pkg update
```

## 设置 PostgreSQL

在安装所需的软件包（包括 PostgreSQL 作为后端数据库和 nginx 作为 Web 服务器来托管 Icingaweb2 监控界面）之前，我们首先创建一个 ZFS 数据集用于存储 postgres 数据库，以便在软件包解压时填充数据。如果你不使用 ZFS，使用常规目录也完全可以。

以下命令在我们的示例池 mypool 上创建一个新数据集，路径为 **/var/db/postgres/data**。如果该路径下的数据集不存在，参数 `-p` 也会创建它们。接下来，我们禁用访问时间（atime），因为这里不需要它，并且通过不在每次写入时更新文件的时间戳来节省一些 I/O。使用较新的 ZFS 2.0，我们还在数据集上启用 zstd 压缩。由于 Postgres 以 8k 为单位写入数据，我们将 ZFS 的 `recordsize` 设置为与其匹配以获得最佳性能。通过将 `logbias` 设置为 `throughput`，我们指示 ZFS 优化数据库的同步写入，以高效利用资源。挂载点设置为与现有的 **/var/db/postgres** 路径重叠。安装软件包时，内容会写入该数据集，而不是常规的 **/var/db** 目录。注意：这里不讨论 PostgreSQL 数据库的进一步调优。你可以访问 <https://pgtune.leopard.in.ua/>，输入你的 PostgreSQL 主机的各项参数值，获取配置建议，再写进 `postgresql.conf` 文件。

```sh
monitor# zfs create -p mypool/var/db/postgres/data
monitor# zfs set atime=off mypool/var/db
monitor# zfs set compression=zstd mypool/var/db
monitor# zfs set recordsize=8k mypool/var/db/postgres
monitor# zfs set logbias=throughput mypool/var/db/postgres
monitor# zfs set mountpoint=/var/db/postgres mypool/var/db/postgres
```

接下来安装所需的软件包。用 `pkg install` 即可轻松完成，依赖关系也会自动解决：

```sh
monitor# pkg install icinga2 icingaweb2-php74 postgresql13-server nginx \
ImageMagick7-nox11 php74-pecl-imagick-im7
```

在撰写本文时，这些软件包都是当时的最新版本。请访问 [www.freshports.org](https://www.freshports.org) 确认是否仍然如此，看看有没有列出更新的软件包版本。尤其是 PHP，这期间可能已经升级了版本。

其中一些服务需要在 **/etc/rc.conf** 中添加相应的条目，以确保系统启动时自动运行。包括以下服务：

```sh
monitor# sysrc sshd_enable=yes
monitor# sysrc icinga2_enable=yes
monitor# sysrc postgresql_enable=yes
```

请注意，这些服务尚未启动，因为在此之前还需要一些配置。

与 `postgres` 软件包一起安装的还有同名的系统用户和用户组，因此现在可以对 **/var/db/postgres** 设置权限。

```sh
monitor# chown -R postgres:postgres /var/db/postgres
```

接下来，以 `postgres` 用户身份运行 `initdb` 来初始化 PostgreSQL 数据库集群，编码使用 UTF-8。请注意，这些命令必须由 `postgres` 用户执行，不过现在也可以通过 `service` 命令完成（有时我确实比较守旧）。

```sh
monitor# su postgres
postgres@monitor$ initdb -D /var/db/postgres/data -E UTF8"
```

成功初始化数据库集群后，使用 `pg_ctl` 启动服务器：

```sh
postgres@monitor$ pg_ctl start -D /var/db/postgres/data
```

接下来创建 Icinga 角色和数据库，稍后会向其中加载一些构成监控后端的初始表和序列。

```sh
postgres@monitor$ createuser -drs icinga
postgres@monitor$ createdb -O icinga -E UTF8 icinga
```

在 `pg_hba.conf`（位于数据目录）中添加如下条目，可允许刚创建的 Icinga 用户通过本地主机访问数据库（无需将其暴露到网络，Icinga 依然可以正常工作）：

```c
local icinga icinga md5
host icinga icinga 127.0.0.1/32 md5
```

现在将 Icingaweb2 的数据库模式定义以及 IDO（Icinga Data Objects）的模式加载到数据库中：

```sql
postgres@monitor$ psql -U icinga \
 -d icinga < /usr/local/share/icinga2-ido-pgsql/schema/pgsql.sql
```

退出 postgres 用户，继续剩下的设置。在 Icinga 端，feature 控制监控系统的功能，其中包括选用哪个数据库后端。要启用 PostgreSQL 作为 IDO 的后端，请运行以下命令：

```sh
monitor# icinga2 feature enable ido-pgsql
```

在某些情况下，并非所有文件和目录都归 Icinga 系统用户所有。通过对 icinga2 主目录运行 `chown`，可以确保正确设置权限。

```sh
monitor# chown -R icinga:icinga /usr/local/etc/icinga2
```

数据库部分的设置到此结束。接下来进行 Web 服务器的配置。尽管这里使用的是 nginx，但也可以使用其他 Web 服务器，如 Apache2。Icinga 文档中也给出了相应的步骤。

## 设置 Nginx

Icinga 的 Web 界面（它是版本 2，因此得名 Icingaweb2，倒也贴切）是一个 PHP 应用程序，让你舒舒服服地在浏览器里管理主机和服务。与失败检查相关的事件也会在其中显示，你可以在一处集中确认问题或定义停机时间。要配置 PHP fastCGI 进程管理器（php-fpm）来处理来自 Web 服务器的请求，请启用位于 **/usr/local/etc/php-fpm.d/www.conf** 文件中的以下选项：

```sh
monitor# cd /usr/local/etc/php-fpm.d
monitor# sed -i "" 's/^;listen = 127.0.0.1:9000/listen = /var/run/php5-fpm.sock/'
www.conf
monitor# sed -i "" 's/^;listen.owner/listen.owner/' www.conf
monitor# sed -i "" 's/^;listen.group/listen.group/' www.conf
monitor# sed -i "" 's/^;listen.mode/listen.mode/' www.conf
```

这基本上就是取消注释文件中本来就有的行，让它们生效，并把 `listen` 指令改为使用本地 php5 套接字，而不是在主机上为它开端口。

Web 服务器的主要配置在 **/usr/local/etc/nginx** 下的 `nginx.conf` 中完成，我们在这里引用了 fastCGI 套接字等内容。以下配置块要插入到被注释掉的 `#access_log` 行之后：

```ini
location ~ ^/icingaweb2/index\.php(.*)$ {
fastcgi_pass unix:/var/run/php5-fpm.sock;
fastcgi_index index.php;
include fastcgi_params;
fastcgi_param SCRIPT_FILENAME /usr/local/www/icingaweb2/public/index.php;
fastcgi_param ICINGAWEB_CONFIGDIR /usr/local/etc/icingaweb2;
fastcgi_param REMOTE_USER $remote_user;
}
location ~ ^/icingaweb2(.+)? {
alias /usr/local/www/icingaweb2/public;
index index.php;
try_files $1 $uri $uri/ /icingaweb2/index.php$is_args$args;
}
```

请注意，为了保持本教程的简洁，这里没有包含 SSL 部分。强烈建议（而且如今几乎是标准做法）为 Web 服务器生成证书，并为安全通道配置端口 443。网上有大量现成的教程，像 Let’s Encrypt 这样的服务也让这个过程变得简单方便。

安装软件包时，会在 **/usr/local/etc/php.ini-production** 生成一个包含生产环境 PHP 设置的文件。这些设置对我们的用途来说没有问题，我们把它们复制为新的 `php.ini` 文件，从而启用这些设置。

```sh
monitor# cp /usr/local/etc/php.ini-production /usr/local/etc/php.ini
```

以这个文件作为基础 PHP 配置，我们只需要替换其中的时区信息。我使用这个 `sed` 单行命令将我的安装设置为中欧时区。请根据你的所在地，选择最合适的时区。

```sh
monitor# cd /usr/local/etc
monitor# sed -i "" s,;date.timezone =,date.timezone = Europe/Berlin, php.ini
```

我们在这里将常规的 `sed` 分隔符 `/` 替换为逗号，以避免与地区和城市之间的分隔符混淆。看，我在教程中也偷偷加入了一些 `sed` 技巧，稍后感谢我吧……哦，顺便说一句，为终端用户提供 icingaweb2 基本服务，所需的就这些了。接下来，我们将把注意力集中在 Icinga 配置上。

## Icinga 监控设置

Icinga 使用多种方式来监控系统，并且对不同的监控环境和需求非常灵活。例如，某台主机可能不是一直可用（例如漫游用户）或没有与中央监控主机的直接连接。在后一种情况下，卫星系统可以通过不同的网络或子网将监控数据和检查结果转发到中央实例。我们这里采用的设置中，中央实例（称为主节点）负责控制在受监控系统上执行检查。通过主节点和客户端之间交换证书来建立信任。区域（zone）定义的是监控发生的地理位置（如欧洲、非洲等），或者是监控场景中合理的某种逻辑分组。例如，整个工厂、办公室、服务器机房、机架等可以各自形成自己的区域。当然，DNS 区域也可以，总之哪种分组最便于整体监控、或按某些共同标准监控，就用哪种。

首先，我们生成主节点证书，该证书将用于监控中央实例本身，并作为信任的基础，用于在本教程后面添加其他受监控客户端。这个过程通常是交互式的，但在这里我们通过命令行传递所有必要参数：

```sh
monitor# icinga2 node setup --master --zone "my-zone" \
 --cn monitor.example.com \
 --listen monitor.example.com,5665 --disable-confd"
```

在这里，我们为中央主机 monitor.example.com 生成证书，并指示 Icinga 不要填充 **/usr/local/etc/icinga2** 中的 `conf.d` 子目录。反正这些文件我们会自己创建。

区域（zone）和 `cn` 怎么命名，取决于你的本地需求。防火墙上的 5665 端口应当开放，以便能联系客户端并把检查结果发回去。接下来，我们切换到目录 **/usr/local/etc/icinga2** 并创建一些文件和目录：

```sh
monitor# cd /usr/local/etc/icinga2
monitor# mkdir conf.d
```

我们定义一个 API 用户，该用户具有生成票证的权限，受监控的客户端可以通过票证请求成为监控区域的一部分。主节点随后会允许或拒绝票证请求，并用自己的证书签署客户端证书，从而在两者之间建立安全、可信的连接。

`api-users.file` 文件包含以下内容：

```ini
object ApiUser "client-pki-ticket" {
password = "randomstringthatmustbechanged"
permissions = [ "actions/generate-ticket" ]
}
```

务必将密码行更改为由随机数字和字符组成的随机字符串，长度越长越好。接下来，在 **/usr/local/etc/icinga2** 目录中创建一个 `zones` 子目录，用于存储分发到该区域所有成员的信息。典型的例子包括客户端将从中央监控实例接收到的检查信息和监控间隔。这样，客户端无需额外的本地配置，系统管理员只需更改中央区域配置，这些更改将安全地传播到所有主机。由于我们的区域名为 `my-zone`（显然，创意是我的强项），我们创建一个子目录，只存放该区域中客户端的相关信息。其他区域可以完全不同，但监控配置位于一个中心位置，而不是放在组成该区域的每台主机上。

```sh
monitor# mkdir -p /usr/local/etc/icinga2/zones.d/my-zone
```

我们的区域包含各种信息：要监控的主机、要监控的内容（即每个主机上执行哪些检查）、监控间隔（频率）等。我们首先在名为 **/usr/local/etc/icinga2/zones.d/my-zone/hosts.conf** 的文件中定义中央监控主节点。对于我们这个主节点，内容如下所示：

```ini
object Host "monitor.example.com" {
import "generic-host" // 为所有主机导入通用设置
address = "monitor.example.org"
vars.os = "FreeBSD"
// 遵循主机名 == 端点名的惯例
vars.agent_endpoint = name
}
```

每个主机都定义为一个主机对象，并给出它在网络上可达的地址。我们还定义一个变量，借助它可以在 Icingaweb2 中筛选特定的主机以便分组，或者仅为符合这些条件的特定主机定义检查。后文会展示这一点。

`import "generic-host"` 这一行引用了模板。模板帮助我们将通用设置应用到所有主机，而无需为添加到文件中的每台主机重新定义这些设置。例如，每个主机应该有相同的检查间隔（即检查的频率）和其他类似设置。通过避免重复定义，文件更简洁，不同的主机可以使用不同的模板设置，或者用仅对该特定系统有效的自定义设置覆盖模板设置。

`templates.conf` 文件位于 **zones.d/my-zone** 目录下，其内容如下所示：

```ini
template Host "generic-host" {
max_check_attempts = 5
check_interval = 2m
retry_interval = 30s
enable_flapping = true
check_command = "hostalive" // 在主节点上执行检查
}
template Service "generic-service" {
max_check_attempts = 5 // 在 HARD 状态前重新检查 5 次
check_interval = 2m
retry_interval = 1m
enable_flapping = true
}
```

这里定义了两个模板，一个用于通用主机，另一个用于服务。主机和服务总共会被检查五次才会生成警报。这是为了避免偶尔的丢包或响应较慢的设备或进程，但这些设备或进程通常是正常工作的。`check_interval` 定义了检查的执行次数，而 `retry_interval` 定义了在一次检查未返回 OK 状态时，下一次检查的时间间隔。一定要根据你的监控需求调整这些间隔。请记住，监控频率越高，产生的流量就越大，而且检查返回的数据需要存储在数据库中，随着监控时间的延长，数据库会逐渐变大。

“Flapping”状态指的是主机或服务似乎可用，但下一次又不可用，然后又恢复可用，反复出现这种状态（在状态之间迅速切换，且没有稳定的迹象）。Icinga 能通过在一段时间内比较最后已知状态和当前状态来检测这些 flapping 状态。这些状态默认未启用，但对于调试只在特定负载时段或繁忙活动期间出现的问题的人来说，flapping 状态是很有价值的信息。表现异常的主机会在 Icinga 中显示出来，我们应进一步排查其根本原因。问题也可能源于网络本身，因此需要排除任何可能导致问题的其他因素。`check_command` 定义默认要运行 Icinga 提供的哪一项检查。`hostalive` 命令基本上是伪装的 ping，用于检查主机是否可达。之所以只在 `generic-host` 模板中定义，是因为服务通常会定义适合该服务的不同 `check_command`，而这个命令无法轻易用模板通用化。

现在常见功能的模板已经就绪，接下来要定义监控应运行哪些检查、在哪些主机上运行。这些定义存放在 **zones.d/my-zone/services.conf** 文件中。以下是我检查磁盘空间的定义：

```ini
apply Service "disk" {
import "generic-service"
check_command = "disk"
// 指定远程代理作为命令执行端点，获取主机自定义变量
command_endpoint = host.vars.agent_endpoint
// 仅在主机标记为代理端点时分配
assign where host.vars.agent_endpoint
}
```

应用服务意味着将其分配给特定目标，可以是主机或表达式的结果。在这个例子中，我们规定凡是定义为端点的主机都应运行磁盘检查。检查就在主机本地执行，称为主动检查。被动检查则是在中央监控实例上运行，尝试访问远程系统、运行检查并获取结果。主动检查和被动检查都可以针对主机或目标来定义。它们各有优缺点，但在像这样的简单监控设置中，使用 Icinga 提供的服务是很好的起点。

Icinga 提供了以下常见服务作为检查项：磁盘、负载、用户、交换空间、进程、ping 和 ssh。这些为监控提供了良好的初始基础，以便检查交换空间是否偏低、磁盘是否快满了、负载是否高得异常，或者突然有 200 个用户登录（这可能是正常的，也可能不是）。还有一项特殊检查，用来测试远程端点系统在定义的区域内是否仍然可用。为此，我们可以扩展刚才创建的 `services.conf` 文件，加入以下代理健康检查：

```ini
apply Service "agent-health" {
check_command = "cluster-zone"
display_name = "cluster-health-" + host.name
// 遵循惯例：代理区域名称的 FQDN 与主机对象名称相同。
vars.cluster_zone = host.name
assign where host.vars.agent_endpoint
}
```

除了运行集群区域检查命令（使用时不必对它了解太多）之外，我们还可以通过定义 `display_name` 来了解 Icingaweb2 界面中不同的检查描述如何显示。这样一来，我们一眼就能看到被监控系统的名称，前面还带上了字符串“cluster-health”作为前缀。

内部的 Icinga 数据库（IDO）也可能会出现故障，因此监控它也很有必要（记住要监控观察者）。尽管较新的 Icinga 版本正在彻底弃用 IDO，改用独立的数据库，但小型安装仍然完全可以使用 IDO。基于 PostgreSQL 的 IDO 检查定义如下（同样在 `services.conf` 中）：

```ini
object Service "ido" {
 check_command = "ido"
 vars.ido_type = "IdoPgsqlConnection"
 vars.ido_name = "ido-pgsql"
 host_name = NodeName
}
```

我们甚至不需要把这项检查应用于任何主机，因为此检查仅在安装了 Icinga IDO 数据库的地方运行（即中央监控实例）。`host_name = NodeName` 的赋值就解决了这个问题，因为 `NodeName` 默认定义为执行检查并收集结果的主机名称。该插件定期检查 IDO 数据库，并在成功执行后输出 IDO 的信息：

```sh
Connected to the database server (Schema version: '1.14.3'). Queries per second:
4.633 Pending queries: 21.000. Last failover: 2022-03-23 16:05:05 +0100
```

接下来，进入另一个文件 **zones.d/my-zone/dependencies.conf**，这是我们定义服务依赖关系的地方（你猜对了）。这使我们能够声明某些服务依赖于其他服务的功能（以及它们的检查结果），从而构成一个逻辑单元。

典型的例子是由数据库和 Web 服务器组成的 Web 应用程序。如果数据库出了故障，运行在 Web 服务器上的应用程序就无法正常工作，所以定义两者之间的依赖关系很有意义。这样一来，一旦数据库检查失败，Icinga 也会把 Web 服务器标记为失败（如果应用程序也受到某种方式的监控，还会一并标记应用程序）。这有助于确定故障的影响。如果某个服务恢复在线，其他依赖服务也需要检查（或重新启动），以确保持续运行。否则，检查可能会再次报告所有状态为绿色，但应用程序可能因数据库丢失而受损，并可能需要手动干预才能修复。

下面展示的是代理健康检查的依赖关系，且仅针对服务。

```ini
apply Dependency "agent-health-check" to Service {
parent_service_name = "agent-health"
states = [ OK ] // 如果父服务状态切换到 NOT-OK，则失败
disable_notifications = true
// 自动将所有代理端点检查分配为匹配主机上的子服务
assign where host.vars.agent_endpoint
// 避免子服务对父服务的自我参照
ignore where service.name == "agent-health"
}
```

可以看到 Icinga 的领域特定语言多么灵活：用“apply”这样的常见元素配合占位符（如 Host、Service 或 Dependency），就能定义监控什么、怎么监控。一旦检测到非 OK 状态（如“FAILED”或“UNREACHABLE”），代理健康检查就会触发。为了不必为每台主机单独定义，也为了不遗漏以后新增的主机，我们再次使用 `assign` 关键字，将其应用于所有定义为端点的主机。

主机或服务分组有助于总览具有共同任务或标准的系统，比如 Web 服务器、数据库服务器、前端主机、防火墙等。这就是 `groups.conf` 所定义的内容，但当需要监控的基础设施规模较小，或过于多样而缺乏共性时，这一项是可选的。

```ini
object HostGroup "FreeBSD-servers" {
display_name = "FreeBSD Servers"
assign where host.vars.os == "FreeBSD"
}
```

记得上面在 `hosts.conf` 中定义的主机对象“monitor.example.com”吗？我们定义了本地变量 `vars.os`。现在，我们可以使用“assign where”语句按该变量的值过滤。自动为基础设施中的新主机添加条目的工具，也可能记录所用的操作系统（以及其他信息），因此 Icinga 会在 Icingaweb2 界面中把这些系统分组。服务组（ServiceGroups）的定义方式类似。通过这种方式，报告可能会包含定期检查特定服务的系统数量。Web 服务器可能会运行与数据库服务器不同的检查，但作为服务组，很容易将这些检查整体应用于新主机，或者定义两者的混合来形成全新的监控目标。

我想展示的最后一个文件是 `users.conf`，其中包含 Icinga 能识别的用户的信息，某些检查失败时 Icinga 会通知这些用户。基本定义可能如下所示：

```ini
object UserGroup "icingaadmins" {
display_name = "Icinga Admin Group"
}
object User "icingaadmin" {
display_name = "Icinga 2 Admin"
groups = [ "icingaadmins" ]
email = "icinga@localhost"
}
object User "Helpdesk" {
email = "ticket@example.org"
display_name = "The Friendly Helpdesk Folks"
groups = [ "icingaadmins" ]
}
```

用户可以属于其他组，例如这个例子中，Helpdesk 用户就属于 Icinga 管理员组。单个用户可能只分配给某台主机或一组服务（他们是某一领域的专家），而不是整个被监控的基础设施。

通知规则定义了在何时通过何种方式（默认是电子邮件，但也可以是寻呼机、短信，甚至是各种即时消息）联系谁。如果问题未处理（或至少未确认），在一定时间后，可以将问题升级到其他组，以落实某些服务级别协议，或服务于（不耐烦的）付费客户。

其他文件组成了 Icinga 监控系统，所有这些都在文档中有详细定义。现在先把所有服务启动起来，让基础监控基础设施运转起来。尤其在所有额外文件都加好之后，Icinga 需要知道它们的存在，因此要重启 icinga2 服务。

```sh
monitor# service postgresql restart
monitor# service php-fpm start
monitor# service nginx start
monitor# service icinga2 restart
```

Icingaweb2 服务通过 Web 浏览器配置，为此需要一个令牌，因为我们不希望路过的陌生人偶然访问新安装的监控系统并将其误配置。令牌通过以下命令生成并发出：

```sh
monitor# icingacli setup token create --config=/usr/local/etc/icingaweb2
monitor# chown -R www:www /usr/local/etc/icingaweb2
```

令牌现在可以从浏览器中读取，粘贴到网页表单后，就可以继续完成 Icingaweb2 的其余设置步骤。填写我们创建的数据库用户等详细信息，以及管理员用户和密码等其他信息。最后会出现 Icingaweb2 登录界面，你可以在这里集中访问所有被监控的主机和服务。

## 添加新主机端点

在对 Icinga 功能的兴奋劲过去之后，你可能会想知道如何添加更多要监控的对象。我们将用一台新主机来演示这一过程，并展示将其纳入监控所需的所有步骤。

在新安装的、名为 `client.example.org` 的主机（这里使用 FreeBSD）上安装 icinga2 包。

```sh
client# pkg install icinga2
```

由于该主机与中央 Icinga 监控实例之间使用基于证书的身份验证，我们需要确保存放证书的目录存在，并且所有权正确。

```sh
client# mkdir /var/lib/icinga2/certs
client# chown icinga:icinga !$
client# chown -R icinga:icinga /usr/local/etc/icinga2
```

接下来，我们启用 icinga2 服务，使其在系统启动时自动启动。

```sh
client# sysrc icinga2_enable=yes
```

接下来，使用 `icinga2 pki` 子命令生成客户端证书。虽然这个命令是交互式的，但我们也可以直接在命令行提供所有必要的参数，以便以后添加数百台主机时更容易实现自动化。请注意，这必须在中央监控实例上运行。

```sh
monitor# icinga2 pki new-cert --cn client.example.org \
 --key /var/lib/icinga2/certs/client.example.org.key \
 --csr /var/lib/icinga2/certs/client.example.org.csr"
```

以 .csr 结尾的文件是证书签名请求，它现在与之前生成的主密钥结合使用，以创建一份新的、经过签名的客户端证书（example.org.crt）。

```sh
monitor# icinga2 pki sign-csr \
 --csr /var/lib/icinga2/certs/client.example.org.csr \
 --cert /var/lib/icinga2/certs/client.example.org.crt"
```

当我们在本文开头运行 `icinga2 node setup --master` 生成主证书以签署其他证书时，系统在 **/var/lib/icinga2/certs/** 目录下创建了名为 monitor.example.org.crt 的文件。需要以安全方式将此文件传输到客户端，以便验证服务器证书。根据你对客户端及其连接的用户的信任程度，以及客户端与服务器之间的网络（或媒介），有多种方法可以实现这一操作。

```sh
monitor# scp /var/lib/icinga2/certs/monitor.example.org.crt \
 client.example.org:/var/lib/icinga2/certs/
```

接下来，将证书导入到客户端并告诉 Icinga 信任它。

```sh
client# icinga2 pki save-cert --trustedcert \
 /var/lib/icinga2/certs/monitor.example.org.crt \
 --host client.example.org"
```

在监控服务器上为客户端创建新票证，以建立信任关系。本质上，客户端请求成为监控基础设施的一部分。这些请求可以自动生成，稍后（经人工或第三方审查后）再签名。

```sh
monitor# icinga2 pki ticket --cn client.example.org
```

请注意命令行中生成的票证输出（在我们的例子中是 4f76d2ecda535753e9180838ebffbcbca242fe61），下一步在客户端会用到它。客户端将从中央监控实例获取生成的票证，并生成配置文件，就像我们手动设置监控实例时所做的那样。这样就建立了区域关系，监控实例成为客户端的父节点，两者之间也建立了信任。此外，我们还告诉客户端接受监控实例发送给它的命令和配置更改。这是可选的，客户端也可以选择不依赖主机，自行决定配置。把配置放在中央服务器上，在那里控制每个客户端的配置，减轻了在每台被监控主机上保持同步的负担。当更改诸如新的监控间隔之类的设置时，只需要设置一次，客户端会在本地应用来自监控实例的更改。

```sh
client# icinga2 node setup --ticket 4f76d2ecda535753e9180838ebffbcbca242fe61 \
 --cn client.example.org --endpoint monitor --zone client.example.org \
 --parent_zone my-zone --parent_host monitor.example.org \
 --trustedcert /var/lib/icinga2/certs/monitor.example.org.crt \
 --accept-commands --accept-config --disable-confd"
```

在启动 Icinga 实例之前，我们需要验证所有文件是否正确写入并符合 Icinga 的逻辑。为此，我们用下面的命令让 Icinga 守护进程执行配置检查：

```sh
client# icinga2 daemon -C
```

如果有任何错误，Icinga 会尝试帮助定位相关的文件和行。典型的错误可能是为父节点或区域提供了错误的名称。验证完成后，需要在监控服务器上为这个新客户端添加新条目，以便将其包含在未来的检查执行中。在 monitor.example.org 上，编辑

```sh
/usr/local/etc/icinga2/zones.d/my-zone/hosts.conf
```

并添加以下配置行，确保放在中央主机对象定义之前：

```ini
object Host "client.example.org" {
import "generic-host" // 为所有主机导入通用设置
display_name = "My Client Host"
address = "client.example.org"
vars.os = "FreeBSD"
// 遵循主机名 == 端点名的惯例
vars.agent_endpoint = name
}
```

Host 对象定义起来相当简单，其中的字段都是我们之前在添加中央服务器时见过的，没有新字段。和之前一样，我们还需要定义这个主机是端点（没有其他监控客户端位于它之下，并且它不是另一个主机的父级），以及它所属的区域。通常，这些条目会放在包含 `object Zone "director-global" {` 的行之前，像这样：

```ini
object Endpoint "client.example.org" {
// 客户端自己连接自己
host = "client.example.org"
log_duration = 0
}
object Zone "client.example.org" {
endpoints = [ "client.example.org" ]
parent = "my-zone" // 建立区域层次结构
}
```

在 zone 对象中，我们只需要定义端点的名称，引用我们之前在文件中写下的主机定义。父级区域是我们在创建监控证书时生成的区域。Icinga 配置应该已经在文件中为它写好了条目。作为端点属性，日志持续时间条目指定端点在与父节点失去连接时，在客户端上保存所有检查结果回放日志的时长。连接恢复后，客户端会回放日志，把所有数据发送给父级。由于父节点负责调度所有要在被监控系统上运行的检查，将其设置为零即可。

两台主机上的配置文件总算看完了。剩下的唯一任务就是在客户端和服务器上启动 icinga2 服务，让它读取我们做出的配置更改。

```sh
client# service icinga2 start
monitor# service icinga2 restart
```

新的客户端现在应该出现在 Icingaweb2 概览中，状态为待处理。下一个预定的检查间隔到来时，监控端会以安全的方式联系客户端（它们交换过证书，记得吗？），执行检查，并把结果送回中央主机。

恭喜你，现在你可以尽情监控基础设施中的常见服务，并向其中添加新主机了。记得查阅 Icinga 配置，了解各种监控相关信息，以及进一步配置 Icinga 安装以满足需求的方法。

---

**Benedict Reuschling** 是 FreeBSD 项目的文档提交者，也是文档工程团队的成员。过去，他曾在 FreeBSD 核心团队任职两届。他在德国达姆施塔特应用技术大学管理大数据集群，还为本科生教授“Unix for Developers”课程。Benedict 也是每周 bsdnow.tv 播客的主持人之一。
