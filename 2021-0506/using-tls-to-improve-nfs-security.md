# 使用 TLS 改善 NFS 安全性

- 原文：[Using TLS to Improve NFS Security](https://freebsdfoundation.org/wp-content/uploads/2021/07/Using-TLS-to-Improve-NFS-Security.pdf)
- 作者：**Rick Macklem**

传统上，NFS 提供的安全性非常有限，基于客户端的 IP 地址/DNS 主机名，并通过 **exports(5)** 配置。这种方式可以通过 IP 地址欺骗来绕过，且对于没有固定、众所周知的 IP 地址或 DNS 主机名的移动客户端来说根本无法使用。此外，所有数据通常以明文在网络上传输，因此容易被嗅探。

RFC2203 于 1997 年 9 月发布，提供了一种机制，通过 GSSAPI 与 Kerberos 机制（通常称为 Kerberized NFS）来缓解至少部分上述问题。当通过“sec=krb5p”（KerberosV 带隐私）使用时，RPC 消息的参数和结果在网络上传输时会被加密。Kerberos 在用户认证方面表现良好，但在机器认证方面不太方便。与 NFSv3 不同，NFSv4 需要“系统主体”，用于维护服务器上的 Open/Byte_range 锁定状态。Kerberos 有基于主机的 Kerberos 主体概念，格式为“host/<FQDN-of-machine>@REALM”，可以为此创建密钥表条目并将其复制到客户端，作为“系统主体”使用。此“<FQDN-of-machine>”实例应能防止密钥表条目（一旦泄露）被另一个客户端使用。然而，这让这种 Kerberos 主体对没有固定、众所周知的 DNS 主机名的移动客户端毫无用处。此外，对于“sec=krb5p”，只有 RPC 的数据负载部分被加密，RPC 头部仍然暴露，导致将加解密工作卸载到专用硬件上变得不切实际。总之，考虑到实施 Kerberos 环境所涉及的管理工作，“sec=krb5p”并未被广泛采用，并且对于没有固定、众所周知的 DNS 主机名的移动客户端效果不佳。

为了改善 NFS 的安全性，一份名为“Towards Remote Procedure Call Encryption By Default”的互联网草案提出：使用传输层安全（TLS）加密网络上的 RPC 消息流量，并使用 X.509 证书进行机器认证。由于 TLS 已被广泛采用，已有专用的硬件卸载解决方案，更不用说高效的软件实现了。本文描述了 FreeBSD 13 中的 NFS over TLS 实现，并展示了针对移动客户端（如笔记本电脑）的示例用例。

## 实现

虽然我将其称为 NFS over TLS，但更准确的说法是 Sun RPC over TLS，因为实现是在内核的 RPC（krpc）中完成的，并且对 NFS 层几乎是透明的。OpenSSL 的库在用户空间中提供了 TLS 的全面实现以及对 X.509 证书的处理。然而，NFS 是在内核中实现的，将所有 NFS RPC 消息传递到用户地址空间以便由 OpenSSL 库处理似乎不切实际。幸运的是，FreeBSD 13 的内核添加了内核 TLS（KTLS）[TLS Offload in the Kernel，John Baldwin，FreeBSD 期刊，2020 年 5 月/6 月](https://issue.freebsdfoundation.org/publication/?m=33057&i=667002&p=12&ver=html5)，它在内核网络栈中高效地处理 TLS 应用数据记录，包括加密/解密。

这为在 TLS 应用数据记录中封装/加密 RPC 消息并在接收端解密/解封装这些 RPC 消息提供了基本机制。然而，它并不处理非应用数据记录，例如用于 TLS 握手的记录。为了处理非应用数据记录，分别为客户端和服务器在用户空间实现了 **rpc.tlsclntd(8)** 和 **rpc.tlsservd(8)**。这些守护进程通过 AF_LOCAL 套接字上的 krpc，以自定义 RPC 处理来自内核的上行调用，工作方式类似 **gssd(8)** 守护进程为 Kerberized NFS 所做的那样。为了处理这些上行调用，守护进程执行 OpenSSL 库调用，承担处理非应用数据记录的重任，包括处理 TLS 握手。守护进程还使用自定义系统调用向内核中的 krpc 注册，并处理需要将文件描述符与内核中已有套接字关联的特殊情况。

当客户端希望使用 NFS over TLS 时，它会发起 STARTTLS Null RPC。Null RPC 是没有参数或结果的 RPC，通常分配为 RPC 编号 0。为了执行 STARTTLS，Null RPC 请求使用新的 RPC 凭证类型 AUTH_TLS。对于 FreeBSD 中的 NFS 服务，如果 rpc.tlsservd 正在运行，krpc 会回复由八个 ASCII 字节“STARTTLS”组成的凭证验证器。NFS 客户端发出这个 STARTTLS 探测后，会触发 TLS 握手，从而在传输 RPC 消息的 TCP 连接上建立 TLS。

此时服务器的操作序列为：

- 阻止 TCP 套接字上的 krpc 接收。
- 发送 Null RPC 回复，凭证验证器为“STARTTLS”。
- 向 rpc.tlsservd 发出握手上行调用。rpc.tlsservd 中处理握手的操作为：

  - 获取 TCP 套接字的文件描述符。此时 krpc 已拥有客户端 NFS 连接的 TCP 套接字，但没有文件描述符引用。这是实现中较具挑战性的部分。我的解决方案是使用守护进程的自定义系统调用将文件描述符与套接字关联。完成后，套接字的关闭工作就交给守护进程，而不是 krpc。
  - 以唯一的 64 位引用号为键，把结构体加入链表，关联套接字文件描述符。
  - 调用 SSL_set_fd() 将套接字与 SSL 上下文关联。
  - 调用 SSL_accept() 执行实际的握手。
  - 如果握手成功，调用 BIO_get_ktls_send() 和 BIO_get_ktls_recv() 来检查是否已在套接字上启用 KTLS。如果其中任何一个返回零，握手视为失败。
  - 根据守护进程的命令行选项，验证客户端提供的任何 X.509 证书，并使用证书中指定的任何用户映射来为用户创建 POSIX <uid, gidlist> 凭证。

  - 向上行调用 RPC 回复一组标志，指示握手是否成功，是否接收到经过验证的证书，以及从证书映射出的 POSIX 用户凭证（如果有）。回复中还包括套接字的唯一 64 位引用号，以及守护进程的启动日期/时间，以便内核可以在后续的上行调用中引用该套接字。启动日期/时间用于把该引用号与守护进程先前或后续实例可能使用的相同引用号区分开。

- 如果握手成功，则把 krpc 套接字标记为使用 TLS，并采用上行调用回复中的标志和凭证（如果有）。
- 解锁套接字上的内核 RPC 接收。

如果握手成功，套接字现在应该准备好处理 RPC 消息，KTLS 会在 sosend() 调用下封装/加密应用数据记录，而在 krpc 使用的 soreceive() 调用下解密/解封装。

如果非应用数据记录位于套接字接收队列的头部，soreceive() 调用的新 MSG_TLSAPPDATA 标志就表示该调用应返回 ENXIO，从而使非应用数据记录保留在套接字接收队列的头部。返回 ENXIO 会触发到 rpc.tlsservd 的上行调用，以处理非应用数据记录。内核代码会阻止 krpc 在套接字上的接收，然后向守护进程发起上行调用，由它处理这些记录。64 位引用号和守护进程的启动日期/时间作为参数传给上行调用，以便守护进程能够识别正确的套接字。

- 这个上行调用只调用 SSL_read()，其长度参数为零。这个调用总是失败，但会在失败之前处理掉套接字接收队列头部的非应用数据记录。

第三次上行调用用于让守护进程关闭并断开 TCP 套接字，64 位引用号和守护进程启动日期/时间作为参数传入。

- 这个上行调用会关闭套接字并将套接字元素从链表中移除。如果 SSL_get_shutdown() 表明尚未关闭，这个上行调用还会在关闭套接字之前执行 SSL_shutdown()，以向客户端发送 Peer Reset TLS 记录。

虽然上述所有操作都由 krpc 处理，但 NFS 服务器确实会用到与 TLS 相关的新标志：krpc 把这些标志传给 NFS 服务器，由服务器根据下面的 **exports(5)** 选项决定是否允许该 RPC。

这里有三个新的 **exports(5)** 选项：

tls - 表示客户端必须使用 NFS over TLS，但不要求在 TLS 握手期间向服务器提供任何 X.509 证书。

tlscert - 表示客户端必须使用 TLS，并且必须在 TLS 握手期间提供经过验证的 X.509 证书。

tlscertuser - 表示客户端必须使用 TLS，必须在 TLS 握手期间提供经过验证的 X.509 证书，并且该证书必须成功映射到 POSIX 用户凭证（<uid, gid_list>）。此映射是从 subjectAltName 中的 otherName 组件找到的登录名生成的，即在登录名后附加“@domain”，其中“domain”与服务器使用的域匹配。只有在 rpc.tlsservd 使用 -u/--certuser 命令行选项启动时，才会生成此映射。

如果未指定上述任何 **exports(5)** 选项，则允许使用 TLS，但不是必需的。

rpc.tlsservd 还提供命令行选项，要求客户端 IP 地址的反向 DNS（rDNS）名称与客户端 X.509 证书中 subjectAltName 的“DNS”组件匹配。这类似于 RFC 6125 建议客户端在验证基于域名的应用服务身份时的做法。由于该选项旨在防止客户端 IP 地址欺骗，无法使用 **exports(5)**，因为 **exports(5)** 本身就是按客户端 IP 地址来配置的。因此，该选项要求所有使用 NFS over TLS 的客户端都必须满足这一标准，否则握手就会失败。它是最强的客户端主机身份检查，但要求所有客户端都必须拥有经过验证的 X.509 证书，并且证书的 subjectAltName 中的 DNS 组件正确。当指定此选项时，所有客户端还必须具有固定、众所周知的 DNS 地址。

客户端守护进程的功能与此类似，但有所不同。与 rpc.tlsservd 不同，rpc.tlsclntd 仅在指定了 -m/--mutualverf 命令行选项时才需要证书。客户端还可以处理存储在不同文件中的多个证书，以防不同的 NFS over TLS 服务器需要不同的证书。

当 NFS 挂载与服务器建立新的 TCP 连接，并且指定了“tls”挂载选项时，krpc 将执行以下操作：

- 发送带有 AUTH_TLS 类型凭证的 Null RPC 请求。
- 如果收到带有凭证验证器（由 ASCII 字节“STARTTLS”组成）的 Null RPC 回复：
  - 阻止内核 RPC 在新 TCP 套接字上的接收。
  - 向 rpc.tlsclntd 发起握手上行调用。为了处理握手，rpc.tlsclntd 中的操作为：
    - 为 TCP 套接字获取文件描述符。此时 krpc 已经拥有客户端的 NFS 连接的 TCP 套接字，但没有该套接字的文件描述符引用。这部分通过守护进程的自定义系统调用完成，与 rpc.tlsservd 类似。
    - 调用 SSL_set_fd() 将套接字与 SSL 上下文关联。
    - 如果守护进程是使用 -m/--mutualverf 命令行选项启动的，则调用 SSL_[ctx_]use_certificate_file()/SSL_[ctx_]use_PrivateKey_file() 在握手期间提供证书。上行调用的参数可以覆盖证书/密钥文件的默认名称。默认名称为“cert.pem”和“certkey.pem”，但可以通过“tlscertname”挂载选项在每个挂载上覆盖，以防不同的 NFS 服务器需要不同的证书。
    - 调用 SSL_connect() 执行实际的握手。
    - 如果握手成功，调用 BIO_get_ktls_send() 和 BIO_get_ktls_recv() 检查 KTLS 是否已在套接字上启用。如果其中任何一个返回零，则认为握手失败。如果握手成功，以唯一的 64 位引用号为键，把结构加入套接字文件描述符的链表，并向上行调用 RPC 回复，指示握手成功。回复中包含套接字的唯一 64 位引用号，以及守护进程的启动日期/时间，以便内核在随后的上行调用中可以引用该套接字；否则关闭套接字，并向内核回复失败，这将导致所有后续的 NFS RPC 失败并返回 EACCES。
  - 收到上行调用回复后，krpc 设置标志，指示握手是否成功，并解除对套接字的 krpc 接收阻塞。

对于客户端，如果挂载时指定了“tls”选项，而 STARTTLS Null RPC 或 TLS 握手失败，那么所有 RPC 都会失败并返回 EACCES。这样做是为了确保指定了“tls”选项的 NFS 挂载只有在 TLS 正常工作时才能正常使用。

## 移动设备（如笔记本电脑）作为用例

移动设备，如笔记本电脑，通常可以从任何地方访问互联网，并且没有固定、众所周知的 IP 地址。为了允许笔记本电脑从互联网上的任何地方挂载 NFSv4 文件服务器，需要一些合理的安全机制。虽然 NFS over TLS 可以用于 NFSv3 挂载，但从任何地方启用 NFSv3 挂载会比较麻烦，因为 Mount 协议通过 rpcbind 使用动态分配的端口号，而 NFSv4 挂载只使用端口 #2049。因此，本示例将使用 NFSv4 挂载。

可以使用带有隐私保护的 Kerberized NFS 从 FreeBSD 笔记本电脑挂载。笔记本电脑用户需要执行以下命令：

```sh
# sysctl vfs.usermount=1 - 以 su/root 身份执行
# service gssd onestart - 以 su/root 身份执行
% kinit - 获取用户的 TGT
% mount -t nfs -o sec=krb5p,nfsv4,minorversion=1 nfsv4-server.uoguelph.ca:/ /mnt
 - 以非 root 用户身份执行
 - 使用挂载点
% umount /mnt
```

通过使用挂载选项“sec=krb5p”，但不使用“gssname”挂载选项，FreeBSD 客户端将使用“用户主体”作为“系统主体”。如果用户的 TGT 在“umount”之前过期，这个挂载就会彻底失败。

据我所知，这种方法并未广泛采用，可能是因为安装 Kerberos 和维护可以从互联网上任何地方访问的 KDC 所需的工作量。

要使用 NFS over TLS 实现这一点，需要为客户端生成 X.509 证书。虽然有多种创建/签署 X.509 证书的方法，但借助站点本地 CA 就能轻松完成，而该 CA 由 FreeBSD 13 中的 **openssl(1)** 命令管理。

- 为笔记本电脑创建由站点本地 CA 签名的证书。使用 **openssl(1)**，可能需要执行以下命令：

  ```sh
  # openssl genrsa -aes256 -out certkey.pem
  # openssl req -new -key certkey.pem -addext "subjectAltName=otherName:1.3.6.1.4.1.2238.1.1.1;UTF8:rmacklem@uoguelph.ca" -out req.pem
  # openssl ca -in req.pem -out cert.pem
  ```

- 将 cert.pem 和 certkey.pem 以某种安全的方式复制到笔记本电脑的 **/etc/rpc.tlsclntd** 目录中。
- 启用客户端守护进程，使用该证书。
  - 编辑 **/etc/rc.conf** 并添加：

    ```sh
    tlsclntd_flags="-m"
    ```

  - 由于使用了“-aes256”选项，rpc.tlsclntd 在启动时会提示输入密码短语，因此最好在执行挂载之前手动启动守护进程，而不是在系统启动时启动。
  - 如果希望在系统启动时启动，请添加以下内容到 **/etc/rc.conf**：

    ```sh
    tlsclntd_enable="YES"
    ```

  - 或者在挂载之前手动启动：

    ```sh
    # service tlsclntd onestart
    ```

- 笔记本电脑连接到互联网后，就可以以 su/root 身份执行挂载：

  ```sh
  # mount -t nfs -o nfsv4,minorversion=1,tls nfsv4-server.uoguelph.ca:/ /mnt
  ```

由于客户端提供了由站点本地 CA 签名的证书，服务器可以合理地确信客户端拥有由站点本地 CA 管理员创建的证书。创建客户端私钥时使用的“-aes256”选项迫使 rpc.tlsclntd 在启动时提示为密钥输入密码短语。这就避免了一种轻易的失陷情形：笔记本电脑被盗，或证书/密钥文件被复制到另一个客户端。如果证书要在未经授权的客户端上使用，必须通过某种方式捕获或破解密码短语。

如果因任何原因笔记本电脑不再允许挂载，也可以撤销证书并将其添加到证书吊销列表（CRL）中。

在上述示例中，所有在服务器上执行的 RPC 将使用 NFSv4 服务器上登录名“rmacklem”的 POSIX 凭证（<uid, gid_list>）。这避免了笔记本电脑需要与服务器保持统一的 uid 和 gid 空间。它还将因笔记本电脑被入侵而导致的风险限制为“rmacklem”可访问的文件。此可选配置可能与互联网草案不符。该草案的一位共同作者认为，根据 TLS 握手期间提供的 X.509 证书把客户端 RPC 凭证映射到特定用户很有用，事实上他为这种做法创造了“TLS 身份压缩”（TLS Identity Squashing）这个术语。然而，这位作者更倾向于使用数据库将证书的 <issuerName, serialNumber> 元组映射到“用户”。他认为将“用户”包含在证书中混淆了“机器”与“用户”凭证。作为务实主义者，我认为将“用户”包含在证书中只是实现这一目标的一种简单方法。如果这种做法成为首选实践，rpc.tlsclntd 可以修改为使用平面文件/数据库来实现这一点。

以上只是示例用例。守护进程的命令行选项支持多种配置，从仅要求用 TLS 加密传输中的 RPC 消息，到要求所有客户端提供可验证的 X.509 证书，其中 subjectAltName 的 DNS 组件必须与客户端 IP 主机地址的 rDNS 名称匹配。客户端也可以按 RFC 6125 推荐的方式验证 NFS 服务器（作为 TLS 域名应用服务器）的真实性。

要在 FreeBSD 13 上设置 NFS over TLS，请参阅：<https://people.freebsd.org/~rmacklem/nfs-over-tls-setup.txt>

另外，请查阅 **rpc.tlsclntd(8)**、**rpc.tlsservd(8)**、**exports(5)**、**ktls(4)** 和 **mount_nfs(8)** 的手册页。

---

**Rick Macklem** 从 1980 年起在计算机科学系担任系统管理员 30 余年，管理着包括 BSD 系统在内的多种系统。当运行 4.3BSD 的 VAX 11/780 要被 MicroVAXII 系统替换时，4.3BSD 上需要 NFS，Rick 便实现了它并贡献给 CSRG。Usenix 论文《Lessons Learned Tuning the 4.3BSD NFS Implementation》描述了作为这项工作的一部分完成的首次基于 TCP 的 NFS 实现。Rick 现已退休，但仍继续参与 FreeBSD 上 NFS 的开发。
