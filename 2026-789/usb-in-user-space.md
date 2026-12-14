# 用户空间中的 USB

- 原文：[USB in User Space](https://freebsdfoundation.org/our-work/journal/browser-based-edition/production-deployments/usb-in-user-space/)
- 作者：**Rick Parrish**

## USB 工具简介：如何编写自己的自定义 USB 工具或用户空间驱动

本文先概述 FreeBSD 自带的 USB 工具。随后面向开发者，介绍 **libusb20(3)** 访问库。这个库提供了一种对开发者友好的方式，用来与通用 USB 内核模块交互，无需再把字节硬塞进 **ioctl(2)** 调用。

### FreeBSD 上的 USB 工具

下面概述一些无需写代码就能使用的工具，并附上手册对应章节的参考。想了解 FreeBSD 上 USB 的总体情况，可以看[架构手册第 13 章](https://docs.freebsd.org/en/books/arch-handbook/usb/index.html)。

**USB 存储与 OTG** [存储（第 21 章）](https://docs.freebsd.org/en/books/handbook/disks/)是另一头完全不同的怪兽，这里不谈。OTG 或 [gadget 模式（第 29 章）](https://docs.freebsd.org/en/books/handbook/usb-device-mode/)也一样。

**USB HID**（键盘与鼠标）工具 [usbhidaction](https://man.freebsd.org/cgi/man.cgi?query=usbhidaction(1)) 可以监视 HID 接口，等待遥控器发来的按键。一个典型用法是配置键盘，让特殊的“Fn”键触发与 OEM 丝印相符的动作，比如静音、调高或调低音量、调节屏幕亮度、开关 Wi-Fi 等。作为 usbhidaction 的搭档，可以看看 [usbhidctl](https://man.freebsd.org/cgi/man.cgi?query=usbhidctl)。

**USB 网络共享**（[第 35 章](https://docs.freebsd.org/en/books/handbook/advanced-networking/#network-usb-tethering)）每当我需要笔记本上网、Wi-Fi 却不配合时，都可以退回到 USB 网络共享，用智能手机提供的数据上网。把手机连到笔记本，在手机上打开 USB 网络共享。查看 **dmesg(8)** 应该会看到一个新设备 `ue0`。唯一的小窍门是在新接口上运行 dhclient。其实很简单——以 root 身份运行 `dhclient ue0`。下面这条 **devd(8)** 规则可以让它自动完成。

```sh
notify 20 {
    match "system" "ETHERNET";
     match "type"  "IFATTACH";
     match "subsystem" "ue[0-9]+";
     action "/sbin/dhclient $subsystem";
};
```

**ls(1)** 也许你还不知道，USB 设备节点出现在 **/dev/ugenX.Y** 和 **/dev/usb/X.Y.Z** 下，其中 X、Y、Z 是十进制数字。我认为 **ls(1)** 最适合用来查看某个节点的组和用户访问权限。**/dev/ugenX.Y** 设备节点指整个 USB 设备。例如：

```sh
$ ls -la /dev/ugen*
lrwxr-xr-x  1 root wheel 9 Jul 27 19:59 /dev/ugen0.1 -> usb/0.1.0
lrwxr-xr-x  1 root wheel 9 Jul 27 19:59 /dev/ugen0.2 -> usb/0.2.0
lrwxr-xr-x  1 root wheel 9 Jul 27 19:59 /dev/ugen0.3 -> usb/0.3.0
lrwxr-xr-x  1 root wheel 9 Jul 27 19:59 /dev/ugen1.1 -> usb/1.1.0
lrwxr-xr-x  1 root wheel 9 Jul 27 19:59 /dev/ugen1.2 -> usb/1.2.0
lrwxr-xr-x  1 root wheel 9 Jul 27 19:59 /dev/ugen1.3 -> usb/1.3.0
lrwxr-xr-x  1 root wheel 9 Jul 27 19:59 /dev/ugen1.4 -> usb/1.4.0
lrwxr-xr-x  1 root wheel 9 Jul 27 19:59 /dev/ugen2.1 -> usb/2.1.0
lrwxr-xr-x  1 root wheel 9 Jul 27 19:59 /dev/ugen2.2 -> usb/2.2.0
```

注意，**/dev/ugenX.Y** 设备节点都是指向 **/dev/usb/X.Y.0** 设备节点的符号链接（即第三位数字始终为零的设备节点）。下面是 **/dev/usb/X.Y.Z** 设备节点的一个示例列表：

```sh
$ ls -la /dev/usb
dr-xr-xr-x   2 root wheel     512 Jul 27 19:59 .
dr-xr-xr-x  13 root wheel     512 Jul 27 14:59 ..
crw-------   1 root operator 0x2f Jul 27 19:59 0.1.0
crw-------   1 root operator 0x45 Jul 27 19:59 0.1.1
crw-------   1 root operator 0x80 Jul 27 19:59 0.2.0
crw-------   1 root operator 0x84 Jul 27 19:59 0.2.4
crw-------   1 root operator 0x85 Jul 27 19:59 0.2.5
crw-------   1 root operator 0x86 Jul 27 19:59 0.2.6
crw-------   1 root operator 0x87 Jul 27 19:59 0.2.7
crw-------   1 root operator 0x88 Jul 27 19:59 0.2.8
crw-------   1 root operator 0x89 Jul 27 19:59 0.2.9
crw-------   1 root operator 0x8e Jul 27 19:59 0.3.0
crw-------   1 root operator 0x90 Jul 27 19:59 0.3.1
crw-------   1 root operator 0x91 Jul 27 19:59 0.3.2
```

……为节省篇幅省略……

```sh
crw-------   1 root operator 0x33 Jul 27 19:59 2.1.0
crw-------   1 root operator 0x43 Jul 27 19:59 2.1.1
crw-------   1 root operator 0x82 Jul 27 19:59 2.2.0
crw-------   1 root operator 0x8a Jul 27 19:59 2.2.1
```

这些 **/dev/usb** 设备节点中，许多并不以零结尾。以非零结尾的节点，是同一设备提供的额外端点/接口组合。在上面的 **/dev/usb** 示例中，`2.1.0` 和 `2.1.1` 属于同一设备。同样，`2.2.0` 和 `2.2.1` 也是同一设备。

**dmesg 与 usbconfig** 运行 **usbconfig(8)** 可以查看已连接的 USB 设备。以 root 运行，输出会有趣得多。以普通用户运行时，它会告诉你哪些设备可访问。如果想要的设备没有出现，你可能需要创建一条 devd 规则，在设备接入时给自己授予访问权限。Linux 上的对应工具大概是 lsusb。**dmesg(8)** 会记录 USB 设备的接入与断开事件。插入设备后不久，查看 **dmesg(8)** 的尾部，就能看到分配了哪个设备节点。下面是一个例子，我拔下又插回了两个不同的 USB 适配器。

```sh
ugen0.2: <Realtek 802.11ac WLAN Adapter> at usbus0 (disconnected)
ugen0.2: <Realtek 802.11ac WLAN Adapter> at usbus0
ugen0.5: <Logitech USB Receiver> at usbus0 (disconnected)
ugen0.5: <Logitech USB Receiver> at usbus0
```

多数 USB 设备由 FreeBSD 内核模块支持，这些模块把主机层面的操作映射成 USB 设备能理解的东西，例如读取鼠标按键，或者与 Wi-Fi 适配器之间收发 IP 包。有些设备足够奇特，没有现成的内核模块；或者设备厂商干脆提供一套用户空间库，省去内核模块。如今，从用户进程直接与 USB 设备对话，最可移植、也最流行的方式是通过 **libusb(3)** 访问库，许多操作系统都提供它。FreeBSD 有自己的实现。在 FreeBSD 的 **libusb(3)** API 实现底下，是一套 FreeBSD 原生的访问库 API，它比 libusb API 有一些优势。本文关注的就是 FreeBSD 独有的原生访问库 API。

接下来，我们看看原生 USB API——**libusb20(3)**——并严格使用 FreeBSD 原生组件，写出自己的 **usbconfig(8)** / lsusb 实现。除了 FreeBSD 标准配置里的内核模块，我们不需要任何新模块。USB API 提供了所需的一切：定位想要的 USB 设备，像打开文件或 tty 设备那样打开它，再发送命令控制设备。与任何 USB 设备对话的第一步，都是从当前已连接的 USB 设备列表中识别出目标设备。在 shell 提示符下，以 root 权限登录后运行 `usbconfig list`，就能看到有哪些设备。示例输出：

```sh
ugen0.1: <XHCI root HUB Intel> at usbus0, cfg=0 md=HOST spd=SUPER (5.0Gbps) pwr=SAVE (0mA)
ugen1.1: <EHCI root HUB Intel> at usbus1, cfg=0 md=HOST spd=HIGH (480Mbps) pwr=SAVE (0mA)
ugen2.1: <EHCI root HUB Intel> at usbus2, cfg=0 md=HOST spd=HIGH (480Mbps) pwr=SAVE (0mA)
ugen0.2: <AC600 wireless Realtek RTL8811AU [Archer T2U Nano] TP-Link> at usbus0, cfg=0 md=HOST spd=HIGH (480Mbps) pwr=ON (500mA)
ugen2.2: <Integrated Rate Matching Hub Intel Corp.> at usbus2, cfg=0 md=HOST spd=HIGH (480Mbps) pwr=SAVE (0mA)
ugen1.2: <Integrated Rate Matching Hub Intel Corp.> at usbus1, cfg=0 md=HOST spd=HIGH (480Mbps) pwr=SAVE (0mA)
ugen0.3: <Nano Receiver Logitech, Inc.> at usbus0, cfg=0 md=HOST spd=FULL (12Mbps) pwr=ON (98mA)
```

USB 设备主要靠一对 16 位标识来辨认：厂商 ID（VID）和产品 ID（PID）。要查看每个设备的 VID 和 PID，运行 `usbconfig dump_device_desc`。VID 和 PID 通常显示为四位十六进制数。如果有两个或更多设备的 VID 与 PID 相同，往往还能靠序列号区分。在 USB 世界里，序列号是字母数字字符串（不是整数），不限于十进制数字。如果两个或更多设备的 VID、PID 和序列号都相同，它们或许还能靠 USB 总线区分。为特定设备编写的程序可以枚举所有设备，寻找具有目标 VID 和 PID 的候选，然后把匹配列表呈现给用户，或者干脆挑第一个。

**接口与配置** USB 设备会呈现一个或多个接口。这主要是为了让一个 USB 设备承担多种功能。处理批量传输和等时传输时，你需要指定接口。**usbconfig(8)** 工具可以列出给定设备声明的所有接口。

```sh
usbconfig -d ugen0.1 dump_curr_config_desc
```

本文只使用默认配置，但有些设备支持多种配置。**usbconfig(8)** 可以显示所有配置。

```sh
usbconfig -d ugen0.1 dump_all_config_desc
```

注意，我没有细讲接口和配置。它们的含义和数量因设备而异，可能性太多，这里无法深入。知道它们存在就好。

**devd(8)** 本文的要点是编写用户空间代码——而非内核代码——来访问设备，并且不需要提权（root）访问。在设备节点上精准地执行一次 **chmod(1)** 或 **chown(1)**，就能不再需要 root。

一条小小的 **devd(8)** 规则就能让这一步自动化。一个偷懒的办法是：先把目标设备拔下，插进空闲的 USB 口，再看 **dmesg(8)**，确认分配了哪个设备节点。拿到 VID 和 PID 后，一条简单的 devd 规则就能在设备每次重新接入主机时替你调整权限。用 **ls(1)** 验证 ugen 设备节点的权限。作为辅助，我们可以先建一条只负责记录日志的 **devd(8)** 规则。

```sh
notify 100 {
       match "system"          "USB";
       match "subsystem"       "DEVICE";
       match "type"            "ATTACH";
       match "vendor"          "0x1234";
       match "product"         "0x5678";
       action "logger $cdev device ";
};
```

*match “vendor”* 子句匹配四位 VID，`0x` 前缀表示该值是十六进制。*match “product”* 子句匹配四位 PID，同样带 `0x` 十六进制前缀。上面的片段会在设备接入时记录设备节点。看到这样的日志消息，就说明规则的匹配子句生效了。USB 设备通常支持多个接口。如果我们成功记录了设备接入，就可以再加一条规则，对接口动手，修改组和用户权限。在把命令写进 **devd(8)** 规则之前，应当先手工试一遍。**chown(1)** 可以同时指定组和用户，像这样：

```sh
chown ordinary:wheel /dev/ugen1.2
chown ordinary:wheel /dev/usb/1.2.*
```

这里假定目标是让用户 `ordinary` 获得权限，而他恰好属于 `wheel` 组。按需修改即可。实际的 **devd(8)** 规则 action 子句要复杂一些，因为我要同时处理 **/dev/ugenX.Y** 节点和关联的 **/dev/usbX.Y.Z** 节点。完整片段如下：

```sh
notify 100 {
       match "system"          "USB";
       match "subsystem"       "INTERFACE";
       match "type"            "ATTACH";
       match "vendor"          "0x1234";
       match "product"         "0x5678";
       action "cdev=$cdev; usb=$(expr ${cdev} : 'ugen\([0-9]\.[0-9]\)'); chown -h ordinary:wheel /dev/${cdev}; chown -h ordinary:wheel /dev/usb/${usb}.*";
};
```

记得用 **ls(1)** 验证所有权是否正确应用。

**usbipd(8)** **usbipd(8)** 守护进程与配套的 **usbip(8)** 命令可以连接远程主机上的 USB 设备。该工具兼容 Linux 上广为人知的 USB-over-IP 实现。你的 FreeBSD 主机既可以当客户端，也可以当服务器——或者两者兼做。

我在 localhost 上做了测试，挑的是主机上显示为 `ugen0.3` 的设备。下面是步骤和结果。

```sh
git clone https://github.com/hackermaskee/freebsd-usbip
cd freebsd-usbip
make kmod
make
[sudo|doas|mdo]make install

[sudo|doas|mdo]vi /etc/rc.conf
usbipd_devices="ugen0.3"
usbipd_enable="YES"

[sudo|doas|mdo]kldload vhci
[sudo|doas|mdo]service usbipd start
[sudo|doas|mdo]usbip attach -r loocalhost -b ugen0.3
```

这时，usbconfig 会把该设备列出两次，像这样：

```sh
$ usbconfig
ugen3.2:  at usbus3, cfg=0 md=HOST spd=HIGH (480Mbps) pwr=ON (500mA)
ugen0.3:  at usbus0, cfg=0 md=HOST spd=HIGH (480Mbps) pwr=ON (500mA)
```

`ugen3.2` 设备节点是 `ugen0.3` 的复制品。访问任一设备（这里用 rtl_test）效果相同。值得一提的是，新设备节点也遵守了我的 devd 规则。

### libusb20(3)

**libusb20(3)** 是 FreeBSD 自己的访问库，让进程直接与 USB 设备对话，而不必通过某个特定领域的内核模块间接进行。通用 USB 内核模块暴露 **ioctl(2)** 接口，把常见的 USB 操作提供给用户空间。**libusb20(3)** 访问库提供了一种对开发者友好的方式，用来与通用 USB 模块交互，无需再把字节硬塞进 **ioctl(2)** 调用。管理 USB 设备涉及以下部分：

1. **devd(8)**
2. 设备枚举
3. 传输
   - 控制传输
   - 批量传输
   - 中断传输
   - 等时传输

**devd(8)** 已经讲过了。

**枚举** 要找到应用所需的特定设备，就必须能枚举 USB 设备。下面是一些实现这一点的代码片段。我假定你会读写 C 或 C++。源文件需要这些 include 语句。

```c
#include <libusb20.h>
#include <libusb20_desc.h>
#include <dev/usb/usb_ioctl.h>
```

枚举涉及以下函数：

- libusb20_be_alloc_default
- libusb20_be_device_foreach
- libsub20_dev_get_device_desc
- libusb20_be_free

**libusb20(3)** 用后端（backend，简称 BE）来定位设备。说清楚一点，这跟 ZFS 的启动环境（BE）毫无关系，完全是两码事。理论上你可以自己写一个后端，用来创建模拟 USB 设备以便测试，或者做点类似 USB over TCP 的东西。到目前为止，我还没见过有人用这种方式实现 USB over IP。这里只需要默认后端——不过本文末尾会描述一个纯软件的模拟 USB 设备。调用 **libusb20_device_foreach(3)** 可以逐个节点枚举设备列表。**libusb20_dev_get_device_desc(3)** 能提供设备节点的更多细节，对枚举可能有用。下面的代码片段假定存在一个外部函数 `candidate`，匹配 VID 和 PID 时返回 true，否则返回 false。

```c
bool (*candidate)(uint16_t vid, uint16_t pid);
```

它还假定有一个 `acceptable` 函数，当 `usb_device_info` 数据对应用来说可接受时返回 true。

```c
bool (*acceptable)(struct usb_device_info *info);
```

至于什么算可接受，由你决定。

```c
libusb20_device *handle = nullptr;

libusb20_device *walker = nullptr;
auto be = libusb20_be_alloc_default();
if (be == nullptr)
{
   printf(stderr, "libusb20_be_alloc()\n");
   return false;
}

// 为 true 表示找到了合适的设备，可以停止查找。
bool okay = false;
walker = libusb20_be_device_foreach(be, walker);
while (walker != NULL)
{
   auto ddp = libusb20_dev_get_device_desc(walker);
   // VID 和 PID 匹配吗？
   if ( candidate(ddp->idVendor, ddp->idProduct) )
   {
       // 匹配：打开它，获取更多信息。
       if (libusb20_dev_open(walker, reserve) == LIBUSB20_SUCCESS)
       {
           struct usb_device_info info{};
           libusb20_dev_get_info(walker, &info);
           // 可以检查 usb_device_info 的内容，
           // 进一步区分此设备与其他设备。
           okay  = acceptable(walker, info);
           if (okay)
           {
               handle = walker;
               libusb20_be_dequeue_device(be, walker);
               break;
           }
           // 不是想要的设备，继续查找。
           libusb20_dev_close(walker);
       }
   }
   walker = libusb20_be_device_foreach(be, walker);
}
libusb20_be_free(be);
return okay;
```

上面的代码可以改成返回一组 `usb_device_info` 对象，作为候选列表呈现给用户。照现在这样写，代码返回第一个它认为可接受的候选设备指针。注意传给 **libusb20_dev_open(3)** 的那个 *reserve* 参数，讲到传输时会解释它的用途。找到合适的设备后，调用 **libusb20_be_dequeue_device(3)** 把设备从设备列表中移除。这是一种预留设备的方式，不过没有我希望的那么有用。如果你重新枚举同一份设备列表，它不会在那里。然而，在同一进程或另一进程中调用 **libusb20_be_device_foreach(3)**，会创建一份包含该设备的新列表。这并不会给你对设备的独占访问。既然拿到了设备指针，下一步就是用 **libusb20_dev_open(3)** 打开设备。此后我们一直使用同一个设备指针，没有单独的设备句柄。这不会授予独占访问。一种补救办法是在设备上放置建议性锁，但这只有在所有参与方都遵守建议性锁时才有效。我个人觉得让两个进程共享一个 USB 设备（比如温湿度传感器）挺酷，不过这属于少见场景。有人讨论过扩展 **libusb20(3)** ABI，让它接受独占使用标志，但至今没有实现。

设备打开之后，我们就能做些有意思的事了。一是获取设备信息，二是执行四种传输之一。这四种传输是什么？**控制传输**最常见。它们是短的、设备专用的命令。每条命令由一个 8 字节头部和可选负载组成。有的把数据发给设备，有的从设备取回数据。为简单起见，控制传输通常同步进行。**中断传输**是一种低带宽、偶发的传输。键盘和鼠标就是使用中断传输的两个主要例子。由于它们通常由内核模块处理，本文不讨论中断传输。**等时传输**与**批量传输**非常相似，只是等时传输对交付提供一些额外保证（保证无法满足时就失败）。我主要跟批量传输打交道，但机制非常相似，需要做等时传输的人可以套用批量传输的例子。

在描述传输之前，先打个不太严谨的比方：把“ugen”或通用 USB 设备比作 **/dev/tty** 串口。在串口上，必须先设置波特率、每字符位数、起始位与停止位、校验位，然后才能收发字符数据。这一步类似于向 USB 设备发号施令的控制传输。串口字符数据的收发，则类似于 USB 的批量传输或等时传输。

**控制传输** 控制传输常用于初始化设备，或把设备置于某种特定工作模式。控制传输有两个方向——IN 或 OUT。它有一段固定部分（`LIBUSB20_CONTROL_SETUP_DECODED`），还有一段可选的数据部分。`libusb20_dev_request_sync` 函数带有一个参数，用来捕获传输的字节数。这是“额外”字节的数量，即在 setup 头部所占字节之外的数据。

```c
struct LIBUSB20_CONTROL_SETUP_DECODED setup;
```

这个宏把上面的结构体初始化为合理的起始值。

```c
LIBUSB20_INIT(LIBUSB20_CONTROL_SETUP, &setup);
```

成员 `bmRequestType` 一般是两个值之一——用于输入或输出。

```c
setup.bmRequestType = LIBUSB20_REQUEST_TYPE_VENDOR | LIBUSB20_ENDPOINT_OUT;

setup.bmRequestType = LIBUSB20_REQUEST_TYPE_VENDOR | LIBUSB20_ENDPOINT_IN;
```

```c
setup.bRequest = request;
setup.wIndex = index
setup.wValue = value;
setup.wLength = length;
```

上面四个参数的确切值因设备而异。`wLength` 是额外字节数。对于 `LIBUSB20_ENDPOINT_OUT` 请求类型，它是要写入 USB 设备的额外数据字节数。对 Web 开发者来说，这大致相当于 HTTP/POST。当然，你“post”的对象是 USB 设备，不是 HTTP Web 服务器。

```c
int status = libusb20_dev_request_sync(dev, &setup, data, &actual, TIMEOUT, 0);
```

*dev* 是设备指针。*setup* 是 `LIBUSB20_CONTROL_SETUP_DECODED` 的实例。下面的 *data* 是指向可选额外数据的指针。*actual* 捕获实际传输的额外字节数。对于 `LIBUSB20_ENDPOINT_IN`，*actual* 可能小于或等于 `setup.wLength` 中指定的值。对 Web 开发者来说，这大致相当于 HTTP/GET。`libusb20_dev_request_sync` 会阻塞，直到控制传输完成。下面的批量传输示例不是同步的，因此可以发出重叠的请求。我避免重叠的控制传输，因为下一次控制传输往往取决于上一次是否成功（以及它返回的数据）。

**中断传输** 大多数支持中断传输的设备都有配套内核模块，因此很少需要从用户层编程访问。

**批量传输** 批量传输可以发送或接收数据块，很像通过套接字或文件句柄传输数据。有些设备会限制批量/等时传输的大小。我支持过的一些芯片组要求传输大小必须是 512 字节的倍数。

对于流式数据（比如音频或视频），要在延迟与开销之间取得平衡。如果把 1 MB 数据拆成单个 512 字节的块来传，就是 2048 个请求；也可以把同样的数据放在一个请求里发送。块越大，CPU 开销越低，但如果你想中途停止流式传输或更换内容，延迟代价也越大。把块大小调整到与目标帧率（比如 30 fps）匹配，就能比“一块数据够传一分钟”这类设置更早暂停传输。

假设你在以 192 ksps 流式传输立体声音频采样。每个采样 4 字节（每声道 16 位），也就是每秒 192k 个采样乘以每采样 4 字节，即 768 KB。按 30 fps 算，一帧是 25600 字节。注意这恰好是 512 的倍数。如果你的帧大小不是 512 的倍数，就得向上或向下取整。这意味着有效帧率不会正好是 30 fps，对多数情况来说没关系。要连续流式传输，需要管理多个未完成的传输：一个正在传输，至少还有两个在等待。一个传输完成后，缓冲区可以复用，并重新发出。按上面的例子，至少需要三个 25600 字节的传输。若要双向流式传输，每个方向都需要这么多传输。我发现把流式传输拆成四步最有用：

1. 预留
2. 启动
3. 停止
4. 释放

**预留（Reserve）** 分配一组传输缓冲区。为了记账，我创建一个传输上下文，把与传输相关的零散信息放在一起。

```c
// USB 传输上下文。
struct Transfer
{
   void(unsigned char *data, unsigned size) *callback;
   unsigned char *buffer;
   struct libusb20_transfer *transfer;
   uint32_t size;
   uint32_t timeout;
};
```

```c
struct libusb20_transfer *transfer = libusb20_tr_get_pointer(dev, i);
Transfer *context = new Transfer(back, transfer, bucket, 3 * timeout);
result = libusb20_tr_open(context->transfer, context->size, 1, 0x81);
// 每个缓冲区约 30 毫秒，所以整整一秒足够完成传输。
libusb20_tr_setup_bulk(context->transfer, context->buffer, context->size, context->timeout);
libusb20_tr_set_callback(context->transfer, bulk);
libusb20_tr_set_priv_sc1(context->transfer, context);
```

注意，上面的上下文只跟踪一个传输。三个传输就需要三个 Transfer 对象。还记得传给 **libusb20_dev_open(3)** 的 *reserve* 参数吗？它告诉主机内核预计有多少个传输。对于只做批量传输和控制传输的设备，*reserve* 等于批量传输数加控制传输数。本文使用 2 个控制传输和 3 个批量传输，所以 *reserve* 参数是 5。**libusb20_tr_open(3)** 接受帧数和端点。我把每个传输都作为一帧发出。IN 和 OUT 端点各有 16 个可能的编号。示例中的 `0x81` 是批量 IN 端点。和配置、接口一样，端点编号因设备而异。注意，在 USB 术语中，发往特定端点的一组传输也叫管道（pipe）。提示：如果控制传输正常，**libusb20_tr_open(3)** 却失败，检查你的配置索引。**libusb20_tr_set_priv_sc1(3)** 让我们能把一个裸指针与传输关联起来。我把这个指针设为管理该传输的上下文对象，它的用处很快就会显现。

**启动（Start）** 为每个传输缓冲区调用一次 **libusb20_tr_start(3)**。**停止（Stop）** 为每个传输缓冲区调用一次 **libusb20_tr_stop(3)**。**释放（Release）** 释放每个传输关联的内存和资源。在预留阶段，我喜欢用一次 `malloc` 调用分配一大块内存，而不是分成多个小块。这样释放阶段就简化为一次 `free` 调用。**libusb20_tr_set_callback(3)** 设置完成例程的函数指针。这个例程为出站流填充传输缓冲区，为入站流从传输缓冲区复制数据，还会重新发出传输，让流继续。完成例程看起来很像把预留和启动两步合在一起。

```c
uint8_t status = libusb20_tr_get_status(transfer);
uint32_t actual = libusb20_tr_get_actual_length(transfer);
uint32_t size = libusb20_tr_get_max_total_length(transfer);
Transfer *context = (Transfer *)libusb20_tr_get_priv_sc1(transfer);
// 把数据复制到缓冲区或从缓冲区复制数据的步骤放在这里。
libusb20_tr_setup_bulk(transfer, context->buffer, context->size, context->timeout);
libusb20_tr_set_callback(transfer, bulk);
libusb20_tr_set_priv_sc1(transfer, context);
libusb20_tr_submit(transfer);
```

我们可以检查 *status* 来判断有没有错误。理想情况下，*actual* 应当等于 *size*。在向缓冲区复制数据或从缓冲区复制数据之后，再调用其余函数。注意 **libusb20_tr_get_priv_sc1(3)** 如何让我们从传输中取回上下文指针。你可以先做预留，然后任意次重复启动/停止。除非你想退出，或者想改变传输缓冲区的几何结构（更多缓冲区、更少缓冲区、更大缓冲区、更小缓冲区），否则不必执行释放。如果新的几何结构超出了 **libusb20_dev_open(3)** 的 *reserve* 参数，你必须用新的 *reserve* 值关闭并重新打开设备。务必先停止，再释放。如果未完成的 I/O 修改了你已释放的数据缓冲区，堆会非常愤怒——这就成了“释放后使用”（use after free）缺陷。

**等时传输** 我还没遇到过需要处理等时传输的情况，只好让你自己去琢磨了。据我理解，设置工作与批量传输非常相似。参见 **libusb20_tr_setup_isoc(3)**。

**事件泵** 最后一块是事件泵。它类似于 X.org 应用里的事件泵。你泵的不是 X 窗口事件，而是 USB 事件。这个执行线程最终会调用完成例程。没有事件泵，你的代码就不知道传输已经完成。泵的代码非常短。多数程序把这个泵放在后台线程里。下面这个例子每秒轮询 30 次。

```c
while (flag)
{
   int milliseconds = 1000/30;
   if (libusb20_dev_process(device) == 0)
   {
       libusb20_dev_wait_process(device, milliseconds);
   }
}
```

**测量延迟** 测量延迟有助于判断进程跟上输入数据的能力。**libusb20_tr_pending(3)** 函数询问 USB 栈是否认为某个传输已经完成。数一数已完成（但尚未处理）的缓冲区数量，就能大致看出进程落后了多远。如果所有缓冲区都已完成，进程很可能已经丢了数据，因为没有空的传输来捕获数据。短期的补救是增加缓冲区数量。更好的办法是优化处理代码，缩短每个传输的周转时间。

**清除停顿** 设备可以把某个端点标记为停顿（halt）。停顿一般不会影响控制传输，但它确实会让批量传输和等时传输停下来。根本原因可能是线缆松动，也可能是别的怪毛病。清除停顿后，主机就能恢复与该端点的传输。**libusb20_tr_clear_stall_sync(3)** 函数需要一个传输指针。我没有循环使用某个批量传输指针，而是在 **libusb20_dev_open(3)** 里多预留一个传输指针。这样我总有一个备用传输指针，专门用来清除停顿。举例来说，你的应用需要 N 个批量传输指针，于是以 N + 1 的最大传输数调用 `libusb20_dev_open`；下面是在端点 `0x81` 上清除停顿的步骤。

```c
const uint8_t ep = 0x81;
auto transfer = libusb_tr_get_pointer(handle, N);
auto transfer = libusb_tr_open(handle, 0, 1, ep);
if (transfer != nullptr)
{
   libusb20_tr_clear_stall_sync(transfer);
   libusb_tr_close(handle);
}
```

注意传给 `libusb20_tr_open` 的参数——尤其是大小为 0、数量为 1。清除停顿端点所需的就这些。

**后端改造** 下面是利用 USB 后端机制做依赖注入的一个窍门：注入一个完全存在于软件中的伪设备。所有交互都通过 **libusb20(3)**（以及 libusb）库进行。首先，创建你自己的 `libusb20_be_alloc_default(3)` 实现。你的实现会用 **dlsym(3)** 定位并调用真正的 `libusb20_be_alloc_default(3)`。

它会返回 `libusb20_be_alloc_default(3)` 所返回后端结构的修改副本。这个修改过的结构包含函数指针。你可以把自己的代码接进去，拦截对默认后端的调用。由此可以做到：拦截 `libusb20_dev_open(3)` 调用，返回一个能响应控制传输和批量或等时传输的伪设备。这样就能对 **libusb20(3)** 和 **libusb(3)** 客户端代码做很细粒度的单元测试，无需真实硬件。编写自己的后端需要这两个头文件——按此顺序包含：

```c
#include <sys/queue.h>
#include <libusb20_int.h>
```

**DTrace** 围绕访问库写代码让调试容易多了，但有时你需要看清原始 ioctl 的情况。比如调用 `libusb20_tr_open(3)` 失败，库却只返回一个非常笼统的 `LIBUSB20_ERROR_INVALID_PARAM`。下面这段 dtrace 会告诉你实际的返回值。知道这个值，你就能查看 ugen 驱动的内核源码，找出失败的原因。

```sh
dtrace -n 'fbt:kernel:usb_ioctl:return /execname == "my_usb_code"/ { printf("%d\n", (int)arg1); }'
```

**libusb20(3) 相对 libusb(3) 与 WinUSB 的优势** 我喜欢 **libusb20(3)** ABI 的简单直接。它的复杂度刚好够完成任务，同时让代码保持可读。最大的优势在软件许可证。许可与版权很重要。Linux 和 Windows 上真正的 **libusb(3)** 库是 LGPL 的。许多情况下 LGPL 完全可以接受。**libusb20(3)**（以及兼容 **libusb(3)** 的中间层）是 FreeBSD 的一部分，采用 BSD-2-Clause 许可证。这非常宽松。FreeBSD 版的 pthreads 也是如此。在 FreeBSD 上，更容易避开围绕 (L)GPL 与链接例外的合规问题。许可证和版权就说到这里。

一项主要的技术优势是：即使设备已被另一个进程占用，我仍然能找到它，并从设备读取字符串描述符。在 Linux 和 Windows 的 **libusb(3)** 实现里，设备会从设备列表中消失。历史上这常让最终用户困惑：他们钟爱的软件说那个闪亮的 USB 小玩意儿不在——只因为另一个进程先拿到了它。像 **usbconfig(8)** 这样的工具无法用 **libusb(3)** 实现——至少在没有 FreeBSD 的平台上不行，因为 **libusb(3)** 在那些平台上的枚举方式不同。你看不见的东西，就描述不了。我还把微软的 WinUSB 纳入比较。WinUSB 里发出传输非常相似，在这一层面差别不大。然而，Windows 的 USB 设备枚举糟透了。它需要数百行代码，而 FreeBSD 或 Linux 只需一段。从前，WinUSB（经由 SetupAPI）在不同 Windows 版本之间（7 与 8 之间）还有破坏性变更。我个人还没见过 **libusb20(3)** 出现破坏性变更。

**libusb20(3) 相对 libusb(3) 与 WinUSB 的劣势** 前面已经暗示过，它也有劣势。一个主要劣势是缺乏独占设备访问。在 Windows 和 Linux 上，如果两个进程枚举同一设备并试图打开它——先到者赢。在 FreeBSD 上，两者都赢，这可能造成困惑。对于那些假定 Windows 或 Linux 行为的 Port 来说，这是值得注意的问题。建议性锁可以解决独占性，但只有在所有参与方都采用时才有效。最大的劣势是可移植性差。除了 FreeBSD 及其衍生操作系统，你在别处见不到 **libusb20(3)**。对我的用例来说，这完全没问题。如果你有一个想在 FreeBSD 上支持的 USB 小设备，可以考虑用 **libusb20(3)** 写点代码来操作它。从用户态调试比调试内核模块容易。代码跑通，事情就完了。如果你坚持要内核模块，就以用户态代码为基础，写一个用同样方式操作设备的新内核模块。下面是一个最简 usb-list 程序的 libusb20 实现。

```c
#include <assert.h>
#include <unistd.h>
#include <stdio.h>
#include <libusb20_desc.h>
#include <libusb20.h>
#include <sys/queue.h>
#include <libusb20_int.h>
#include <dev/usb/usb_ioctl.h>

int main(int, const char *[])
{
   auto be = libusb20_be_alloc_default();
   struct libusb20_device *device = nullptr;
   while ( (device = libusb20_be_device_foreach(be, device)) != nullptr)
   {
       int error = libusb20_dev_open(device, 0);
       if (error == LIBUSB20_SUCCESS)
       {
           struct usb_device_info info{};
           libusb20_dev_get_info(device, &info);
           fprintf(stdout, "%s %04hX (%s) %04hX (%s) %s [%d]\n",
                   libusb20_dev_get_desc(device),
                   info.udi_vendorNo,
                   info.udi_vendor,
                   info.udi_productNo,
                   info.udi_product,
                   info.udi_serial,
                   info.udi_config_index);
           libusb20_dev_close(device);
       }
   }
   libusb20_be_free(be);
   return 0;
}
```

下面是一个大致等价的 libusb 实现，应当可以移植到其他宿主操作系统。

```c
#include <assert.h>
#include <unistd.h>
#include <stdio.h>
#include <libusb.h>

int main(int, const char *[])
{
   libusb_context *context = nullptr;
   libusb_device **list = nullptr;
   unsigned index = 0;
   libusb_device *device = nullptr;
   int result = libusb_init(&context);
   if (result == LIBUSB_SUCCESS)
   {
       if (libusb_get_device_list(context, &list) >= 0)
       {
           while ( (device = list[index++]) != nullptr )
           {
               libusb_device_handle *handle = nullptr;
               struct libusb_device_descriptor desc{};
               result = libusb_get_device_descriptor(device, &desc);
               if (result == LIBUSB_SUCCESS)
               {
                   result = libusb_open(device, &handle);
                   if (result == LIBUSB_SUCCESS)
                   {
                       int config = 0;
                       uint8_t make[128]{};
                       uint8_t product[128]{};
                       uint8_t serial[128]{};
                       result = libusb_get_string_descriptor_ascii(handle,
                           desc.iManufacturer, make, sizeof make);
                       if (result <= 0)
                           sprintf((char *)make, "vendor %04hX", desc.idVendor);
                       result = libusb_get_string_descriptor_ascii(handle,
                           desc.iProduct, product, sizeof product);
                       if (result <= 0)
                           sprintf((char *)product, "product %04hX", desc.idProduct);
                       libusb_get_string_descriptor_ascii(handle, desc.iSerialNumber,
                           serial, sizeof serial);
                       libusb_get_configuration(handle, &config);
                       fprintf(stdout, "ugen%d.%d %04hX (%s) %04hX (%s) %s [%d]\n",
                       libusb_get_bus_number(device),
                               libusb_get_device_address(device),
                               desc.idVendor,
                               make,
                               desc.idProduct,
                               product,
                               serial,
                               config);
                       libusb_close(handle);
                   }
               }
           }
           libusb_free_device_list(list, 0);
       }
       libusb_exit(context);
   }
   return 0;
}
```

**延伸阅读** DTrace——第 28 章（FreeBSD 手册）<https://docs.freebsd.org/en/books/handbook/dtrace/>

USB 设备——第 13 章（架构手册）<https://docs.freebsd.org/en/books/arch-handbook/usb/index.html>

USB 设备——第 29 章（FreeBSD 手册）<https://docs.freebsd.org/en/books/handbook/usb-device-mode/index.html>

---

**Rick Parrish** 是资深 C++ 开发者，因对 USB 设备的兴趣而发现了 FreeBSD 的 libusb20 访问库。他发现该库文档中的缺漏，向 FreeBSD 文档团队提交了一些小改进。
