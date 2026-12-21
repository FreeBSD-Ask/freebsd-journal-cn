# 进行中的工作/征求反馈：OccamBSD

- 原文：[WIP/CFT:OccamBSD](https://freebsdfoundation.org/wp-content/uploads/2022/01/WIP.CFT-OccamBSD.pdf)
- 作者：**Tom Jones**、**Michael Dexter**

---

进行中的工作/征求反馈是由 Tom Jones 主持的新栏目，将涵盖一些有趣的、长期进行的项目和工作进展，你可能会想了解，也可能想参与贡献。首期内容是 Tom 与 OccamBSD 作者 Michael Dexter 的对话。

---

## 什么是 OccamBSD？

FreeBSD 可以通过多种方式编译——FreeBSD 操作系统有许多可以有条件构建的组件。可选构建的组件非常强大，它们有助于保持操作系统的模块化，也便于移除构建不需要的功能，无论是否为嵌入式构建。

OccamBSD 是用于构建小型嵌入式 FreeBSD 镜像的工具。它并不逐个复制工具来制作自定义镜像，也不依赖外部的专用构建工具，而是一个 shell 脚本，使用 FreeBSD 的构建基础设施来创建最小镜像，针对三个引导目标——Jail，以及 bhyve 和 Xen 管理程序。

由此生成的最小系统包含大约 400 个文件，分布在三十多个目录中，它并不会让人认不出来，而是让人一窥现代 BSD 诞生之前的 4.4BSD-Lite2 是什么样子。

通过 OccamBSD，我们有了独特的机会，观察大多数构建选项如何实际运作，并探索一个没有“buildworld”的“世界”是什么样子，它提供了一个最小的用户空间，可以在 bhyve 虚拟机上成功登录。

除了 VirtIO 驱动程序外，在 bhyve 下启动所需的最小文件大致代表了所有 FreeBSD 用户始终使用的代码。这一狭窄的范围，可以说正是所有审计、文档和计算机科学教育工作应当开始的地方。否则，FreeBSD 会令新学生或新用户不知所措。

## 为什么它很有趣？

如果你使用 FreeBSD，这凸显了你所用的代码，而且是一项很有收获的练习。

对于 FreeBSD 用户来说，OccamBSD 为你提供了极简系统的示例，也让你有机会思考更小的系统是否适合你。OccamBSD 创建的学习环境更小，因此相比完整的 FreeBSD 环境更容易阅读和推敲；对于课程或学术工作来说，这可能是很好的起点。

## 我如何贡献？

OccamBSD 在 GitHub 上开发。欢迎贡献，你可以通过测试这些工具、编写文档或提交补丁来参与。

OccamBSD 乐于在 GitHub 上接受新的问题，接受通过拉取请求提交的 bug 修复，也欢迎在能找到开发者的任何地方报告成功案例。

[https://github.com/michaeldexter/occambsd](https://github.com/michaeldexter/occambsd)

[https://github.com/michaeldexter/occambsd/issues](https://github.com/michaeldexter/occambsd/issues)

---

**Tom Jones** 希望基于 FreeBSD 的项目能得到应有的关注。他住在苏格兰东北部，并提供 FreeBSD 咨询服务。

**Michael Dexter** 是俄勒冈州波特兰的 OpenZFS 支持服务提供商，喜欢讨论 bhyve 管理程序和 OpenZFS。
