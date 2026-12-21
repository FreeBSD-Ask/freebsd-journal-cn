# Panfrost 驱动程序

- 原文：[The Panfrost Driver](https://freebsdfoundation.org/wp-content/uploads/2021/08/The-Panfrost-Driver.pdf)
- 作者：**Ruslan Bukin**

成熟的操作系统和面向 arm64 平台的新图形驱动程序使我们能够在高端服务器/桌面系统、研究平台、嵌入式环境，甚至是当前的智能手机/个人设备上运行 FreeBSD。

各大科技巨头都在考虑将其硬件迁移——或者已经将其硬件迁移——到 arm64 架构。谷歌刚刚宣布了为其新 Pixel 6 设备设计的 Tensor 芯片；亚马逊打造了 AWS Graviton 处理器；Facebook 正在测试大规模的 arm64 服务器部署，并使用 arm64 SoC 为 Oculus AR/VR 眼镜提供动力。苹果的 M1 SoC 在 MacBook 上首次亮相。许多 Android 设备和谷歌 Chromebook 现在都基于 arm64。

同时，FreeBSD 的 arm64 移植版已晋升为一级平台，不同厂商也推出了一些 arm64 服务器解决方案。FreeBSD 社区中已有一些人把 arm64 机器当作 FreeBSD 桌面使用。

目前最大的 ARM 市场仍然是智能手机（ARM 的市场份额接近 100%）和个人设备。这些设备采用各种基于 ARM 的 SoC，并包含多种外设和网络连接选项（如 5G 等）。不过，SoC 所基于的移动 GPU 选择有限：Vivante、Broadcom VideoCore、Nvidia Tegra、Qualcomm Adreno、Imagination PowerVR、ARM Mali，以及苹果 M1 SoC 中包含的图形。

FreeBSD 不支持这些 GPU，但其中一款 GPU 的工作正在进行中，所以，来说说 ARM Mali GPU 吧。

## Mali GPU

Mali GPU 最初由 Falanx Microsystems A/S（挪威公司）于 2005 年推出，该公司是挪威科技大学研究项目的衍生公司，随后于 2006 年被 ARM 收购。自 2007 年以来，ARM 先后开发了多个版本/微架构的 Mali：Utgard、Midgard、Bifrost 和问世不久的 Valhall。Utgard GPU（Mali 4xx）是 armv7 时代的 GPU，但它仍可见于较新的低端 arm64 系统。ARM 声称它是全球出货量最大的移动 GPU。Midgard（Mali Txxx）和 Bifrost（Mali Gxx）是更新的 GPU，通常包含在基于 arm64 的智能手机或平板电脑中。

Mali GPU 有多个线程用于不同的操作。例如，Midgard GPU 使用复杂的 tiling 架构。它有三个线程负责顶点着色器；tiler 负责将三角形排序到 tile 中并传给片段着色器；片段着色器则对传入的 tile 做最终光栅化（即写入帧缓冲）。

Mali GPU 支持 Vulkan 1.2、OpenGL ES 3.2、OpenCL 1.2（Midgard 架构）、OpenCL 2.0（Bifrost 架构）以及 OpenCL 2.1（Valhall 架构）。Mali GPU 还支持 SPIR-V。

## 软件

ARM 为这些 GPU 编写了自家的专有软件驱动程序。这些是面向 Linux 的二进制 blob。FreeBSD 上没有这些二进制 blob，而在 Linux 上使用它们会使你受限于特定版本的 Linux 发行版/内核和显示子系统。这让你无法按自己的意愿使用机器，也损害了自由开源软件的理念。它也不提供调试代码的途径，还带来安全隐患。它也让内核开发者无法在自己的桌面机器上使用最新的开发内核。不过，好消息是，Mali GPU 目前已有两个开源的逆向工程（RE）驱动程序：Lima 和 Panfrost。

## GPU 开源驱动

图形堆栈由多个组件组成，主要包括用户空间图形驱动程序和其内核部分，但也包括直接渲染管理器（DRM）、内核模式设置（KMS）和 libdrm。

## 用户空间部分（Mesa 库）

图形驱动程序运行在用户空间，负责把图形 API（如 OpenGL、OpenCL 等）转换为每个 GPU 指令集架构（ISA）中的原生指令序列（操作码）。

驱动程序负责构建必须在 GPU 上执行的作业链。一个作业是一系列指令——一组抽象的内存缓冲区，包括临时缓冲区和主数据。作业还会带有一组依赖项（称为“围栏”），作业放到 GPU 线程上执行之前，必须先满足这些依赖项。例如，某个作业可能要先等另一个作业完成。在图形工作负载期间，GPU 每秒要执行几个到几百个作业。作业由图形驱动程序生成，而图形驱动程序是 Mesa Gallium 库的一部分。

### Lima 驱动

![Lima 驱动示意图](../png/2021-0708/the-panfrost-driver-01.png)

你可能听说过 Lima——一款开源的逆向工程 Mali 驱动。它是为 Utgard 微架构设计的，支持 OpenGL ES 2.0（嵌入式）以及 OpenGL 2.1（桌面）。由于 Utgard 硬件的限制，它无法支持更新的 API，如 OpenGL ES 3.2 或 OpenCL/Vulkan。这项工作最初由 Luc Verhaegen 在 2012 年初开发，由 Codethink 赞助。该项目在 2013 年被放弃，并停滞了一段时间，直到 2017 年 6 月，由 AMD 的软件工程师 Qiang Yi 重新启动。

Qiang Yi 开始将驱动程序集成到 Mesa 库中，截至 2019 年 3 月，驱动程序已完全合并。Lima 驱动程序支持各种 armv7 板卡和 Chromebook。尽管 Lima 也许能在 FreeBSD 上顺利构建，但我们尚未为其编写内核部分。

### Panfrost 驱动

另有新项目支持 Midgard 和 Bifrost——大量 arm64 系统都集成了这两种较新的 GPU 架构。该项目是在跟踪 ARM 专有用户空间驱动程序和开源内核驱动程序的基础上完成的。

最初的工作始于 Lima 驱动，旨在支持 Midgard，项目名为 Tamil，但源代码从未发布。随后，多伦多大学的数学专业学生 Alyssa Rosenzweig 创建了新项目，代号 Chai。Alyssa 的目标是为 Midgard GPU（也称为 Mali Txxx 系列）编写自由软件驱动。

Alyssa 完成了大部分 Midgard 的逆向工程和驱动开发。另一个独立项目 BiOpenly 对 Bifrost 展开逆向工程，之后 Chai 项目与 BiOpenly 合并，成为 Panfrost 项目。随后，Alyssa 加入了 Collabora Ltd，继续参与 Panfrost 的开发。

与 Lima 不同，Panfrost 是与 ARM 合作完成的。最初（几乎完全）是由 Panfrost 社区和 Collabora Ltd 自筹资金完成的，但后来，ARM Ltd 加入了该项目，以优化解决方案。ARM 提供了文档，并帮助将 Mali 内核驱动程序推送到 Linux 上游。

### 在 FreeBSD 上的构建说明

以下是如何在 FreeBSD 上构建 Panfrost 用户空间驱动程序的示例：

```sh
git clone https://gitlab.freedesktop.org/mesa/mesa
mkdir build && cd build
meson .. . -Degl=enabled -Dgles1=enabled -Dgles2=enabled -Ddri-drivers= -Dvulkan-drivers=
-Dgallium-drivers=panfrost,kmsro
ninja
```

## Panfrost 内核驱动

我开始开发 Panfrost 内核驱动，目标是首次为 FreeBSD arm64 平台上的移动 GPU 提供支持。GPU 是内存映射设备，就像 arm64 SoC 上的许多其他外设一样。图形堆栈的内核驱动程序提供了一个接口（“胶水”）来连接操作系统和实际的 GPU 硬件。它是图形堆栈中唯一直接访问 GPU 内存映射寄存器的部分。它负责 GPU 电源管理、硬件初始化、GEM 对象管理、GPU 线程管理、MMU 配置、GPU 中断和 MMU 页面错误处理。GPU 内核驱动程序接受来自用户空间的作业，分配缓冲区，设置 MMU 映射，将作业提交到 GPU 执行，并控制 GPU 的整体操作。

由于 Panfrost 驱动程序支持各种 GPU 型号和版本，它还负责为特定型号的硬件问题设置怪癖处理和变通方案。

除了对接 DRM 并处理其请求外，GPU 内核驱动还为其用户空间部分提供 ioctl 接口。ioctl 层主要用于向 GPU 提交作业、管理缓冲区对象（BO）以及 MMU 映射管理。

### IOCTL 调用

内核驱动中实现了一组 ioctl 调用：

1. `panfrost_ioctl_submit` – 用于将作业提交给内核驱动。
2. `panfrost_ioctl_wait_bo` – 等待缓冲区对象（BO）上的最近一次 `panfrost_ioctl_submit` 完成。当多个进程渲染到同一个 BO 并希望等待所有渲染完成时，这个调用是必需的。
3. `panfrost_ioctl_create_bo` – 创建 Panfrost BO。
4. `panfrost_ioctl_mmap_bo` – 用于将 Panfrost BO 映射到用户空间。这不会执行 mmap 操作，而是返回一个偏移量，在 DRM 设备节点上使用该偏移量执行 mmap。
5. `panfrost_ioctl_get_param` – 允许用户空间驱动读取硬件信息，如 GPU 型号、版本、支持的特性等。
6. `panfrost_ioctl_get_bo_offset` – 返回 GPU 地址空间中 BO 的偏移量。
7. `panfrost_ioctl_madvise` – 在缓冲区内容（后备页面）可以暂时释放回操作系统以节省内存时，向内核提供建议。

### MMU

Mali GPU 内置 MMU，因此 GPU 使用的所有缓冲区都采用虚拟地址。MMU 页面表的格式大多与 arm64 CPU MMU 兼容。然而，在这项工作中，发现了一些差异：

- PTE 条目的页面类型位与 CPU MMU 不同。
- 访问标志位的含义相反。
- 一些权限位不一致。
- 控制寄存器与 TLB 维护方式差异极大。

把作业提交给 GPU 之前，我们必须设置 MMU 映射；工作完成后，还必须拆除它们。Mali GPU 的 MMU 支持已在 FreeBSD 上完成开发与审查，并提交到基本系统源码树。它是 arm64 IOMMU 框架的一部分（见 **sys/arm64/iommu** 目录）。最初，与 ARM 系统 MMU（SMMU）类似，GPU MMU 管理例程被引入到 arm64 的 CPU 页面管理（pmap）代码中。后来，有人开始抱怨把 SMMU、GPU 和 CPU MMU 维护在同一个 pmap 中会显著拖慢开发进度，因此我们决定把 SMMU 和 GPU 例程拆分到专门为 IOMMU 新建的 pmap（`iommu_pmap.c`）中。

## KMS

Mali GPU 仅处理渲染。它处理内存中的数据，并将其写回内存。它不包含显示控制器，无法将任何数据输出到显示器。通常，arm64 平台的图形支持由多个硬件组件组成：

- 处理硬件窗口（平面）的视频显示处理器。至少应注册两个平面——主窗口平面和光标平面。当我们在屏幕上移动光标时，该设备会在硬件中把它们混合（把一个图层叠在另一个图层之上），并把最终数据交给显示接口控制器。
- 显示接口控制器，在物理层上将数据输出到显示器。通常，HDMI、DisplayPort、LVDS、MIPI DSI 等接口在此设备中实现。
- 外设，如 I2C/SPI。通常需要 i2c 控制器来读取所连接 HDMI 显示器的信息（分辨率、能力等），或配置 MIPI 显示器。
- GPU 本身。

FreeBSD 应支持这些设备的驱动程序，以及给定平台的时钟框架，因为要把数据传输到显示器，必须配置一组时钟域。

KMS（内核模式设置）是 DRM 的一部分。当注册了多个硬件平面，且有多种分辨率/连接器选项时，用户可以通过它配置输出。

## DRM

直接渲染管理器（Direct Rendering Manager，DRM）是 Linux 和 FreeBSD 中用于管理图形处理单元（GPU）的框架。它旨在支持复杂的 GPU，提供对硬件的统一访问。它还负责内存管理、DMA 和中断处理。

DRM 对外提供 API（一组 ioctls），允许用户空间程序向 GPU 发送命令/数据并配置内核模式设置（KMS）。libdrm 围绕 drm ioctl 调用提供了一组包装器，为用户应用程序简化 API。

我们目前支持两个 DRM/KMS 项目：

### 1. drm-kmod 和 LinuxKPI

DRM 于 2001 年以 Port drm-kmod 的形式出现在 FreeBSD 中，以支持当时的 3D 显卡（也称为 drm1）。从 2010 年到 2012 年，Konstantin Belousov 开发了对新 Intel HD Graphics GPU 的支持，引入了 FreeBSD 基本系统中的新 DRM 支持（drm2）。

新项目 drm-next 于 2017 年左右启动，旨在支持未修改的 DRM。由于上游更新频繁，支持 drm2（图形驱动程序的移植版）变得越来越困难，因为每次更新驱动时，都得通读驱动，把 Linux-KPI 改成 FreeBSD-KPI。

DRM 是在 Linux 内核环境中开发的，因此它使用 Linux 内核 API。为了在 FreeBSD 中“按原样”使用 DRM 代码，我们必须将其调用转换为原生 FreeBSD 原语/API。在新的“drm-next”项目中，我们通过 LinuxKPI 框架来完成这件事。LinuxKPI 最初是由 Mellanox Inc. 和其他公司为存储设备和网络适配器驱动程序开发的，但现在也需要用于从 Linux 导入图形驱动程序。由于许可问题，它们不能并入 FreeBSD 内核（只能作为模块）。

有了 LKPI，把 Linux DRM 驱动程序引入 FreeBSD 更容易，改动也最小，还能与 Linux 上游保持同步。2018 年晚些时候，drm1 和 drm2 从内核移到了 Ports 树，作为 Port drm-legacy-kmod；而 Port drm-next 则采用了原始名称“drm-kmod”。

该 DRM/KMS 驱动程序不仅在 x86 平台上支持大多数现代 Intel HD GPU，在 powerpc 和 arm64 平台上也可用，目标是基于 PCI-e 的 AMD/Radeon 显卡。

我在配备 Radeon PCIe 显卡的 ARM Neoverse N1（arm64）服务器上使用这套 DRM 已有几个月，它运行得非常顺利。

安装驱动程序非常简单：

```sh
cd /usr/ports/graphics/drm-kmod
make install
```

### 2. drm-subtree 和 DRMKPI

新项目“drm-subtree”由 Emmanuel Vadot 和 Michal Meloun 启动，旨在支持基于 FDT 的 arm 和 arm64 系统上的 DRM，目标是把 DRM 移回内核。

在基于 FDT 的平台（如 arm 和 arm64）上，DRM 的情况稍有不同：我们希望将 DRM 保持在内核中，因为它更适合嵌入式环境，并且我们不想从 Linux 导入 arm 图形驱动程序。一个原因是，基于 FDT 的资源（gpio/pinmux/clock/regulator）框架在 Linux 和 FreeBSD 之间不同，这可能让 LinuxKPI 抽象变得非常复杂。此外，驱动程序需要与我们定期从 Linux 导入的 DTS 文件同步。

该项目包括一个新的 DRMKPI 框架，它是 LinuxKPI 的简化版——但仅用于 DRM。在 DRMKPI 中，大多数不再需要的存储/网络代码（如 netdevice/sysfs 代码）已被移除，从而去掉了 Linux task_struct 的大部分字段，最终目标是连 task_struct 本身也一并消除。

在 <https://github.com/evadot/drm-subtree> 上，你可以找到一套可用的 DRM/KMS 驱动程序和适用于 Allwinner、Nvidia Tegra 和 Rockchip SoC 的说明，让显示能在 FreeBSD 下正常工作。

## Panfrost 的目标平台

FreeBSD Panfrost 内核驱动程序是为 Morello 开发板开发的——这是 ARM 与剑桥计算机实验室的合作项目，旨在构建首款支持 CHERI 的 ASIC。该项目由 UKRI 资助，并得到 ARM Ltd 的支持。

该开发板配备的 CHERI CPU 基于 ARM Neoverse N1 SoC——ARM 的首个服务器级架构，Cortex 系列的继任者。尽管 Morello 开发板的 SoC 将包含 Bifrost GPU，但 N1 开发平台没有 GPU，这意味着我们无法用它开发 GPU 驱动程序。

Morello 开发板目前正处于制造的最后阶段，预计今年晚些时候推出。由于目前还没有这块开发板，我们选择了 Rockchip RK3399 作为 Panfrost 内核驱动程序开发的目标平台。RK3399 是成熟且支持良好的 FreeBSD 平台，市场上有许多低成本的单板计算机。它包含一个 Mali Midgard GPU、支持全高清和 4K 的 HDMI 控制器，甚至还有一个 PCI-e 控制器。这是个有趣的平台，因为它可以完全用自由软件运行，包括 GPU 驱动程序。

![用于 Panfrost 内核驱动开发的 rk3399 开发板](../png/2021-0708/the-panfrost-driver-02.png)

## 结果

该项目于 2020 年 11 月开始，大约花了 6 个月才让 Mali GPU 正常工作。大部分时间用于编写 Rockchip DRM 驱动程序（视频引擎、显示控制器）并修复外设驱动程序中的错误。Panfrost 驱动程序最难的部分是弄清楚 MMU 单元的行为、其页面表格式以及缓存管理操作。我还需要为 drm-subtree 添加缺失的功能（以导入 DRM 调度器及其依赖项）。感谢 bsdmips 和 panfrost IRC 频道上的各位给予的帮助和精神支持！

快速测试表明，桌面图形环境性能良好、响应迅速。RK3399 有两个视频显示处理器：Big 和 Little。Big 支持 4K 分辨率，新增的支持则面向 Full-HD 的 Little。Wayland 和 Xorg 都能正常运行，只有内存泄漏之类的小问题（目前正在修复）。

我能够运行 2D 加速桌面、浏览器以及像 **glxgears(1)** 和 **geartrain(1)** 这样的 3D Mesa 演示程序：轻松达到 HDMI 显示器的最大刷新率（60 FPS）。

我期待把主桌面切换到 Morello 开发板，并每天使用我的 Panfrost 驱动。FreeBSD 上的 Panfrost 驱动程序已提交到 GitHub 供审查：<https://github.com/evadot/drm-subtree>。

---

**Ruslan Bukin** 是剑桥大学计算机实验室的高级研究软件工程师。他的主要研究领域是机器相关软件。他领导了多个项目，包括将 FreeBSD 移植到 RISC-V 架构、为 arm64 添加 IOMMU 支持以及为 amd64 提供 Intel SGX 支持。除了 FreeBSD，他还开发了用于研究项目的 MDEPX 嵌入式内核。闲暇时，他喜欢在英国各地骑行。
