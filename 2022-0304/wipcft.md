# 进行中的工作/征求反馈：Lumina 桌面征集开发人员

- 原文：[WIP/CFT: Lumina Desktop Calls for Developers](https://freebsdfoundation.org/wp-content/uploads/2022/04/wipcft.pdf)
- 作者：**Tom Jones**、**JT Pennington**

在自由桌面（Free Desktop）领域，桌面环境（Desktop Environment）选择丰富多样。从仅包含窗口管理器和一些装饰性工具的极简环境，到 Mate、KDE 和 Gnome 这类可以媲美 macOS 或 Windows 的桌面环境，应有尽有。

然而，在这个领域里，专门面向 BSD、且采用自由许可证的项目却相对稀缺。Lumina 桌面环境填补了这一空白。Lumina 最初由 Ken Moore 创建，旨在为 TrueOS 提供采用 BSD 许可证的桌面环境。它可以在任何操作系统上运行，在适当支持下，它以基于 FreeBSD 的平台为目标。

这使得 Lumina 能够支持 FreeBSD 特有的功能，并与 FreeBSD 的桌面环境接口良好衔接。

目前，Lumina 的开发由 JT Pennington 领导。你可能听说过他——他是优秀播客 BSDNow 的幕后功臣（作为该节目的主持人，我可以夸一夸我们自己）。JT 曾参与 PC-BSD 和 TrueOS 项目，正是在那里，他结识了 Ken Moore。当 Ken 的工作事务让他难以投入想要的时间时，JT 接手了该项目。

JT 代表 Lumina 寻求帮助，以推动项目继续向前发展。他有一些项目构想，但这些构想略微超出了他能投入的时间——这些构想将推动桌面环境向前迈出一大步。

## 公开的项目请求

在 Lumina 官网的博客 <https://lumina-desktop.org/post/2022-02-08/> 中，JT 发布了三个领域的帮助请求：

- 将构建系统从 Qmake 迁移到 Cmake
- 重写 Lumina 文件管理器
- Lumina 2.0 窗口管理器

### 将构建系统从 Qmake 迁移到 Cmake

Qmake 是 QT 的项目构建系统，但它开始成为移植到 Linux 发行版的障碍（在 FreeBSD 中可能也是一个麻烦）。在这方面的帮助将扩大 Lumina 的用户群与测试群体，而更大的测试群体意味着更好的桌面环境。

### 重写 Lumina 文件管理器

Lumina 文件管理器的独特之处在于它能够快速与操作系统集成。它提供了特定于 ZFS 的功能，能够以简单方便的视图访问快照，这是其他文件管理器都没有的功能。

Lumina-FM 已具备重写条件，是时候从它现有的优秀功能中吸取经验，并加入更多定制选项。JT 的博客文章详细列出了一些他对更好的文件管理器的想法，包括按文件层级细分的磁盘使用情况，以及能识别网络驱动器的更好的缩略图缓存。

### Lumina 2.0 窗口管理器

Lumina 窗口管理器的 2.0 版本不需要引入宏大的新功能，而是需要更新和增强，以便取代目前作为 Lumina 基础的 Fluxbox 窗口管理器。

首先，Lumina 窗口管理器需要与 Fluxbox 达到功能对等，接下来则是添加一些 Fluxbox 明显缺失的功能，比如从任意角落调整窗口大小，以及屏幕角落吸附等现代功能。

像 Wayland 兼容性这样的高级功能可以稍后再加，但首先 Lumina 项目需要一个可用的窗口管理器。

## 如何贡献

Lumina 使用 QT 作为其窗口工具包的基础。想要提供帮助，你需要了解（或愿意学习）C++ 和 QT 接口。改进文件管理器和构建系统，还分别需要了解或愿意学习大量关于 ZFS 和 cmake 的复杂细节。

Lumina 及其网站都在 GitHub 上 <https://github.com/lumina-desktop/lumina>，该项目欢迎通过拉取请求提交错误修复和新功能，也欢迎通过 issue 报告错误或提出功能请求。

Lumina 是 BSD 生态系统中的重要部分，如果你有时间以任何形式贡献，Lumina 项目都会很高兴听到你的消息。

---

**Tom Jones** 希望基于 FreeBSD 的项目能获得应有的关注。他住在苏格兰东北部，并提供 FreeBSD 咨询服务。
