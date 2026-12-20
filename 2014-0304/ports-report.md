# Ports 报告

- 原文：[Ports Report](https://freebsdfoundation.org/wp-content/uploads/2014/03/Ports-Report.pdf)
- 作者：**Thomas Abthorpe**

Ports 报告是对 Ports 基础设施近期活动、Ports 领域新闻、技巧与窍门的汇总。

## 新的 Ports 提交者

当你做出优秀的工作，并不断用高质量的 PR “骚扰”其他提交者时，你可能会被邀请加入 Ports 提交者行列。最近新增的提交者有：Mikolaj Golub，扩展了自身职责范围的 FreeBSD 源代码提交者；Bruce Mah，资深 FreeBSD 源代码提交者；以及 FreeBSD 发布工程团队的前成员 Alexey Degtyarev、Jonathan Chu、Thomas Zander、Rodrigo Osorio、Michael Gmelin 和 Kurt Jaeger。我们很高兴将这些新人才全部纳入 Ports 提交者队伍。

## FreeBSD Ports 管理团队的变动

2013 年 11 月，团队启动了一个名为 portmgr-lurkers@ 的试点项目。该项目旨在让 porter 有机会了解 portmgr@ 的内部运作，以某种有意义的方式为基础设施贡献，并为日后可能加入团队的候选人池打下基础。作为首次启动的一部分，Mathieu Arnold 和 Antoine Brodin 是最先承担这项任务的候选人。他们迎接了工作的挑战，并于 2014 年 1 月成为团队的正式成员。随着两名新成员的加入，我们向 portmgr@ 的两名成员道别。在多年服务之后，Joe Marcus Clarke 和 Ion-Mihai Tetcu 卸下了职责。Joe 是团队中任职最久的成员。在他众多成就中，包括担任 repocopy 的权威来源、在推动 tinderbox 开发以及维护 portlint 方面发挥了关键作用。Ion-Mihai 最初为我们带来了 Ports QAT，它几乎能即时响应有问题的提交——之后他又用其他测试增强，例如将所有 Port 安装到非标准 DESTDIR。这些共同努力为 Ports 树的更干净的提交铺平了道路。

## portmgr@ 提供的增值服务

portmgr@ 幕后工作之一叫做 portmgr-feedback@。这最初是 Port 管理器名誉成员 Mark Linimon 的工作，是一种将他 portmgr@ 和 bugmeister@ 职责结合起来的方式。当 Port 过时、陈旧、无法抓取或处于某种失修状态时，维护者会被联系，并抄送 portmgr-feedback@。维护者的任何回复都由 portmgr@ 的各位成员负责设法解决。大多数回复是贡献者的最后努力，他们只是希望自己的 Port 得到更新。近几个月，portmgr-lurkers 的成员在这个岗位上得到了历练。

## 给准 Porter 的建议

为所有 Port 启用 staging 是 Ports 树的未来。在旧的树模型中，你会在临时目录中编译 Port，然后以 root 身份将其安装到目标位置。如果 Port 准备不当，或者安装阶段出了问题，你可能会留下不完整安装的残余。使用 staging 时，你的 Port 在临时目录中构建，然后安装到暂存目录，完成时生成一个 tarball。你的 Port 正是从这个 tarball 安装到最终位置。第一步是从 Port 的 Makefile 中删除 `NO_STAGEDIR=yes`。接下来的步骤因你 Port 的构建系统而异。有时可能只需更改 Makefile 中的某些构建目标，有时则可能需要自定义安装阶段。这正是你作为 porter 需要发挥想象力的地方。好在许多人已经为自己的 Port 启用了 staging，树中已有不少好例子。维护 Port 最单调的任务之一是生成 plist。如果你的 Port 已正确 staging，只需执行命令 `make makeplist`，基础设施就会将列表输出到标准输出，你可以将此输出重定向到 pkg-plist，工作就差不多完成了。（你已经对自己的 Port 做了完整测试，对吧？:-D）如果你的 Port 依赖 cmake 构建，那你的幸运超乎想象。你无需在 Makefile 中为 staging 嵌入任何额外指令，基础设施会自动处理，你只需捕获 plist。更多关于 staging 的信息可阅读 <https://wiki.freebsd.org/ports/StageDir>。

## 为改善 Ports 树尽一份力

在任何时刻，所有 Port 中大约有 20% 到 25% 无人维护。孤儿 Port 也需要更新！如果你系统上安装了其中一个，请考虑收养它。以下 shell 脚本会生成你系统上已安装但没有维护者的 Port 列表：

```sh
cd /usr/ports; grep -F "`for o in \`pkg_info -qao\` ; \ do echo "|/usr/ports/${o}|" ; done`" `make -V INDEXFILE` | \ grep -i \|ports@freebsd.org\| | cut -f 2 -d \|
```

一旦找出了候选 Port，请做一番研究，看它是否需要更新，并提交问题报告来更新并认领该 Port。更多关于收养 Port 的信息见 <http://www.freebsd.org/doc/en/articles/contributing-ports/adopt-port.html>。Ports 树为你提供了大量提升可用性的软件，但这一切不会自己发生。它是用户驱动的努力，所以请以某种方式参与进来，无论是收养一个 Port，还是为其他 Port 提供补丁。

## 未来展望

pkgng 的支持基础设施已经开发了两年有余，将取代旧的 `pkg_*` 支持。现已决定，所有活跃的 FreeBSD 分支上的旧 `pkg_*` 软件将于 2014 年 9 月 1 日停用（EOL）。建议大家在正式投入使用前，先在自己的测试环境中试用 `pkg(8)`。用不了多久，你就会体会到为 Ports 提供完整二进制更新的好处。即使你更愿意从源码编译，也仍能享受现代打包系统带来的便利。关于 pkgng 的更多信息，可查阅 FreeBSD wiki（<https://wiki.freebsd.org/pkgng>）以及本期相关文章。

- <http://fb.me/portmgr> —— “赞”我们
- <http://twitter.com/freebsd_portmgr> —— 关注我们
- <http://blogs.freebsdish.org/portmgr/> —— 我们的博客
- <https://plus.google.com/u/0/communities/108335846196454338383> —— 在 G+ 上 +1 我们

---

**Thomas Abthorpe** 是服务器管理员，在行业内拥有逾 20 年经验。他于 2007 年 8 月获得 Ports commit 权限，2010 年 3 月加入 Ports 管理团队，2012 年 7 月当选 FreeBSD 核心团队成员。在忙完 FreeBSD 事务之余，他在“Bicycles for Humanity”担任见习自行车技师。
