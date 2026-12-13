# SIGINFO：留在黑暗里

- 原文：[SIGINFO: Stay in the Dark](https://freebsdfoundation.org/our-work/journal/browser-based-edition/freebsd-vs-linux/siginfo-stay-in-the-dark/)
- 作者：**Benedict Reuschling**

系统管理员的日常里，隔三岔五就会碰上一条命令迟迟不返回提示符。原因可能多种多样：也许某个进程在等另一个来源的输入，也许它正忙着处理什么，一时没有东西可打印到控制台。屏幕上越久没有输出，用户就越紧张，开始怀疑进程还活着吗，到底有没有进展。这种时候，登录 BSD 系统的用户就幸运了：SIGINFO 可用。按下 `CTRL+T`，许多工具会打印出平时隐藏的额外信息。

顾名思义，SIGINFO 是一种可以发给进程的信号，就像用 `CTRL+Z`（SIGTSTP）停止进程、用 SIGKILL 终止挂起的进程那样。并非所有操作系统都实现 SIGINFO，它不属于 POSIX 标准。查 **signal(3)** 可知 FreeBSD 实现了它。这些系统上的许多管理员都离不开它，就为那一点额外信息。Linux 和另外几个不实现 SIGINFO 的 Unix 系统只能留在黑暗里：无论按多少次 `CTRL+T`，都不会有反应。

最清楚的例子大概是 **sleep(1)** 命令。下面在短时间内连按两次 `CTRL+T`，屏幕上就显示出剩余秒数：

![sleep 命令的 SIGINFO 输出](../png/2017-0910/siginfo-stay-in-the-dark-01.png)

dd 命令是另一个可能长时间运行的例子。这里我们为虚拟机创建基本磁盘镜像，用 **/dev/zero** 填充。SIGINFO 会返回一份简短报告，显示已经写入多少条记录。

![dd 命令的 SIGINFO 输出](../png/2017-0910/siginfo-stay-in-the-dark-02.png)

**ping(8)**、**tcpdump(1)** 这类网络工具则会分别列出已接收或已捕获的数据包。

![ping 与 tcpdump 的 SIGINFO 输出](../png/2017-0910/siginfo-stay-in-the-dark-03.png)

要在 shell 脚本里实现 SIGINFO 功能，必须写一个信号处理例程，在收到信号时调用相应函数。下面是一个简单的 Bourne shell 脚本，它回显 “Hello from SIGINFO”：

```sh
#!/bin/sh
info() {
    echo "Hello from SIGINFO"
}
trap info SIGINFO
while (true); do
done
```

输出如下：

![脚本输出](../png/2017-0910/siginfo-stay-in-the-dark-04.png)

默认情况下，shell 已经会处理 `CTRL+T`，回显运行中进程的一些细节，我们自己的 info() 函数输出的信息也会一并显示。不妨拿 FreeBSD 基本系统自带的众多工具逐个试试，看看它们是否实现了 SIGINFO。大量信息只隔一个按键组合。等你坐到一台没有 SIGINFO 的操作系统前，这个习惯很快就会变成让你怀念的功能。

---

**Benedict Reuschling** 于 2009 年加入 FreeBSD 项目。2010 年获得文档提交权限后，他开始积极指导他人成为 FreeBSD 提交者。他是 BSD 认证组的监考人，2015 年加入 FreeBSD 基金会，目前担任副主席。Benedict 拥有计算机科学理学硕士学位，在德国达姆施塔特应用科学大学讲授面向软件开发者的 UNIX 课程。
