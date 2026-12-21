# 将 OpenBSD 的 pf syncookie 代码移植到 FreeBSD 的 pf

- 原文：[Porting OpenBSD’s pf syncookie Code to FreeBSD’s pf](https://freebsdfoundation.org/wp-content/uploads/2022/03/Porting-OpenBSDs-pf-syncookie-Code-to-FreeBSDs-pf.pdf)
- 作者：**Kristof Provost**

互联网可能是个无序的地方，我们的在线服务也可能以各种方式遭到攻击。我们运行的防火墙是我们保护系统的一环，但事实证明，它们本身也可能成为攻击的途径。

攻击服务的一种方式是假装打开连接，从而耗尽系统资源。这通常称为 SYN 洪水攻击，是一种相当隐蔽的攻击。先来回顾 TCP 连接的工作原理。建立一个 TCP 连接分三步：

1. **SYN**：客户端发送一个 SYN 数据包，表示它希望打开连接。它在 SYN 数据包中设置初始序列号。
2. **SYN+ACK**：服务器回应，确认客户端的序列号，并设置自己的序列号。
3. **ACK**：客户端认为连接已经打开，并确认服务器的序列号。

服务器收到初始 SYN 后，会建立内部数据结构来支持新连接。这需要消耗 CPU 时间和内存。

这意味着恶意客户端可以生成 SYN 数据包（这些数据包很小，也容易生成），消耗掉服务器的大部分可用内存和 CPU 资源。更糟糕的是，这只需要一个 SYN 数据包。攻击者无需收到服务器的 SYN+ACK 回复。这意味着攻击者可以伪造源 IP 地址，使这类攻击难以过滤。这类攻击还可以瞄准服务的主要 TCP 端口（如 Web 服务器的 443 端口），使攻击与真实客户端请求难以区分。

## SYN cookies

1996 年，Daniel J. Bernstein 和 Eric Schenk 提出了名为 SYN cookies 的方法，用来抵御此类攻击。简而言之，SYN cookies 确保服务器在收到 SYN 数据包时不会为新连接分配任何内存，从而避免内存耗尽。

我们仍然生成 SYN+ACK 回复，但会等到客户端用自己的 ACK 回应我们的 SYN+ACK 之后，才创建服务器端状态。这确保客户端确实存在（即源 IP 地址并非伪造）。

显而易见的问题是，我们仍然需要 SYN 首次到达时通常会保存的那些信息。这些信息包括最大报文段大小（MSS）和窗口缩放（WSCALE）。虽然这些选项是……嗯，可选的，但它们对 TCP 性能很重要，我们不希望拒绝它们。

此外，我们还需要某种方法，确保客户端 ACK 中的确认号与我们在 SYN+ACK 消息中使用的序列号匹配。如果我们不做这项检查，恶意客户端只需发送 SYN，稍等片刻，再用一个随机的确认号盲发 ACK，根本无需真正收到服务器的 SYN+ACK。

那么，如何实现呢？办法是把所有选项都编码进 SYN+ACK 数据包的序列号。

在 pf 的实现中，这一步由 `pf_syncookie_generate()` 完成：

```c
uint32_t
pf_syncookie_generate(struct mbuf *m, int off, struct pf_pdesc *pd,
    uint16_t mss)
{
    uint8_t i, wscale;
    uint32_t iss, hash;
    union pf_syncookie cookie;
    PF_RULES_RASSERT();
    cookie.cookie = 0;

    /* 映射 MSS（最大报文段大小） */
    for (i = nitems(pf_syncookie_msstab) - 1;
        pf_syncookie_msstab[i] > mss && i > 0; i--)
        /* 无操作 */;
    cookie.flags.mss_idx = i;

    /* 映射 WSCALE（窗口缩放因子） */
    wscale = pf_get_wscale(m, off, pd->hdr.tcp.th_off, pd->af);
    for (i = nitems(pf_syncookie_wstab) - 1;
        pf_syncookie_wstab[i] > wscale && i > 0; i--)
        /* 无操作 */;
    cookie.flags.wscale_idx = i;

    cookie.flags.sack_ok = 0; /* XXX */

    cookie.flags.oddeven = V_pf_syncookie_status.oddeven;

    /* 计算哈希值 */
    hash = pf_syncookie_mac(pd, cookie, ntohl(pd->hdr.tcp.th_seq));

    /*
     * 将标志值放入哈希中，并对其进行异或操作，以获得更好的 ISS（初始序列号）数值变异。
     * 这不会增强加密强度，目的是防止 8 个 cookie 位直接显示在网络上。
     */
    iss = hash & ~0xff;
    iss |= cookie.cookie ^ (hash >> 24);

    return (iss);
}
```

眼尖的读者会注意到，对于 MSS 和 WSCALE，我们编码的其实并不是正确的值，而是在查找表中找到最接近的匹配值。这减少了编码信息所需的位数，却仍能很好地近似真实值。如果 MSS 或 WSCALE 略小一些，我们会损失一点性能，但影响并不显著。所选的值涵盖了最常用的 MSS 或 WSCALE 值，因此对大多数客户端根本没有性能损失。

这些信息会编码成经过认证的哈希值。也就是说，要重建哈希，你需要原始输入信息（MSS、WSCALE 等）以及密钥。换句话说，攻击者无法预测哈希的结果，因此也无法预测服务器将选择的序列号。这一过程由 `pf_syncookie_mac()` 函数处理：

```c
uint32_t
pf_syncookie_mac(struct pf_pdesc *pd, union pf_syncookie cookie, uint32_t seq)
{
    SIPHASH_CTX ctx;
    uint32_t siphash[2];
    PF_RULES_RASSERT();
    MPASS(pd->proto == IPPROTO_TCP);

    SipHash24_Init(&ctx);
    SipHash_SetKey(&ctx, V_pf_syncookie_status.key[cookie.flags.oddeven]);

    switch (pd->af) {
        case AF_INET:
            SipHash_Update(&ctx, pd->src, sizeof(pd->src->v4));
            SipHash_Update(&ctx, pd->dst, sizeof(pd->dst->v4));
            break;
        case AF_INET6:
            SipHash_Update(&ctx, pd->src, sizeof(pd->src->v6));
            SipHash_Update(&ctx, pd->dst, sizeof(pd->dst->v6));
            break;
        default:
            panic("unknown address family");
    }

    SipHash_Update(&ctx, pd->sport, sizeof(*pd->sport));
    SipHash_Update(&ctx, pd->dport, sizeof(*pd->dport));
    SipHash_Update(&ctx, &seq, sizeof(seq));
    SipHash_Update(&ctx, &cookie, sizeof(cookie));
    SipHash_Final((uint8_t *)&siphash, &ctx);

    return (siphash[0] ^ siphash[1]);
}
```

对生成的哈希做后处理之后，我们就有足够的信息发出服务器的 SYN+ACK 响应。

此时，pf 的处理就结束了。我们既不创建状态，也不对数据包作进一步检查。这也意味着，如果防火墙保护的是另一台主机（即它运行在客户端和服务器之间的路由器上），服务器甚至不会察觉客户端尝试建立新连接。这正是我们想要的结果：服务器无需改动任何代码或配置，就能免受 SYN 洪水攻击。

如果客户端始终不回应，就什么也不会发生。服务器没有记住这个 SYN 消息的任何信息，也没有为它分配内存。另一方面，如果客户端确实回应了（也就是说，它确实是合法客户端，至少就本文讨论而言），我们就必须重建收到原始 SYN 消息时没有保存的信息。

收到 SYN+ACK 消息后，我们先在 `pf_syncookie_validate()` 中验证它：

```c
uint8_t
pf_syncookie_validate(struct pf_pdesc *pd)
{
    uint32_t hash, ack, seq;
    union pf_syncookie cookie;

    MPASS(pd->proto == IPPROTO_TCP);
    PF_RULES_RASSERT();

    seq = ntohl(pd->hdr.tcp.th_seq) - 1;
    ack = ntohl(pd->hdr.tcp.th_ack) - 1;
    cookie.cookie = (ack & 0xff) ^ (ack >> 24);

    /* 我们在设置 cookie（联合体）之前不知道 oddeven。*/
    if (atomic_load_64(&V_pf_status.syncookies_inflight[cookie.flags.oddeven]) == 0)
        return (0);

    hash = pf_syncookie_mac(pd, cookie, seq);

    if ((ack & ~0xff) != (hash & ~0xff))
        return (0);

    counter_u64_add(V_pf_status.lcounters[KLCNT_SYNCOOKIES_VALID], 1);
    atomic_add_64(&V_pf_status.syncookies_inflight[cookie.flags.oddeven], -1);

    return (1);
}
```

我们检查 cookie 是否包含正确的认证字符串。如果正确，就进入 `pf_syncookie_recreate()`，在其中重建原始 SYN 数据包。对 syncookie 系统本身来说，这一步并非严格必需，但我们需要让 pf 知道最初被丢弃的那个 SYN 数据包，以便它创建相应的状态条目。

这还允许 pf 继续处理，并可能将重建的 SYN 数据包转发到远程服务器。远程服务器随后会用自己的 SYN+ACK 数据包回复，其中的序列号与我们的不同。pf 必须修改客户端和服务器之间所有流量的序列号和确认号。幸好，这是 pf 的标准功能。

此时，连接在两端都已完全建立，与未使用 syncookies 建立的连接没有实质差别。关闭连接时不需要特殊操作，因为这并不会给恶意客户端带来制造内存压力的新机会。

## 缺点

到目前为止，我们讨论了 syncookies 如何帮助我们，却没有花多少时间讨论它的缺点。这是否意味着它没有缺点？遗憾的是，并非如此。

前面提到过 MSS 和 WSCALE。使用 syncookies 时，我们无法完整反映客户端提出的值。这意味着在某些客户端上我们会损失一些 TCP 性能。大多数情况下，这无需担心。

另一个缺点就隐含在 syncookies 的工作方式中：即使端口实际上已关闭，我们也会无条件地对 SYN 数据包回复 SYN+ACK。这意味着客户端可能以为连接一切正常，直到完全建立之后却收到 RST。这并不理想，可能导致客户端出现意外行为。也就是说，在用户看来，这种失败可能与“正常”的连接失败不太一样。

确保防火墙立即拒绝发往已关闭端口的包，可以在很大程度上缓解这种情况。这本来就是好做法，如果启用了 syncookies，就更是如此。

另一个缺点是，丢失的 SYN+ACK 数据包没有重传机制。也不可能有，因为一旦发出 SYN+ACK，我们就把它忘得一干二净。这并不太令人担心，因为客户端会认为自己的 SYN 数据包丢了，于是重传 SYN。这会让服务器生成新的 SYN+ACK，希望这次不会再丢。

最后需要注意的是，syncookies 并非魔法。它们对抗 SYN 洪水攻击非常有效，但无法防范其他类型的攻击。例如，如果精心构造的 HTTP 请求占用了 Web 服务器的过多系统资源，syncookies 也阻止不了。

此外，也没有什么能阻止有决心的攻击者从多个不同的客户端 IP 地址发起连接而不伪造源地址。在这种情况下，攻击者仍然有可能打开足够多的连接来耗尽服务器的资源。不过，syncookies 让这种攻击的代价高得多。单个攻击主机就能发起 SYN 洪水攻击，带宽要求适中。而用非伪造的 TCP 连接达到同样效果，则需要多得多的攻击主机。

## 历史

FreeBSD pf 的 syncookie 代码改编自 OpenBSD pf 中的 syncookie 代码。这段代码最初由 Henning Brauer 在 2018 年编写，Alexandr Nedvedicky 提供了帮助。

OpenBSD pf 的 syncookie 代码基于 FreeBSD TCP 栈中的 syncookie 代码，最初由 Jonathan Lemon 于 2001 年开发（a9c96841638186f2e8d10962b80e8e9f683d0cbc）。

OpenBSD 的提交信息把作者归于 Andre Oppermann，这似乎是错的。Andre 确实在 2013 年对 syncookie 代码做了重大改进（81d392a09de0f2eeabaf68787896863eb9c370a8），误解可能就源于此。

## 实现笔记

虽然这些年来 OpenBSD 和 FreeBSD 的 pf 版本有些分化，但相似之处仍然远远多于差异。因此，将 OpenBSD pf 特性移植到 FreeBSD 往往相对简单。主要的障碍在于两者的锁定策略不同。OpenBSD 的 pf 和 OpenBSD 的网络栈一样，由单一锁（NET_LOCK）保护。这样做最大的优点是简单，但也确实带来了一些性能缺点。

FreeBSD 的 pf 采用了更复杂的锁定策略，但换来了更好的性能。

这一点对自适应模式尤其重要。syncookie 代码的其他部分则很好地融入了现有的锁定方式。然而，OpenBSD 的做法是递增、递减同一个计数器值来跟踪半开状态和在途 syncookie 包的数量。在 FreeBSD 中则必须使用原子操作，因为没有等效的 NET_LOCK，而且多个核心可能同时处理 TCP SYN 或其他数据包。

虽然这能保证我们不会少计或多计半开状态或在途 syncookie 包的数量，但它仍然不完美。读取这些值是原子操作，但由于要读取多个值，它们并不总能构成完美的快照。幸运的是，这里并不要求严格精确。最坏的情况是我们稍早或稍晚启用或禁用 syncookies。因为经 syncookie 中介建立的连接和正常连接可以同时建立，用户并不会明显察觉。

## 配置

经过上述讨论，读者如果以为配置 syncookies 很复杂，也情有可原，但事实并非如此。只需在 `pf.conf` 的选项部分添加一行：

```sh
set syncookies always
```

或

```sh
set syncookies adaptive
```

第一种模式始终对 SYN 数据包作出响应，返回 syncookie SYN+ACK。在自适应模式下，pf 只有在大量连接处于半开状态时才会这样做。也就是说，我们回复了 SYN+ACK，正在等待对方的 ACK 响应。这可以说兼有两者的优点：我们既能获得正常 TCP 连接处理的所有好处（即完整的选项协商，连接无法打开时能立即得到反馈），又能在一定程度上防范 SYN 洪水攻击。

自适应模式、低水位和高水位标记（即分别禁用和启用 syncookies 的位置）也可配置：

```sh
set syncookies adaptive (start 25%, end 12%)
```

这些值以状态表大小的百分比表示。如果没有 syncookie 配置行，该功能默认处于禁用状态。这意味着除非用户明确启用 syncookies，否则行为不会改变。

## 结论

syncookies 适合你吗？如果你的系统遭到 SYN 洪水攻击，那它们可能正适合你。如果没遭到攻击，你也许想保持禁用，但即便如此，知道它们的存在也是好事。SYN 洪水攻击是一种非常古老的攻击方式，但只要它们偶尔还能奏效，攻击者就可能决定使用它们。防御者必须准备好合适的工具。

新的 pf syncookie 功能已包含在最近的 12.3 版本中，也将出现在即将发布的 13.1 版本中。

将 OpenBSD pf 的 syncookie 代码移植到 FreeBSD pf 的工作由 Modirum MDPay 赞助。

---

**Kristof Provost** 是自由职业的嵌入式软件工程师，专注于网络和视频应用。他是 FreeBSD 提交者、FreeBSD pf 防火墙维护者，也是 EuroBSDCon 基金会的董事会成员。Kristof 不幸很容易撞上 uClibc 的 bug，还对 FTP 怀有强烈的厌恶。不要和他谈论 IPv6 分片。
