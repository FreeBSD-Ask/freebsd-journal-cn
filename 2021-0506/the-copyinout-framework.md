# copyinout 框架

——FreeBSD 和 CheriBSD 中与 ABI 无关、类型感知、能力感知的 copyin 和 copyout API

- 原文：[The copyinout Framework](https://freebsdfoundation.org/wp-content/uploads/2021/07/The-copyinout-Framework.pdf)
- 作者：**Konrad Witaszczyk**

在用户空间与内核空间之间复制内存，是系统调用中的一项关键操作。它用于复制系统调用的参数和结果。现有的复制函数原型与类型无关，只是从任意缓冲区复制一定数量的字节。当内核将其内存复制到用户空间时，必须确保不会泄露任何可能含有机密的内核数据。本文介绍 FreeBSD 和 CheriBSD [1] 中现有复制函数的局限性，并提出可提升系统调用处理程序安全性和代码质量的框架。

本文介绍的 copyinout 框架是在题为《跨地址空间的能力感知内存复制》的硕士论文 [2] 中实现的，该论文由 Ken Friis Larsen（哥本哈根大学）和 David Chisnall（微软研究院）指导完成。类型感知的 `copyin` 和 `copyout` API 的最初构想由 David Chisnall 提出。

## FreeBSD 中的内存复制函数

FreeBSD 包含两个主要函数，用于在地址空间之间复制内存：`copyin()` 和 `copyout()`（见 **清单** 1）。这两个函数接受三个参数：源地址、目标地址和要复制的字节数。`copyin()` 将 `len` 字节从用户空间地址 `udaddr` 复制到内核空间地址 `kaddr`。`copyout()` 方向相反，将 `len` 字节从内核空间地址 `kaddr` 复制到用户空间地址 `udaddr`。这两个函数成功时返回 0，传入无效地址时返回 `EFAULT`。

```c
int copyin(const void * __restrict udaddr, void * _Nonnull __restrict kaddr, size_t len);
int copyout(const void * _Nonnull __restrict kaddr, void * __restrict udaddr, size_t len);
```

**清单 1. FreeBSD 13.0-RELEASE 中的 copyin() 和 copyout() 函数原型。**

直接从函数原型就能看出潜在的安全问题。复制函数操作的是任意缓冲区。如果缓冲区里的结构体对象在字段之间有填充，填充部分也会被一并复制。含有敏感信息的填充泄露通常称为内核内存泄露或内核内存泄漏。这类漏洞可能导致权限提升。它们并非 FreeBSD 特有，在许多操作系统中都能发现 [3] [4] [5]，也一直是大量研究的对象，涉及检测 [6] 与缓解 [7] [8] [9] 技术。

系统调用处理程序使用复制函数，把系统调用参数从用户空间复制到内核空间，再把系统调用结果从内核空间复制到用户空间。系统调用执行非常频繁，内核开发者必须提供开销尽可能低的复制函数实现。这可以通过用汇编语言提供与机器相关的实现来达到。视 CPU 架构而定，如果 CPU 型号提供安全功能，复制函数也可以加以利用。例如，针对 amd64（见 **amd64/amd64/support.S**）的实现支持监督模式访问防护（SMAP）。

## ABI 支持

FreeBSD 支持多种 ABI。具体而言：

- 原生 ABI，用于与内核编译目标相同的程序；
- 32 位 ABI，用于内核编译时所针对架构的 32 位版本；
- Linux ABI，用于 Linux 用户空间程序。

这些 ABI 以兼容层的形式实现。每个兼容层都提供自己的系统调用处理程序，这些处理程序负责在内核进入操作原生 ABI 对象的内核例程之前或从该例程返回之后执行额外的逻辑。这包括在地址空间之间复制和转换对象。例如，对于 32 位 ABI，系统调用参数或结果中的指针必须在 32 位指针与原生指针之间转换。

## 系统调用处理程序

每当用户空间程序发起系统调用时，内核都会调用特定的系统调用处理程序，并传入已复制进来的系统调用参数。对于每个支持的 ABI，内核都保存一个 `sysentvec` 结构对象（见 **清单** 2），用于描述 ABI 特有的属性以及内核在程序执行时会用到的函数。该结构包含 `sv_table` 数组，系统调用处理程序的函数指针按对应的系统调用编号存放；此外还包含 `sv_fetch_syscall_args` 函数指针，指向负责复制系统调用参数的架构相关函数。

以 **jail(2)** 系统调用为例。该系统调用只有一个参数：指向 `jail` 结构对象的指针（见 **清单** 3）。`jail` 结构包含描述该 Jail 的参数（见 **清单** 4）。用户空间程序执行 jail 系统调用并进入特权模式后，内核会调用 jail 系统调用处理程序，即 `sys_jail()` 函数（见 **清单** 5），并传入已经复制进来的 jail 系统调用参数，即 `jail_args` 结构对象。系统调用处理程序复制进来一份 `jail` 结构，并调用实现 jail 系统调用逻辑的 `kern_jail` 内核例程。

```c
struct sysentvec {
 (...)
 struct sysent *sv_table;
 (...)
 int (*sv_fetch_syscall_args)(struct thread *);
 (...)
}
```

**清单 2. 描述 ABI 特定属性和函数的 sysentvec 结构。**

```c
struct jail_args {
 char jail_l_[PADL_(struct jail *)];
 struct jail * jail;
 char jail_r_[PADR_(struct jail *)];
};
```

**清单 3. 原生 ABI 的 jail 系统调用参数结构。**

```c
struct jail {
 uint32_t version;
 char *path;
 char *hostname;
 char *jailname;
 uint32_t ip4s;
 uint32_t ip6s;
 struct in_addr *ip4;
 struct in6_addr *ip6;
};

```

**清单 4. 原生 ABI 的 jail 结构。**

```c
int
sys_jail(struct thread *td, struct jail_args *uap)
{
 (...)
 int error;
 struct jail j;
 (...)
 error = copyin(uap->jail, &j, sizeof(struct jail));
 if (error)
 return (error);
 (...)
 return (kern_jail(td, &j));
}
```

**清单 5. 原生 ABI 的 jail 系统调用处理程序。**

## 兼容层

兼容层为非原生 ABI 提供系统调用实现。具体来说，32 位 ABI 以 `freebsd32` 兼容层的形式实现。我们来看 32 位 ABI 下的同一个 jail 系统调用。32 位版本的 `jail` 参数结构称为 `freebsd32_jail_args`（见 **清单** 6），其中包含指向 32 位版本 `jail` 结构（称为 `jail32`，见 **清单** 7）的指针。`jail` 与 `jail32` 结构唯一的区别在于与架构无关的字段类型。每个指针都换成 32 位无符号整数。由于指针在 32 位架构中就是 32 位无符号整数，这一改动保证了为 64 位内核编译的 `jail32` 结构与为 32 位内核编译的 `jail` 结构布局相同。

32 位 ABI 的 jail 系统调用处理程序由 `freebsd32_jail` 函数实现（见 **清单** 8）。该函数复制进来 32 位的 `jail` 对象，使用宏（见 **清单** 9）把每个字段转换为其原生 ABI 版本，并调用与原生 ABI 情形相同的 `kern_jail` 内核例程。这意味着，在 jail 系统调用处理程序中，原生 ABI 与 32 位 ABI 唯一的区别就是把用户空间的 `jail` 对象转换为内核可用的原生 ABI 版本。

```c
struct freebsd32_jail_args {
 char jail_l_[PADL_(struct jail32 *)];
 struct jail32 * jail;
 char jail_r_[PADR_(struct jail32 *)];
};
```

**清单 6. 32 位 ABI 的 jail 系统调用参数结构。**

```c
struct jail32 {
 uint32_t version;
 uint32_t path;
 uint32_t hostname;
 uint32_t jailname;
 uint32_t ip4s;
 uint32_t ip6s;
 uint32_t ip4;
 uint32_t ip6;
};
```

**清单 7. 32 位 ABI 的 jail 结构。**

```c
int
freebsd32_jail(struct thread *td, struct freebsd32_jail_args *uap)
{
 (...)
 int error;
 struct jail j;
 (...)
 struct jail32 j32;
 error = copyin(uap->jail, &j32, sizeof(struct jail32));
 if (error)
 return (error);
 CP(j32, j, version);
 PTRIN_CP(j32, j, path);
 PTRIN_CP(j32, j, hostname);
 PTRIN_CP(j32, j, jailname);
 CP(j32, j, ip4s);
 CP(j32, j, ip6s);
 PTRIN_CP(j32, j, ip4);
 PTRIN_CP(j32, j, ip6);
 (...)
 return (kern_jail(td, &j));
}
```

**清单 8. 32 位 ABI 的 jail 系统调用处理程序。**

```c
#define CP(src, dst, fld) do { \
 (dst).fld = (src).fld; \
} while (0)
#define PTRIN(v) (void *)(uintptr_t)(v)
#define PTRIN_CP(src, dst, fld) do { \
 (dst).fld = PTRIN((src).fld); \
} while (0)
```

**清单 9. 32 位 ABI 的 jail 系统调用处理程序使用的辅助宏。**

## copyinout API

前面描述的内核内存泄露和代码重复问题，源于 copy 函数缺乏类型感知。如果 `copyin()` 和 `copyout()` 函数能识别复制缓冲区中底层对象的结构，它们就能复制对象的字段，并在用户进程 ABI 与内核 ABI 不同时转换这些字段。

为了解决这些问题，我们引入了 copyinout API。对于每个在用户空间与内核空间之间复制的类型 `foo`，我们引入了类型感知的 copy 函数变体（见 **清单** 10）：它们会复制类型 `foo` 的每个字段，并把字段从源 ABI 转换到目标 ABI，例如，在 64 位架构上为 32 位进程把 32 位指针转换为 64 位指针。此外，copy 函数还可以根据 CPU 型号执行额外操作，例如，针对 CHERI CPU [11] 编译的内核可以创建 CHERI 能力 [12]，为字段设置边界或权限。与原始 copy 函数不同，类型感知的 copy 函数只接受两个参数：源地址和目标地址。`copyin_foo()` 把用户空间地址 `uaddr` 处的对象复制到内核空间地址 `kaddr` 处。`copyout_foo()` 则相反，把内核空间地址 `kaddr` 处的对象复制到用户空间地址 `uaddr` 处。例如，前面描述的 `jail` 结构可以用以下函数调用复制：

```c
copyin_jail(uap->jail, &j);
```

```c
int copyin_foo(const void *uaddr, struct foo *kaddr);
int copyout_foo(const struct foo *kaddr, const void *uaddr);
```

**清单 10. 类型 foo 的 copyin() 和 copyout() 函数变体。**

## copyinout 框架

类型感知的 copy 函数的实现独立于 copyinout API 本身。为了提供这些实现，我们引入了 copyinout 框架，该框架由以下部分组成：

- 类型注解，用于描述应为某个类型生成哪些 copy 函数；
- 每个 ABI 的 copy 函数指针表；
- 一个内核接口，用于动态注册 copy 函数并调用它们；
- 一个代码生成工具，用于根据类型注解生成 copy 函数。

内核定义了类型注解，用于指示应为某个类型生成哪种 copy 函数：

- `__copyin` 生成 `copyin()`；
- `__copyout` 生成 `copyout()`；
- `__copyinout` 同时生成 `copyin()` 和 `copyout()`。

此外，内核还定义了字段注解，用于说明字段中存储的是什么值：

- `__uaddr_array(bar)` 用于存储指向数组的指针的字段，数组元素数量存放在字段 `bar` 中；
- `__uaddr_bounded(bar)` 用于存储指向缓冲区的指针的字段，缓冲区字节数存放在字段 `bar` 中；
- `__uaddr_code` 用于存储代码指针的字段；
- `__uaddr_object` 用于存储指向对象的指针的字段；
- `__uaddr_unbounded` 用于存储指向字节数未知的缓冲区的指针的字段；
- `__uaddr_str` 用于存储指向字符串的指针的字段，因此其边界可以用 `strlen()` 计算。

字段注解可用于生成利用安全相关机制的 copy 函数，例如构建 CHERI 能力。集成 copyinout 框架后，内核开发者只需为 **清单** 11 中定义的类型 `foo` 添加适当的注解并运行代码生成工具，就能生成新的 copy 函数。此时，生成的 copy 函数会复制 `len` 字段，并转换指针数组中存放的指针。此外，在 CheriBSD 中，作为字段转换的一部分，它们会构建有界的能力数组，并把边界设为字段 `len` 中存储的值。

```c
struct foo {
size_t len;
int *array;
};
```

```c
struct foo {
size_t len;
__uaddr_array(len) int * __capability array;
} __copyinout;
```

**清单 11. 类型 foo 在 copyinout 变更前后的定义。**

为了给不同的 ABI 提供各自的 copy 函数，copyinout 框架把包含类型专属 `copyin()` 和 `copyout()` 函数指针的 copyinout 表（见 **清单** 12）作为 `sysentvec` 结构的一部分实现（见 **清单** 13，与 **清单** 2 对比）。每个 ABI 都分配自己的 copyinout 表，并借助 SYSINIT 框架，通过 Linker Set 技术动态填充条目 [10]。这些 ABI 的 `SYSINIT()` 和 `SYSUNINIT()` 宏调用与生成的 copy 函数一起由代码生成工具生成。这样就可以生成在内核模块中使用的 copy 函数，并在模块加载和卸载时注册和注销。有了 copyinout 表，copyinout API 就可以定义为内核内的宏：这些宏会转换指针类型，并调用与当前运行线程的 ABI 相对应的 copyinout 表中的函数（见 **清单** 14）。某个函数的 copyinout 表条目索引是一个全局变量，在 `SYSINIT()` 调用过程中初始化。例如，类型 `foo` 及其生成的函数有一个关联变量 `copyinout_foo_idx`，宏 `COPYIN_CALL()` 和 `COPYOUT_CALL()` 可以间接使用该变量来确定函数地址并发起调用（见 **清单** 15）。

```c
typedef int copyin_t(const void * __capability uaddr, void * __capability kaddr);
typedef int copyout_t(const void * __capability kaddr, void * __capability uaddr);
struct copyinout {
 copyin_t *ce_copyin;
 copyout_t *ce_copyout;
};
```

**清单 12. 包含特定类型的 copy 函数指针的 copyinout 结构。**

```c
struct sysentvec {
 (...)
 struct sysent *sv_table;
 (...)
 int (*sv_fetch_syscall_args)(struct thread *);
 (...)
 const struct copyinout *sv_copyinout;
}
```

**清单 13. 带有 copyinout 表的 sysentvec 结构。**

```c
#define THREAD_COPYINOUT(thread, type) \
 (thread)->td_proc->p_sysent->sv_copyinout[copyinout_##type##_idx]
#define COPYIN_FUN(type) \
 THREAD_COPYINOUT(curthread, type).ce_copyin
#define COPYIN_CALL(type, uaddr, kaddr) \
 ((int (*)(const void * __capability, \
 struct type * __capability))COPYIN_FUN(type)) \
 (uaddr, kaddr)
#define COPYOUT_FUN(type) \
 THREAD_COPYINOUT(curthread, type).ce_copyout
#define COPYOUT_CALL(type, kaddr, uaddr) \
 ((int (*)(const struct type * __capability, \
 void * __capability))COPYOUT_FUN(type)) \
 (kaddr, uaddr)
```

**清单 14. 用于 copyinout API 调用的内核宏。**

```c
#define copyin_foo(uaddr, kaddr) \
 COPYIN_CALL(foo, uaddr, kaddr)
#define copyout_foo(kaddr, uaddr) \
 COPYOUT_CALL(foo, kaddr, uaddr)
```

**清单 15. 类型 foo 的 copyinout API 函数调用宏。**

copyinout 框架的主要部分是用 C++ 编写的代码生成工具，它使用 libclang 库分析代码。该工具遍历由头文件生成的 Clang AST 树，这些头文件包含所有需要生成 copy 函数的类型定义，并输出 copy 函数的原型、定义或实现（见 **清单** 16）。AST 树可以通过以下命令生成：

```sh
clang -Xclang -ast-dump -fsyntax-only -c header-file
```

copyinout 框架包含一个辅助脚本，该脚本为输入的基础源代码树生成 AST 树，运行 copyinout 工具，并把生成的函数放入基础源代码树。也可以把这个脚本加入 FreeBSD 构建系统，实现代码生成自动化。

目前，函数实现可以用 C 语言为任何架构（通用）生成，也可以用汇编语言为 MIPS 和 CHERI-MIPS 架构生成。例如，**清单** 17 展示了 copyinout 工具为类型 `foo`（见 **清单** 11）和原生 ABI（混合 CheriBSD 内核）生成的汇编语言版 `copyin()` 函数。

```sh
$ ./copyinout
用法：copyinout 原型 kernel-space-ast
 copyinout 定义 native|freebsd32|cheri kernel-space-ast
 copyinout 实现 native|freebsd32|cheri generic|mips user-space-ast
kernel-space-ast
```

**清单 16. copyinout 工具的用法。**

```c
LEAF(native_copyin_foo)
 cgetbase t0 , $c3
 blt t0, zero, _C_LABEL(copyerr)
 nop
 GET_CPU_PCPU(v1)
 PTR_L t0, PC_CURPCB(v1)
 PTR_LA t1 , copyerr
PTR_S t1, U_PCB_ONFAULT(t0)
cld v0, zero, 0($c3)
 PTR_S zero, U_PCB_ONFAULT(t0)
 csd v0, zero, 0($c4)

PTR_S t1, U_PCB_ONFAULT(t0)
 cld v0, zero, 8($c3)
 cfromptr $c5 , $ddc , v0
 cld v0, zero, 0($c3)
 li a0, 96
 multu a0, v0
 mflo v0
 csetbounds $c5 , $c5 , v0
 PTR_S zero, U_PCB_ONFAULT(t0)
 csc $c5, zero, 16($c4)

 j ra
 move v0, zero
END(native_copyin_foo)
```

**清单 17. 为类型 foo 和原生 ABI（混合 CheriBSD 内核）生成的 copyin() 函数。**

## 使用 copyinout API 进行内存复制

有了 copyinout 框架，我们可以简化系统调用结构和处理程序。对于前面讨论的 jail 系统调用，我们可以用同一个结构体（见 **清单** 18）替代 `jail`（见 **清单** 4）和 `jail32`（见 **清单** 7）两个结构体。对于原生 ABI 的 jail 系统调用（见 **清单** 5），我们可以改用类型感知的 `copyin()` 函数变体 `copyin_jail()`（见 **清单** 19）。由于 `copyin_jail()` 函数同样与 ABI 无关，并且能自动把 32 位 ABI 对象转换为其原生 ABI 版本，我们还可以把 32 位 ABI 的 jail 系统调用处理程序（见 **清单** 8）改为直接调用 `sys_jail()` 函数（见 **清单** 20）。

```c
struct jail {
 uint32_t version;
 __uaddr_str char * __capability path;
 __uaddr_str char * __capability hostname;
 __uaddr_str char * __capability jailname;
 uint32_t ip4s;
 uint32_t ip6s;
 __uaddr_array(ip4s) struct in_addr * __capability ip4;
 __uaddr_array(ip6s) struct in6_addr * __capability ip6;
} __copyinout;
```

**清单 18. 对所有 ABI 应用 copyinout 变更后的 jail 结构。**

```c
int
sys_jail(struct thread *td, struct jail_args *uap)
{
 (...)
 int error;
 struct jail j;
 (...)
 error = copyin_jail(uap->jail, &j);
 if (error)
 return (error);
 (...)
 return (kern_jail(td, &j));
}
```

**清单 19. 对原生 ABI 应用 copyinout 变更后的 jail 系统调用处理程序。**

```c
int
freebsd32_jail(struct thread *td, struct freebsd32_jail_args *uap)
{
 struct jail_args args;
 args.jailp = uap->jailp;
 return (sys_jail(td, &args));
}
```

**清单 20. 对 32 位 ABI 应用 copyinout 变更后的 jail 系统调用处理程序。**

## 结论

copyinout 框架的初步实现表明，生成 copy 函数可以提高系统调用处理程序的代码质量，并消除填充中潜在的内核内存泄漏。不过，代码生成工具尚需改进，以支持更复杂的数据类型，并为所有支持的平台生成汇编版 copy 函数实现。虽然该框架的工作已搁置一段时间，但我们希望能尽快恢复并实施这些改进。

## 后续工作

除了 copyinout 框架的基本功能外，还有一些关于未来如何改进或应用它的想法：

- 汇编 copy 函数实现优化；

  当前的汇编实现没有采用任何优化技术来减少复制过程中使用的寄存器或周期。例如，两个相邻的半字字段可以用一条加载指令和一个寄存器加载为一个字，而不必使用两条加载指令。

- 简化系统调用处理程序；

  兼容层实现了许多系统调用处理程序，它们只负责在 ABI 之间转换对象，并没有给对应的原生 ABI 处理程序引入任何额外逻辑。把 copyinout API 应用于这些处理程序后，它们就显得多余了。例如，32 位 ABI 的 jail 系统调用处理程序（见 **清单** 20）只是从 jail 系统调用参数结构中复制出指向 `jail` 对象的指针，再调用原生 ABI 的 jail 系统调用处理程序。如果把 copyinout 框架也应用于系统调用参数结构，并从兼容层中删除这类处理程序，应该会很有意思。

- 面向仿真器的跨平台兼容层。

  在 QEMU 中，用户模式仿真允许在与主机架构不同的架构上运行程序，而无需完整的系统仿真。每次遇到系统调用时，QEMU 都会把系统调用参数从仿真 ABI 版本转换为主机用户空间 ABI 版本，在主机上执行系统调用，再把结果转换回仿真 ABI 版本。我们可以研究能否实现一种兼容层，为仿真平台提供系统调用处理程序，并借助 copyinout 框架直接在仿真用户空间与内核之间复制和转换系统调用对象。

## 参考文献

[1] CTSRD. CheriBSD. 为 CHERI-MIPS、CHERI-RISC-V 和 Arm Morello 适配的 FreeBSD。<https://www.cl.cam.ac.uk/research/security/ctsrd/cheri/cheribsd.html>.

[2] Konrad Witaszczyk. 跨地址空间的能力感知内存复制。哥本哈根大学，2019 年。

[3] The FreeBSD Project. FreeBSD-EN-18:12.mem. <https://www.freebsd.org/security/advisories/FreeBSD-EN-18:12.mem.asc>.

[4] The MITRE Corporation. CVE-2017-16994. <https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-16994>.

[5] The MITRE Corporation. CVE-2010-4082. <https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2010-4082>.

[6] Mateusz Jurczyk. 使用 x86 仿真与污点追踪检测内核内存泄露。<https://googleprojectzero.blogspot.com/2018/06/detecting-kernel-memory-disclosure.html>.

[7] Alexander Popov. 引入 STACKLEAK 功能并为其添加测试。<https://lwn.net/Articles/735584/>.

[8] Kees Cook. mm：加固 usercopy。<https://lwn.net/Articles/693745/>.

[9] Thomas Barabosch, Maxime Villard. KLEAK：实用的内核内存泄露检测。<https://www.netbsd.org/gallery/presentations/maxv/kleak.pdf>.

[10] The FreeBSD Project. FreeBSD 架构手册，第 5 章。SYSINIT 框架。<https://docs.freebsd.org/en/books/arch-handbook/sysinit/>.

[11] Robert N. M. Watson 等人。能力硬件增强 RISC 指令：CHERI 指令集架构（第 8 版）。技术报告 UCAM-CL-TR-951，剑桥大学计算机实验室，2020 年。

[12] Robert N. M. Watson 等人。CHERI 简介。技术报告 UCAM-CL-TR-941，剑桥大学计算机实验室，2019 年。

---

**Konrad Witaszczyk** 是剑桥大学的研究员，参与 CHERI 项目。他毕业于雅盖隆大学，获理论计算机科学学士学位，后于哥本哈根大学获计算机科学硕士学位，并在 Fudo Security 工作了近 7 年，从事 FreeBSD 及其安全相关技术的工作。目前，Konrad 住在波兰华沙。
