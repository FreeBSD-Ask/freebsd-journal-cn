# SVN 动态

- 原文：[svn update](https://freebsdfoundation.org/wp-content/uploads/2014/03/svn-Update.pdf)
- 作者：**Glen Barber**

FreeBSD 10.0 终于正式发布，开发者们已经着手下一批必将出现在未来版本中的出色特性。

## Casper 守护进程 r258838

Casper 守护进程由 Pawel Jakub Dawidek 开发，建立在 Capsicum 与 Capabilities 安全技术之上。在 FreeBSD 基金会与谷歌开源项目办公室的共同赞助下，**casperd(8)** 提供了一套易用的接口，让能力沙箱内的组件能够访问系统服务。

Capsicum 是一个沙箱框架，扩展了 POSIX API，提供两种系统调用接口——能力模式（capability mode）与能力（capabilities）。能力模式限制进程访问文件系统等全局命名空间；能力则限制可对文件描述符执行的操作。

**casperd(8)** 为原本无法访问外部资源的沙箱组件提供宿主服务。DNS 解析就是一个例子：沙箱组件被禁止向任意目标发送 UDP 数据包，因此解析请求会通过一个专用的、非沙箱进程代理转发。

若干应用已加入 Capsicum 支持，得以利用组件沙箱与 **casperd(8)** 接口带来的安全收益，例如 **dhclient(8)**、**ping(8)**、**tcpdump(8)** 和 **auditdist(8)**。更多应用的 Capsicum 支持正在推进中。

自修订 r259581 起，**casperd(8)** 在 FreeBSD-CURRENT 中默认启用。

## VT 系统控制台 r259016

VT 系统控制台由 Aleksandr Rybalko 在 FreeBSD 基金会赞助下开发，已提交至 FreeBSD-CURRENT。vt 驱动又称“Newcons”，用于替代 **sc(4)** 控制台驱动，带来一系列增强：从 UTF-8 字体支持，到让运行 X11 并启用内核模式设置（简称“KMS”）的用户能够从 X11 切回控制台。

当初 FreeBSD 为 Intel 与 Radeon HD 显卡加入 KMS 支持时，X 一旦启动就无法切回控制台，原因是 **sc(4)** 驱动缺少 KMS 支持，某些情况下只能重启系统才能恢复图形输出。vt 驱动恢复了在 X11 会话与控制台之间切换的能力。

VT 还为系统控制台带来 UTF-8 支持。目前支持拉丁与西里尔字体，更多字体的支持工作正在进行中。

想测试新的 vt 控制台驱动，可试用 head/ 中新增的（临时）内核配置文件“VT”。该配置在内核 GENERIC 的基础上加入必要选项，以新驱动替代 **sc(4)**。

另一种方式是在全新安装的 FreeBSD 上测试新驱动：近期的快照构建已为 amd64 与 i386 架构单独生成启用了 VT 的安装镜像。这些镜像位于：

<http://ftp.FreeBSD.org/pub/FreeBSD/snapshots/ISO-IMAGES/>

（“svn update”专栏作者还想说明，本文正是在一台使用 VT 驱动的 FreeBSD-CURRENT 笔记本上写成的。）

## DragonFly 邮件代理导入 r262282

DragonFly Mail Agent（DMA）是一款轻量级邮件传输代理，适用于这样的部署：需要投递系统邮件（例如每日 periodic 输出），但系统本身不应接收邮件。

除了 NULLMAILER 功能，DMA 还支持 TLS/SSL 与远程 SMTP 认证。

## 32 位 bhyve 支持 r261504

在此变更之前，bhyve 不支持运行 32 位 FreeBSD 实例。得益于 John Baldwin 的一系列改动，现在可以在 bhyve 中同时运行 amd64 与 i386 虚拟机。

## Netmap 更新 r261909

除大量 bug 修复与性能改进外，本次 netmap 更新提供了双向阻塞 I/O，同时每秒可处理超过一亿个数据包。此外还加入了 bhyve 所需的 kqueue 支持，以及 VALE 交换机的分段卸载，这对虚拟机之间的通信很有用。

## 新增“onifconsole” r260913

**ttys(5)** 文件新增了一个标志——“onifconsole”。当该 tty 是活动内核控制台时，这个新标志等同于“on”（启用串口控制台），否则默认为“off”。

这对嵌入式系统尤其有用：这类系统可能有一个或多个可用串口，或者使用 IPMI SoL（串口 over LAN）连接，而“默认”tty 可能不同。

---

**Glen Barber** 作为业余爱好者，约在 2007 年开始深度参与 FreeBSD 项目。此后他承担过多种角色，最近的职位让他能够专注于系统管理和项目中的发布工程。Glen 居住在美国宾夕法尼亚州。
