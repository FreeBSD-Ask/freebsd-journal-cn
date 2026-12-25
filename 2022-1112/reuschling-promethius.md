# 实用 Port：Prometheus 的安装与配置

- 原文：[Prometheus Installation & Setup](https://freebsdfoundation.org/wp-content/uploads/2023/01/reuschling_promethius.pdf)
- 作者：**Benedict Reuschling**

长期以来，监控系统以及运行在其上的服务一直是系统管理员工作的一部分，主要有以下几个目的：

- 系统是否可达（可用性）
- 系统在上周日凌晨 4 点做了什么？（指标）
- 在出现异常偏高的进程和其他不寻常事件时向 IT 人员发出警报（通常在不合时宜的时间）（告警）

系统管理员通常会在中央位置收集这些指标以供进一步分析和可视化，这比逐个登录系统并运行 `tail -F` **/var/log/messages** 或其他日志文件要有用得多。通过图表查看 CPU 使用率的峰值，或月初可用磁盘空间的急剧下降，就能清楚地看出问题从何时开始。配置警报后，当特定事件发生（例如，系统是否可达？）或达到某些阈值（例如，剩余磁盘空间只有 10%）时，系统会发送通知。这些传统上是由 Munin、CheckMK、Nagios 或 Zabbix 等软件完成的。

Prometheus 是相对年轻的开源监控项目。它确实成为了成熟的解决方案，主要是在 Kubernetes 和云环境中，但也可以用于其他环境。对我来说，在长期使用 Telegraf、InfluxDB 和 Grafana 的组合之后，设置过程简单得出乎意料。Grafana 在这里同样用于仪表板的可视化。正如其名所示，InfluxDB 充当所收集指标的中央存储，Grafana 从中提取数据。数据由每台机器上运行的 Telegraf 发送，它定期（即每 10 秒）将指标发送到 InfluxDB。

Prometheus 的架构类似：中央 Prometheus 服务器负责转换、存储和精简接收到的数据，而所谓的 node_exporter 则在客户端机器上收集指标。同样，Grafana 使用 Prometheus 数据，并通过一些现成的仪表板来展示，既能给你的同事留下深刻印象，又很实用。

其他组件包括告警管理器，当某些事件发生时，它会发送各种可配置的通知类型（电子邮件、短信、寻呼机、聊天消息）。要查询数据，Prometheus 提供了自己的查询语言 PromQL，Grafana 能理解它，并将其用于仪表板内容。用户还可以使用 PromQL 编写自己的临时查询，从而快速搜索，而无需先构建仪表板。

提取、格式化和发送指标的逻辑编码在导出器中。针对特定软件（如数据库）有多个不同的导出器可供使用。RabbitMQ、GitLab 和 Grafana 本身这类应用程序，可将其自身的应用状态导出为与 Prometheus 兼容的格式，以便监控。Prometheus 用 Go 编写，可扩展性很强，运行时也不需要太多资源。

在本文中，我们将搭建基于 FreeBSD 的 Prometheus 服务器，并通过 node_exporter 让客户端（Linux 和 FreeBSD）将系统指标发送到该服务器。我们还会用 Grafana 可视化这些数据，为此将导入一个现成的仪表板。

## Prometheus 设置

首先，我们在 FreeBSD 系统上搭建 Prometheus 实例。在刚安装好并连接网络的系统上，我们先创建用于存放 Prometheus 数据的数据集：**/var/db/prometheus**。该目录由 Port 自动创建，因此这一步并不是绝对必要的。不过，在 ZFS 上将它作为独立数据集运行，并设置压缩等属性，是好习惯。

```sh
# zfs create -o compression=zstd sys/var/db/prometheus
# pkg install prometheus node_exporter
```

为了从主机提取系统级指标，我们会在 Prometheus 主机以及所有其他需要监控的机器上安装 node_exporter。Port Prometheus 会在 **/usr/local/etc** 路径下安装名为 **prometheus.yml** 的默认配置文件。我们将修改该文件以满足需求。配置文件的语法采用 YAML 格式，因此需要特别小心，避免使用制表符，并使用适当的空格缩进。

```yml
prometheus.yml:
# 我的全局配置
global:
 scrape_interval: 15s # 将抓取间隔设为每 15 秒一次。默认为每 1 分钟一次。
 evaluation_interval: 15s # 每 15 秒评估一次规则。默认值为每 1 分钟一次。
# scrape_timeout 设为全局默认值（10 秒）。
# 只包含一个待抓取端点的抓取配置：
# 这里是 Prometheus 本身。
scrape_configs:
 # 作业名称会作为标签 `job=<job_name>`，添加到从该配置抓取的每个时间序列。
 - job_name: "prometheus"
 static_configs:
 - targets:
 - mistwood:9090
 - job_name: bdc
 static_configs:
 - targets:
 - mistwood:9100
 # metrics_path 默认为 '/metrics'
 # scheme 默认为 'http'
```

在深入配置之前，我们先启用 Prometheus 服务和 node_exporter，让它们在 FreeBSD 开机时自动启动。

```sh
# service prometheus enable
# service node_exporter enable
```

Prometheus 提供基于 Web 的界面，用于查询和显示由系统（在 Prometheus 术语中称为目标）导出的指标。我给 Prometheus 服务的启动命令附加了额外参数，用来指定 Web 界面在我名为 mistwood 的主机上应通过哪个端口访问。

```sh
# sysrc prometheus_args="--web.listen-address=mistwood:9090"
```

完成这一步后，我们可以像这样启动 Prometheus 服务和 node_exporter：

```sh
# service prometheus start
# service node_exporter start
```

几秒钟后，执行以下命令：

```sh
# sockstat -l
```

输出应包含以下几行，确认两个服务都成功启动：

| 用户 | 命令 | PID | FD | 协议 | 本地地址 | 远程地址 |
| :--: | :--: | :-: | :- | :--: | :------: | :------: |
| prometheus | prometheus | 70027 | 8 | tcp4 | mistwood:9090 | `*:*` |
| nobody | node_exporter | 2950 | 3 | tcp46 | `*:9100` | `*:*` |

先看看 node_exporter 是否提取到了一些指标。我们可以用浏览器访问运行 node_exporter 服务的主机（在我的情况下是 mistwood），在 URL 末尾加上端口 9100 和 /metrics，形成以下链接：<http://mistwood:9100/metrics>

![node_exporter 指标页面](../png/2022-1112/reuschling-promethius-01.png)

你会看到导出的指标列表，它们位于以下划线分隔的命名空间中。每 10 秒刷新此页面，就会看到 node_exporter 收集的更新数据。既然浏览器已经打开，我们还可以检查 Prometheus 的状态。URL 形式类似，但端口号为 9090（末尾没有 /metrics），用于访问 Prometheus 的 Web 界面。进入 Status 下拉菜单，选择 Targets，即可查看上面 **prometheus.yml** 中配置的所有主机。在本示例中，我提取了一些针对我们大数据集群（bdc）的配置片段。当然，你可以使用自己的标签替代“bdc”，“mistwood”这台主机也可以换成别的。

![Prometheus Targets 页面](../png/2022-1112/reuschling-promethius-02.png)

Prometheus 会检查主机是否可达。我们在 **prometheus.yml** 文件中添加的 node_exporter（端口 9100）也会列在这里，并可以通过点击 URL 直接访问。Prometheus 还会检查主机的可用性，端点的 State 列中显示 UP 即表示可达。

可以给某个主机组分配标签，将它们按逻辑归为一组。收集到的所有主机指标都会带上这个标签，之后可以用 PromQL 语言筛选，也可以直接在 Grafana 中筛选。我这里的作业名称是 bdc，属于该组的所有机器都会列在 targets 下。（这里我做了简化，只放了一台 FreeBSD 主机和一台 Linux 主机。）

在开始用 Grafana 可视化之前，我们还可以从 Prometheus 的 Web 界面创建简单的图表。进入 Graph 选项卡，顶部可以看到输入框。蓝色 Execute 按钮的左边还有一个较小的 metrics explorer 按钮。点击它，会打开搜索框，里面列出了目前收集到的所有指标名称。选择你想查看的指标，然后点击 Table 旁边的 Graph 选项卡，即可看到该指标在所有主机上的可视化图表。

点击并选择图表的一部分可以放大该时间范围，也可以使用上方的控件缩小。这种方式已经足以获得快速概览，但可能不如完整的仪表盘美观。我们把 Grafana 加入进来，因为它功能更多，能以多种形式展示数据。

在撰写本文时，Grafana 8 是当前版本。旧版本同样可以正常工作，因此不必总是追逐最新版本来获取美观的图表。

```sh
# pkg install grafana8
```

与之前一样，我们用下面两行命令启用 Grafana 服务，让它在开机时运行，并立即启动：

```sh
# service grafana enable
# service grafana start
```

Grafana 在 **/usr/local/etc** 目录下有配置文件，但这里我们不需要修改它。请确保访问并阅读 Grafana 官网的文档，以便根据你的环境调整该文件。

稍等片刻，等 Grafana 启动（可以先看看 sockstat 的输出，确认 Grafana 是否在默认端口 3000 上监听）。然后，在安装 Grafana 的主机上，通过端口 3000 访问 Grafana 的登录页面。

![Grafana 登录页面](../png/2022-1112/reuschling-promethius-03.png)

在全新安装的 Grafana 中，默认用户 admin 的密码是 admin，首次登录后需立即改为其他密码。你还可以添加更多具有不同权限的用户，以便仅查看特定的仪表板。

但现在我们得先连上 Prometheus 的指标：在左侧齿轮图标下添加数据源（Configuration -> Data Sources），再点击蓝色的 “Add data source” 按钮。

![Grafana 添加数据源页面](../png/2022-1112/reuschling-promethius-04.png)

我们给数据源起个描述性的名称，并填入之前访问 Prometheus Web UI 所用的 URL（端口 9090）。在页面底部点击 “Save & Test” 按钮，检查 Grafana 能否访问该数据源。

> **注意：** 这里提供的配置是最基本的，也就是说它侧重功能，而不太考虑安全性。在生产环境中，你肯定需要为指标配置身份验证和加密，以免攻击者通过读取指标就能了解你的基础设施。Prometheus 和 Grafana 官网都提供了文档，说明如何做到这一点。

### 导入 Grafana 仪表板

现在有了数据源，我们想把它提供的数据可视化。我们可以自行设计仪表板，但我的艺术天赋有限。其他人投入时间和才华，制作了精美的仪表板，并在 Grafana 官网供大家使用：

**[Grafana Dashboards](https://grafana.com/grafana/dashboards/)**

在该页面左侧，你可以使用过滤器来筛选仅基于 Prometheus 数据源的仪表板。进一步在 Collector Types 下拉菜单中选择 Node exporter，页面右侧就会根据筛选条件自动更新。

点击某个搜索结果，可以查看预览以及其他相关信息。在页面右侧把仪表板 ID 复制到剪贴板，然后切换回 Grafana 的浏览器标签页。

### 导入仪表板

1. 在 Grafana 左侧菜单栏中，转到 “Dashboards” 选项卡，选择 “Manage”。
2. 点击左侧的 “Import” 按钮，进入仪表板导入页面。
3. 在输入框中粘贴你之前选中的仪表板 ID，并加载仪表板，整个过程简单方便。
4. 选择之前创建的数据源，完成导入。

### 推荐仪表板

为了方便起见，以下是我使用的几个仪表板 ID（最后一个甚至专为 FreeBSD 设计）：

- **1860**
- **11074**
- **4260**

你可以在左侧的 Dashboards 选项卡中找到列出的仪表板，点击名称即可进入。有些仪表板顶部带有筛选器，可选择要显示的单个主机，或指定网卡、存储介质等其他条件。

![Grafana 仪表板示例](../png/2022-1112/reuschling-promethius-05.png)

有些仪表板一次性显示的数据量可能会让人有点吃不消。我觉得，先用一个展示所有机器的概览仪表板了解整体情况，是不错的起点。一旦发现异常，我会用另一个仪表板深入查看那台主机，它会更详细地展示该机器。尤其是 Prometheus 以这种方式提供的长期趋势，让我能很好地判断某次内存占用峰值是否在预料之中、是否正常。

对于每台需要监控的主机，在其上安装并启动 node_exporter。在 Prometheus 主机上，把该主机的 URL 加到 **prometheus.yml** 中 static_configs 下的 targets 里，然后重启 Prometheus 服务。这一过程相当简单，对于大量主机，还可以借助 Ansible 等配置管理工具轻松实现自动化。

你也可以试试 FreeBSD 上可用的其他 node_exporter，寻找一个适合自己监控需求的仪表板（或者自行创建）。我发现 Prometheus 能显示的指标比我以前的方案多得多。针对特定事件的告警同样可以实现，FreeBSD 上也有现成的软件包可用。这部分就留给你作为学习练习吧。

Prometheus 的设置很简单，添加更多要监控的主机也很容易。是时候从众神那里偷来一点火种，更好地洞察你主机和服务的幽暗深处了。

---

**Benedict Reuschling** 是 FreeBSD 项目的文档提交者，也是文档工程团队成员。过去，他曾在 FreeBSD 核心团队任职两届。他在德国达姆施塔特应用技术大学（University of Applied Sciences, Darmstadt）管理大数据集群，并为本科生讲授 “Unix for Developers” 课程。此外，Benedict 还是每周播出的 bsdnow.tv 播客的主持人之一。
