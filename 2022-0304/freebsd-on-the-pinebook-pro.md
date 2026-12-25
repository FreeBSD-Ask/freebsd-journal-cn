# Pinebook Pro 上的 FreeBSD

- 原文：[FreeBSD on the Pinebook Pro](https://freebsdfoundation.org/wp-content/uploads/2022/04/FreeBSD-on-the-Pinebook-Pro.pdf)
- 作者：**Jesper Schmitz Mouridsen**

Pinebook Pro 是基于 Rockchip rk3399 的 arm64 笔记本电脑。受全球元件短缺影响（据 Pine64 称），它目前尚未开售。不过，你可能已经有了，却错过了在其上运行 FreeBSD 的机会。本文将介绍如何让 FreeBSD 在 Pinebook Pro 上作为实用的桌面系统运行。如果你没有 Pinebook Pro，我提供的测试镜像和构建步骤同样适用于 RockPRO64 开发板。（U-Boot 除外，RockPRO64 请使用 FreeBSD 自带的版本。）

正如我所说，它基于 rk3399，但它并不是换了外壳的 RockPRO64——它有自己专用的主板。因此，官方的 RockPRO64 构建方案并不适用于此。现在有一些正在审核的补丁能使 Pinebook Pro 成为实用的桌面系统，其中最引人注目的是 Emmanuel Vadot 的 drm 子树以及 Ruslan Bukin 早前撰文介绍的 panfrost 相关工作。此外，Alexander Tymoshenko 编写了实现声音功能的补丁。SleepWalker 在 forums.freebsd.org 上发起了 Pinebook Pro 讨论帖，帖中许多网友贡献了大量工作。如果你想深入了解 FreeBSD 在 Pinebook Pro 上运行的开发历程，这个帖子值得一读。

## 支持的硬件

- **图形堆栈**：Ruslan Bukin 在 panfrost 驱动上的工作，加上 Emmanuel Vadot 在 [drm 子树](https://github.com/evadot/drm-subtree/drm-subtree) 中的相关工作，实现了硬件加速图形。
- **声音**：Alexander Tymoshenko 实现了录音和播放。
- **eMMC 和 SD 卡**：也完全支持。
- **SPI 闪存**：能检测到，但可能仍受到 bug [244146](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=244146) 的影响。
- **PCI 桥**：支持搭配 SSD 使用，尽管在我的测试中 ufs 有些异常表现。
- **CPU**：所有 CPU 都支持，但 FreeBSD 无法充分利用 big.LITTLE 架构，即较快的核心必须跟随较慢核心的频率。
- **USB 2.0 端口**。
- **触摸板和键盘**：触摸板仅能作为简单鼠标使用。
- **网络摄像头**：用 webcamd 可正常工作。

## 不支持的硬件

- **Wi-Fi 和蓝牙**，以及通过 USB-C 的 DP（DisplayPort）功能。
- **USB-C**：用 `gpioctl` 启用后，USB-C 才能以 USB-C 模式工作。但如果你不完全确定该在设备树的哪里查找正确的引脚设置、又该如何设置，请不要尝试。

## 可以运行哪些软件？

我测试过 sway 和 hikari（Wayland），也测试过 X11 搭配几个桌面环境。在此过程中，我发现 openbox 与图形堆栈存在问题：它在窗口边框内并不能正确渲染任何内容。幸运的是，xfwm4 没有这个问题。因此，LXQt 必须将默认的 openbox 替换为 xfwm4。LibreOffice 运行良好。Electron 相关的软件在 FreeBSD 上仅支持 amd64，所以你可能会错过一些基于 Electron 的应用，例如 vscode-oss。Sway 必须回退到 14.1 版本，否则会出现“Cannot use DRM dumb buffers with non-primary DRM FD.”错误。我怀疑这是因为系统中存在两个显卡条目，即 **/dev/dri/card0** 和 **/dev/dri/card1**，而只有 card1 拥有渲染设备，不过我并没有进一步深入研究。于是我改为将 sway 和 wlroots 回退到 Pinebook Pro 上最后一个已知可用的版本。

在 arm64 上，Firefox 或许还有其他应用经常崩溃，除非用 `proccontrol -m aslr -s disable firefox` 禁用 ASLR（地址空间布局随机化）后再启动。另外，为了在 Firefox 中测试 webgl，你可能需要在 `about:config` 中将 `webgl.force-enabled` 设置为 true。webcamd 运行良好并支持内置摄像头，我便在 Nextcloud Talk 中用 Firefox 测试了 WebRTC 通话，效果不错。通话中的屏幕共享也能正常工作，不过一次只能共享一个窗口。VLC 对 `screen:///` 捕获的支持也不理想，所以全屏捕获目前存在一些问题。我还在 YouTube 上观看了全屏视频，没有出现任何异常。需要注意，这项工作基于 14-CURRENT，默认的软件包仓库并非按季度构建，所以部分软件包偶尔会构建失败，因而缺失。

## 引导过程

不支持视频的 U-Boot 版本（即启动时屏幕上什么也不显示的版本）太旧，派不上用场。此外，我在测试镜像中跳过了面板驱动，所以面板必须由 U-Boot 启动。背光功能显然也依赖于较新的 U-Boot。我用得最成功的版本是 2021.7，本文撰写时 FreeBSD Ports 中收录的正是这个版本。

NetBSD 注意到面板在热重启时会出现故障。他们提供了一个补丁，我强烈推荐使用，因为面板在热重启时似乎会以一种极其不正确——而且可能对面板非常不利——的状态启动。NetBSD 的这个补丁经适配进入 FreeBSD Ports 树，并包含在测试镜像中。

如果你使用 FreeBSD U-Boot 从 eMMC 启动，需要知道它默认不会从 SD 卡启动。在这种情况下，要从 SD 卡启动，你应当按任意键停止自动启动，然后输入 `run bootcmd_mmc1`。请注意，U-Boot 下的键盘支持不太完善，它确实能输入，但最好放慢速度敲。你也可以完全禁用 eMMC，直接从 SD 卡试用测试镜像。这样可以避免 U-Boot 版本问题，但使用笔记本内部 eMMC（较为脆弱）的断电开关会稍显不便。打开笔记本很容易，只是我认为那个开关的位置很糟糕。因此，如果你使用的是原版 Manjaro 或 Debian 安装，可能需要以同时更新 U-Boot 的方式升级，或者将 FreeBSD 安装到 eMMC 上，抑或按上述方式使用其断电开关。

此外，切记，用于引导的 U-Boot 应当是打过补丁的版本。

## 快速开始

稍后我会介绍如何从源码安装，但你可以直接从 [GitHub](https://github.com/jsm222/drm-subtree/releases) 获取测试镜像，以及后面提到的修改后的软件包。

如果你禁用了 eMMC，或者为 Pinebook Pro 装好了补丁版 U-Boot（你可以在 [这里](https://github.com/jsm222/u-boot-pinebookpro/releases/tag/0.1) 找到），那么就可以开始了。请注意，**RELEASE(7)** 默认创建了两个不安全的用户：`root`（密码：`root`）和 `freebsd`（密码：`freebsd`）。SSH 也是默认启用的。这样的默认设置适用于 ARM 开发板，但对于笔记本来说并不太合适。此外，别忘了将自己的用户添加到 `video` 组，否则图形堆栈将无法访问图形设备节点。

## 联网

网络连接当然是必需的，但目前内置 Wi-Fi 仍然不受支持。我选用了芯片组受 `rtwn_usb` 支持的 Wi-Fi 网卡。如果你有 PCI 桥扩展，也可以在 M.2 插槽中装一张 Wi-Fi 网卡；不过我自己没有试过。此外，你的手机也可以通过 USB 共享网络，让 Pinebook Pro 联网。

对于 Wi-Fi 网卡，你需要知道如何通过命令行连接。我建议你马上编辑 **/etc/rc.conf**，具体请参考 FreeBSD [手册](https://docs.freebsd.org/en/books/handbook/advanced-networking/#network-wireless)。如果使用手机共享网络，运行 `dhclient ue0` 即可。

## 如何在 amd64 上交叉编译 FreeBSD 源码

测试镜像基于 14-CURRENT，提交哈希为 `c9e023541aef`。要构建它，你可以使用我的 `PINEBOOKPRO.conf` 和 `release.sh`，它们可以在 [people.freebsd.org/~jsm/pbp](https://people.freebsd.org/~jsm/pbp) 找到。

```sh
./release.sh -c arm64/PINEBOOKPRO.conf
```

但编译需要一段时间。（在 10 代 10 核 Intel CPU 上大约需要 1.5 到 2 小时。）

在撰写本文时，Panfrost 仍在开发中，因此我修改了 Ruslan Bukin 针对 `drm-subtree` 提交的最新 PR，让它不再使用连续内存：在相对较高的负载下（比如在 Firefox 中运行 [webglsamples.org](https://webglsamples.org) 的水族馆示例），Pinebook Pro 的连续空闲内存似乎会不够用。我把 Panfrost 构建成模块，因为把它编译成设备后，系统启动时会崩溃。要构建该模块，可以 `chroot` 到 `release.sh` 的 `scratchdir` 目录，在 **/usr/src** 下设置以下环境变量：

```sh
setenv TARGET arm64
setenv WORKSPACE /usr
setenv MAKEOBJDIRPREFIX $WORKSPACE/obj/
setenv ROOTFS $WORKSPACE/rootfs
setenv SRC /usr/src
setenv MAKESYSPATH $SRC/share/mk
```

使用：

```sh
make buildenv TARGET_ARCH=aarch64 BUILDENV_SHELL=/bin/sh
```

我写好了 `Makefile`，并修了一些编译错误，改动仅限于添加函数原型和修正 `printf` 格式字符串。在 `buildenv` 中，将目录切换到 **/usr/src/sys/dev/drm/panfrost**，然后执行以下命令：

```sh
make
make DESTDIR=$ROOTFS install
```

之后，只要修改 `panfrost_gem.c` 中的以下代码，就能方便地试验连续内存：

```sh
-   if (1 == 1)
+   if (1 == 0)
        panfrost_alloc_pages_iommu(bo);
    else
        panfrost_alloc_pages_contig(bo);
```

它没有 `sysctl` 开关，只能改代码。详见 `drm-subtree` 的讨论，pull [#13](https://github.com/evadot/drm-subtree/pull/13)。

## Ports 和修改后的软件包

如前所述，我将 `sway`、`wlroots` 和 `hikari` 回退到了较早的版本。同时，我修改了 `libdrm`，以便通过此 [补丁](https://gist.github.com/jsm222/7df208cc5a72918a70cfbef8ee15b51b) 检测 `panfrost`。`hikari` 还需要一个小补丁来修复其参数解析 [问题](https://hub.darcs.net/raichoo/hikari/issue/20)。此外，我也修改了 `mesa-dri` 和 `mesa-libs`，以便编译 `panfrost` 驱动并启用 `gles1` 和 `gles2`，也就是按 Ruslan Bukin 文章里描述的方式编译。

这些软件包都预编译好了，可直接下载；如果你更愿意从源码构建，也有 Ports 树的补丁。你可以利用 `pkg lock` 功能，防止 `pkg` 命令重新安装这些修改后的软件包。只需运行 `pkg lock <pkgname>`。在我的系统上，我锁定了以下软件包：

```sh
hikari-2.3.2
libdrm-2.4.109,1
mesa-dri-21.3.6
mesa-libs-21.3.6
sway-1.6.1_2
wlroots-0.14.1_2
```

## 给 RockPRO64 用户的注意事项

RockPRO64 用户请注意：别忘了在测试镜像上重新安装 Ports 中的 RockPRO64 U-Boot；另外，音频并未打补丁。

---

**Jesper Schmitz Mouridsen** 是自学成才的系统管理员和开发者，目前担任系统管理员，工作主要围绕 OpenStack。他是 FreeBSD Ports 的提交者，主要关注 `LXQt`，也是 **rtsx(4)** 的合著者。工作之余，他喜欢骑车，也是个自行车迷。
