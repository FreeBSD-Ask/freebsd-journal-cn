# 编辑日志

- 2026.12.21（补遗复核：2020-0910 期 12 篇，全期完成）
  - `foundation-letter`：签名 Anne Dickison 加粗
  - `events-calendar`：`- 作者` 行上移至元数据区，署名大写改正常；末尾 YouTube 链接与正文接为一行
  - `new-faces`：署名/简介大写改正常；说话人半角冒号改全角；“汇编语言”改“汇编器”；Rainer 两段（FLEX 软件清单、数据管理职责）与 1996 年初见 FreeBSD 一段按原文重写
  - `articles-for-freebsd-journal`：署名/简介大写改正常；“他是一个热衷……”等句去“一个”与重复代词
  - `code-review`：署名大写改正常；“来自 Port devel/arcanist”语序修正
  - `doc-committer`：删除原文没有的“译者警告”块；署名/简介大写改正常
  - `freebsd-translator`：删除原文没有的“译者警告”块；署名/简介大写改正常；“最后的思考”改“结语”；“开发团队：纪念”改“悼念”
  - `summer-of-code`：署名/简介大写改正常
  - `warner-losh`：作者行原为“BSD Now 第 362 集……”，改为“Allan Jude、Benedict Reuschling”，集数与日期移入正文；Alan Jude 按正确拼写改为 Allan Jude；`shutdown` 命令后多余空格修正
  - `we-get-letters`：简介大写改正常
  - `why-do-you-use-freebsd`：作者由“FreeBSD 社区”改为 Anne Dickison（与原文文末署名一致）；一处引号未闭合补全
  - `writing-commit-messages`：署名/简介大写改正常；“为多个其他开源项目做出了贡献”改“贡献代码”
  - markdownlint 0 问题

- 2026.12.21（补遗复核：2017-0708 期 9 篇，全期完成）
  - `understanding-docker-for-freebsd-users`：补译整节“查看宿主机上的镜像”（`docker images`/`docker rmi` 与共享层重复计数，原文有、中文整节缺失）；按官方 PDF 原图恢复 `df` 输出三列数值（原中文删列且行错位）；从 PDF 提取三幅架构图（Xen、Docker 进程关系、Jail）并插入；OCI 多 ABI 段归入“Docker 在 FreeBSD 上？”（原误置于“未来方向”且与后节重复）；若干机翻腔修正
  - `network-traffic-analysis-lynx`：TLS 段被拆断的句子接回原位并删除重复段；三处锁分析残缺代码块（只有表头与锁名、数值全缺）删除，保留对应图片；CPU“16 个物理核心”补“每颗”；pieces“部分实现”→“组件全部实现”；“对我们不感兴趣”主客颠倒；“为其生成的证书”指代修正；作者简介长定语拆分
  - `getting-started-with-iohyve`：资料/安装命令按英文拆回两块；`iohyve info -v` 检查句归位；ISO 文件名断段合并；`ezjailadmin`→`ezjail-admin`；8 处 `dataset` 统一为“数据集”；作者简介“你能在家里发现他”改述
  - `openrc`：SYNCDHCP 逻辑颠倒修正（原文义为“不在前台运行则不可靠、缺少后台能力则挂死启动”）；appliance“家电设备”→“专用设备”；`openrcupdate` 链接补连字符；`loader.conf`/`rc.conf` 改加粗路径；thousands“成千上万”→“数千”；多处句法修正
  - `svn-update`：pay homage/outlived its usefulness 语义还原；EISA 译名“扩展工业标准结构”；“Ports 系统”→“Ports”
  - `new-faces-of-freebsd`：Richard 第二段补 `**Richard：**` 前缀
  - `events-calendar`：元数据区结构修正
  - `conference-report`、`letter-from-the-foundation` 核对人名、日期、会议信息无问题
  - markdownlint 0 问题

- 2026.12.21（补遗复核：2020-0708 期 8 篇，全期完成）
  - `foundation-letter`：H2 标题保留；核对 20 周年内容无问题
  - `events-calendar`：`- 作者` 行上移至元数据区，署名大写改正常；“欢迎投稿！！”双感叹号修正
  - `we-got-letters`：删除英文原文没有的杜撰来信引文（“亲爱的回信实体……”）；简介大写改正常
  - `freebsd-friday`：署名大写改正常
  - `warner-losh`：作者行原为“BSD Now 第 362 集……”，改为“Allan Jude、Benedict Reuschling”，集数与录制日期移入正文；Alan Jude 按正确拼写改为 Allan Jude
  - `building-and-running`：署名/简介大写改正常；“志愿者是短暂的”改为“志愿者的参与是短暂的”；18 个月未使用条款表述修正；“与自身产品相关的专属代码”等句重写
  - `minecraft-server`：署名/简介大写改正常
  - `new-faces`：署名/简介大写改正常；Baptiste、Ed、George、佐藤、Kyle、Mark 各段多处机翻句式重写（轮值 portmgr、旗手角色、镜像站、非提交者入库、portmgr 联络员目标等）
  - markdownlint 0 问题

- 2026.12.21（补遗复核：2020-0506 期 8 篇，全期完成）
  - `letter-from-the-foundation`：原译文误抄 2020-0102 期来信（“庆祝免费访问一周年”），按本期英文原文重译为“更多线上活动即将推出”（Office Hours、FreeBSD Fridays）
  - `events-calendar`：原译文误抄 2020-0102 期日历（SCaLE/FOSSASIA/BSDCan/AsiaBSDCon），按本期英文原文重写为 FreeBSD Fridays 与 FreeBSD Office Hours 两条
  - `we-get-letters`：原译文误抄 2020-0102 期“Research”问答，按本期英文原文重译为远程办公网络问答（MTR、抓包、IPv6、SSH）
  - `an-interview-with-michael-w-lucas`：作者行改为“Allan Jude、Benedict Reuschling”；“证书授权基础设施”改为“证书颁发机构（CA）基础设施”；ZFS 与 jail 段落重译
  - `freebsd-guides-freebsd-desktop-distrobutions`：署名大写改正常；删除原文没有的“译者注”；“基本操作系统”改为“基本系统”；freebsd-update 大小写修正；多条机翻句式重写（部署载体、用户端属性、NomadBSD 等）
  - `freebsd-guides-bulk-ports-management-with-poudriere`：署名大写改正常；“复制并移动”改为“复制”；port origin 术语修正；“为了继续使用它”等生硬句重写
  - `new-faces-of-freebsd`：署名/简介大写改正常；Richard 长答按英文原文重译（删去“归档”误译、驾驶式长句拆分）；标题问句与原文对齐
  - `tls-offload-in-the-kernel`：署名/简介大写改正常；“mbuf 聚集体”改为“mbuf 簇”；“最终思考”改为“结语”；“作出了贡献”改“贡献过代码”
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2017-0506 期 11 篇，全期完成）
  - `whats-going-on-with-cloudabi`：Argdata 节归位、六处被空行劈开的段落接顺（与同日 `ddf7cae` 一致，另补 Boost/LevelDB 定语拆分、32C3 演讲措辞、Kubernetes 与 IRC 句去“由于”）
  - `toward-oblivious-sandboxing-wit-capsicum`：补译“生成沙箱子进程的职责。`capsh` 就是这样一种进程”整句（原句悬空在“这些都是”）；补“能力”内联定义；“由它 `fork` 出”去反引号
  - `svn-update`：整篇按英文重排——补回全部 11 个 `##` 条目标题（原文标题在 PDF 双栏抽取中丢失）、条目与链接分行，顺序为 ipfw_pmod → pom → arm64 XN → PAN → ChaCha20 实现 → dummynet/restore/mixer/ctm/loader/零长度六条 → RC4 替换
  - `book-review-designing-bsd-rootkits`：定价补 `$` 符号，元数据行加粗，与其他期书评统一
  - `new-faces-of-freebsd`：补 `## Eugene Grosbein` 与四个 `###` 问题标题、`**Eugene：**` 前缀（原全篇无标题层级）
  - `events-calendar`：元数据区结构修正（“2017 年夏季”移至作者行之后）
  - `letter-from-the-foundation`：“基金会董事会理事”→“基金会董事”，与 2017 年其他期统一
  - `cadets-blending-tracing-and-security-on-freebsd`、`gaming-bsd`、`pfsense-and-security`、`freebsds-firewall-feast` 逐段核对数字、合同号、命令、术语无问题
  - markdownlint 0 问题

- 2026.12.20（补遗：2017-0506 `whats-going-on-with-cloudabi` 章节顺序与断行）
  - 按英文原文把“Argdata：现在是独立库”一节移到“二进制接口的形式化”之后（此前被 PDF 分栏抽取插到了形式化段落中间）
  - “所有这些 / 功能由 `cloudabi-run` 一次性实现”处被拆断的句子重新接顺
  - 32 位、64 位定义副本一句按原文重写，去掉“由于”框架
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2020-0304 期 9 篇，全期完成）
  - 各篇署名/简介姓名全大写改为正常首字母大写（Deb Goodkin、Anne Dickison、Dru Lavigne、Alan Somers、Allan Jude、Kyle “DRKK” Kneisl、Kristof Provost）
  - `events-calendar`：`- 作者` 行上移至元数据区；按英文原文把会议顺序调整为 BSDCan、开源峰会北美站、EuroBSDCon，并把 COVID-19 说明段移到小标题之后
  - `foundation-letter`：补二级标题“致社区的感谢信”
  - `freebsd-foundation-project-development-update-toolchain-modernization`：`gcc 兼容驱动器`误译改为“GCC 兼容驱动”；“弃用 GCC 4.2.1”按原文改为“移除”；名人堂与荣誉提名改为加粗小标题
  - `fuse-driver-update`：补顶部 `- 作者`；从官方 PDF 渲染提取“FUSE API Stack”架构图（png/2020-0304/fuse-driver-update-01.png），替换原先散落的图注文字；“许可证上的灵活性”改为“许可证上保持合规”；advisory lock 统一为“建议性锁”；代码块内多余空格修正
  - `openzfs-encryption-arrives-on-freebsd`：简介姓名大写改正常；“外加校验”改为“外加奇偶校验”；结论段“同样难以反驳的是……”长句拆开重写
  - `the-humble-bridge`：补顶部 `- 作者`；从官方 PDF 提取两张火焰图（png/2020-0304/the-humble-bridge-01/02.png）并插入原文对应位置；工具名 pkt-get 按实际命令名与 Ports 包名改为 pkt-gen；DragonFlyBSD 大小写统一
  - `we-get-letters`：按英文原文重排，第一封回信归位到来信之后；“别再装你那软弱的”处的分栏截断重新接顺；“眼球”改“注意”；补全被 PDF 截断的结尾三段（交出隐私、威胁判断、联网计算机不私密）与联系邮箱、Michael W Lucas 简介；`letters@freebsdjournal.org`
  - `new-faces-of-freebsd`：人名 Dal’Ava 弯撇号改直撇号，与英文原文一致
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2017-0102 期 9 篇，全期完成）
  - `freebsd-powered-lcd-advertising-displays`：从官方 PDF 提取开篇照片并补图注（原文有、中文缺）；RS-232-C 硬件串口“Port”改“串口”（Port 专指 FreeBSD Ports）；user mode 改“用户态”；两处被动句改主动；Xinerama 句拆解；USB 存储设备/闪存/闪存盘统一为“USB 闪存盘”；`wx-config` 加反引号；configure 续行缩进恢复；“链接 object 文件”改“链接目标文件”
  - `flightaware-and-freebsd`：syslog.conf 示例 `!postgres`、`!-postgres` 恢复独占一行（合并会使程序名列表失效）；TRIM 句还原“禁用 TRIM”而非“禁用问题”；justify、per-jail、least common denominator、set out to explain、each shop 等措辞修正；补“大量使用”缺失宾语
  - `improving-the-freebsd-translation-tools`：按官方 PDF 版面重排章节（潜力 → 我们学到了什么 → 致谢 → 链接，原中文顺序错乱且多一处分隔线）；problem/challenge、instead of、paraphrase、very large、交叉授粉、熟悉度、被允许等处修正
  - `book-review`：删除 PDF 附带的 *FreeBSD Mastery: Advanced ZFS* 书籍广告尾块
  - `events-calendar`：元数据区结构修正（“截至 2017 年 3 月”移至作者行之后），2017-0304 同款问题一并修正
  - `svn-update`、`letter-from-the-foundation`、`the-foundations-global-efforts`、`new-faces-of-freebsd` 核对修订号、版本号、人名、数字无问题
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2020-0102 期 9 篇，全期完成）
  - 各篇署名/简介/发言人姓名全大写改为正常首字母大写（Deb Goodkin、Dru Lavigne、Tom Jones、Mitchell Horne、Olivier Cochard-Labbé，访谈 speaker 标签 BENEDICT/ALLAN/TRENTON → Benedict/Allan/Trenton）
  - `new-faces-of-freebsd`：删除文末被 PDF 抽取打乱的书籍广告块（含一个被拆进 ```sh 代码块的假内容）
  - `we-get-letters`：按英文原文重排，把来信移到回信之前，补全被 PDF 分栏抽取截断的“测试/结果”列表与结尾（研究/科学推荐语、联系邮箱、Michael W Lucas 简介）；“别再装你那软弱的”句子重新接顺
  - `freebsd-foundation-report`：删除正文中间的排版性引用块（与正文重复）；`- 作者` 移至顶部元数据；简介大写改正常
  - `getting-started-with-freebsd-risc-v`：补顶部 `- 作者`；原文末尾句被 PDF 截断（"随着 RISC-V 持续成长，"）忠实保留并在 CHANGELOG 记录
  - `jail-vnet-by-examples`：删除正文中部的排版性 byline（移至顶部）；“host **/**”改为“host 根路径 **/**”；vnet(9) 手册页原文的 prison 经联网核实为真实用词，保留不改
  - `interview-with-trenton-schulz`：三处被 PDF 抽取插入口中的方括号标记[其中一位]/[转向 Mac 是因为]/[构建系统]融入正文，恢复完整语句
  - `freebsd-in-network-research-and-standardization`：补顶部 `- 作者`；简介大写改正常
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2019-1112 期 8 篇，全期完成）
  - 各篇署名/简介姓名全大写改为正常首字母大写（Dru Lavigne、Michael W Lucas、Benedict Reuschling）
  - `conference-reports`、读者来信等多处文末 "•" 残留符清除
  - `jail-migration`：删除 PDF 附带书籍广告块（含全大写的 Michael W LUCAS 署名）
  - `an-interview-with-kirk-mckusick`：Rick Macklin 按 FreeBSD 官方正确拼写校正为 Rick Macklem（经官方资料核实）
  - `arranging-your-virtual-network-on-freebsd`：正文与延伸阅读中反引号包裹的 URL 改为尖括号链接；"局域地址"→"局域网地址"
  - `we-get-letters`、`new-faces-of-freebsd`：反引号 URL/邮箱改为尖括号链接
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2014-0506、2014-0304、2014-0102 三期，共 29 篇完成）
  - 2014-0506：`ipfw-an-overview` 五处（inevitably“难免如此”、qualitative network variability“网络质量变化”、criteria“机器自身情况”、补译 address them 的宾语、128kb 单位回归）；`tcp-connection-rate-scaling` 三处（“旨在……服务”、partially“部分”、rw:tcp 三重被动改主动）；`ports-report` G+1 写法；`svn-update`、`letter-from-the-foundation`、`events-calendar`、`this-month-in-freebsd` 核对修订号、日期、人名、BSDA/BSDP 无问题
  - 2014-0304：`poudriere` 补译“See screen shot.”并从官方 PDF 提取 Poudriere 3.1 Web 界面截图（png/2014-0304/poudriere-01.png），web→Web，三处机翻腔与标点修正；`hwpmc` “此处略”→“有意留空”、“大写 P 命令行开关”→“大写的 `-P` 开关”；`journaled-soft-updates` fsync 句改述；`ports-report` 与本期英文逐段一致（en-index 过期备注“对应 5/6 月号”已更正），G+1 写法；`letter` PCBSD→PC-BSD；`from-1-x-to-11-x` 补全 **/usr/pbi/.mounts/\<app\>** 的尖括号转义（裸露尖括号会被 Markdown 当 HTML 标签吞掉，路径显示残缺）
  - 2014-0102：`implementing-system-control-nodes-sysctl` 补译整段 SYSCTL_NODE 分支节点宏说明（漏译）；`getting-started-with-freebsd-on-beaglebone-black` 补译 micro-SD 插入句、FTDI TTL232R-3V3 型号回归、两处 `$ sudo` 代码块按英文还原；`the-future-of-storage` 补译 L2ARC 段 dataset compression 句、5 微秒句归位 L2ARC 段并删除一般 LZ4 段重复、shorn write→残缺写入、多处机翻腔；`clang-in-10` 八处（唯一的例外、Lots of things、both libc++ and libstdc++、libmap.conf 反引号、relaxed 排序等）；`freebsd-and-commercial-workloads`、`ports-report`、`events-calendar`、`this-month-in-freebsd`、`letter-from-the-foundation`、`svn-update` 核对版本号、修订号、日期、人名无问题
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2019-0910 期 8 篇，全期完成）
  - 各篇署名/简介姓名全大写改为正常首字母大写（John Baldwin、Anne Dickison、Benedict Reuschling、Brad Alexander、Chris Iroanya、Tara Sawyer、Michael W Lucas、Andrew Fengler）
  - `events-calendar`：`- 作者` 行从正文中部上移至元数据区；FOSDEM 前多余空格修正
  - `conference-reports`：vBSDcon、EuroBSDcon 两节的"作者：xx"统一为加粗"作者：**xx**"
  - `capsicum-update-2019`：man 页引用 cap_enter(1) 按英文原文笔误校正为 cap_enter(2)
  - `we-get-letters`、`improving-memory-permissions`、`configuring-full-disk-encryption`：核对无问题
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2019-0708 期 8 篇，全期完成）
  - 各篇署名/简介姓名全大写改为正常首字母大写（John Baldwin、Dru Lavigne、Andrew Fengler、Tara Sawyer、Michael W Lucas）
  - `we-get-letters`、`hashicorp-nomad`：删除文末 "•" 残留符
  - `iocage-the-one-true-jail-manager`：删除正文中重复的运行标题"iocage / 真正的 Jail 管理器"
  - `hashicorp-nomad`："都能搞定让你的任务跑起来的工作"改为"都能胜任让你的任务跑起来这项工作"；`fetch.nomad`、`build-hello-jail.nomad`、`.sum`、`.nomad`、`python.nomad` 补反引号；`**/tmp/Nomad\***` 破坏的加粗改为"以 **/tmp/Nomad** 开头的目录"
  - `hashicorp-nomad` 代码块清单在官方 PDF 中为图片，文本层缺失，无法补全（已联网核实，仅 PDF 直链、网页版 404），正文保留现状
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2019-0506 期 9 篇，全期完成）
  - 各篇署名/简介姓名全大写改为正常首字母大写（Dru Lavigne、Anne Dickison、Steven Kreuzer）
  - `conference-report`：删除文末 "•" 残留符
  - `media-servers-on-non-rpi`：删除文末 "•" 残留符
  - `new-faces-of-freebsd`："Gosper 持续对数"改为数学标准译名"Gosper 连对数"（continued logarithm，经 arXiv 中文题名核对）
  - `events-calendar`：SANOG 届数按事件编号 SANOG34 校正为"第 34 届"（英文原文误作 32nd），署名修改
  - `svn-update`：署名修改
  - `we-get-letters`：修正 PDF 分栏抽取导致的结构错位，把"亲爱的 Boring"回信移到"Not Stupid, Just Bored"来信之后；删除残留 "•"
  - `introduction-to-hardware-hacking-on-freebsd`：GPIO 标志清单补回标志码 IN/OUT/OD/PP/TS/PU/PD/II/IO；P8 引脚表补回 P8 引脚号列（14/16/18）；代码块中错位的颜色注释恢复为行内注释；删除文末 "•"；表格列风格修正
  - `running-icinga2-on-the-raspberry-pi3`：`icingacli setup token create` 的 `-config` 连字符由 en dash 校正为半角连字符；删除文末 "•"
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2019-0304 期 9 篇，全期完成）
  - 各篇作者简介姓名全部大写改为正常首字母大写（George Neville-Neil、Dru Lavigne、Deb Goodkin、Michael W Lucas、Benedict Reuschling、Steven Kreuzer、John Baldwin、Kristof Provost）
  - `letter-from-the-foundation`：实践经历→亲身经历
  - `conference-report`：承办→主办 EuroBSDCon；"给自由和开源软件开发者…"改为"为自由开源软件的开发者…"
  - `new-faces-of-freebsd`：仅署名修改
  - `we-get-letters`："不比那些有明显症状的故障更不真实"改为"与…一样真实"；"最拐弯抹角的恭维方式"保留
  - `events-calendar`：署名修改
  - `excess-ldap-connection-using-dtrace`：删除文末 "•" 残留符
  - `the-automated-testing-framework`：将 PDF 页眉错位的"作者：Kristof Provost"移至顶部元数据；删除文末 "•" 残留符；stderr 选项按英文原意校正为 -e empty
  - `svn-update`：CPUID 叶号 0x8000_001 [de] 去掉多余空格
  - `debugging-with-gdb-on-freebsd`：仅署名修改
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2024-1112 期 bhyve 篇、字符设备驱动教程第二篇，全期完成）
  - `bhyve-for-the-linux-and-windows-users`：hypervisor 统一译“管理程序”（3 处），Red Hat 拼写修正，补译 KVM/NVMe 存储配置困难一句，P9 配置句重写，OpenNTPD 约束说明、Windows11 ISO 说明句、两处代码块英文注释翻译为中文，关闭主机→关闭客户机，客户端→客户机，包管理库→软件包仓库，作者简介人名加粗
  - `character-device-driver-tutorial-part-2`：翻译三处未译代码块英文注释（Increase the number of writers、O_NONBLOCK/O_ASYNC is supported、Wakeup any waiting writers）；“在写入末尾时不会增长的文件”→“写入超过末尾时也不会增长的文件”；阻塞写入句改述；消费者→使用者、“来检查是否”→“来判断是否”；“读取了 64 字节输出”→“读取了这 64 字节数据”
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2014-0708 期虚拟化专题，10 篇完成）
  - `the-use-method`：DTrace 单行命令内 `tdq_cpu[cpu].tdq_load`、`g_bio_run_down.bio_queue_length` 恢复英文原有的前置反引号；`iostat`/`netstat` 补“吞吐量”；`top` 说明“Processes:”也可显示当前值；删除 lockstat 句中重复的 bustop 整句；小标题“持续分析”→“后续分析”（Continuous Analysis）；删除文末增译“——它能让 USE 方法更易用”
  - `xen`：补译整段漏译（引入 PVH 支持伴随代码结构改造，新增 xenpv 总线，图 3）；Xen 2003 年以 GPLv2 开源管理程序形式发布一句重写；PV 定时器与 PV IPI；“TI QMAP5”→“TI OMAP5”（OCR 误识）；“FreeBSD 10 起可以”→“即可以”；“早期的 i386 PV 移植”→“尚在雏形阶段的 i386 PV 移植”
  - `using-bhyve-for-freebsd-development`：dnsmasq“由……配置决定”→“通过配置文件中的设置进行配置”，补“默认会安装一份示例配置”；开发用途句改述为“让宿主机把客户机当作远程目标来调试”；标题“通过 bhyveload(8) 的宿主机文件系统引导测试内核”→“使用 bhyveload(8) 的宿主机文件系统”；“客户机 vm0 的宿主机目录”→“宿主机上为客户机 vm0 准备的目录”；示例 9、10 句改述为“用宿主机上构建的客户机内核演示了这些步骤”
  - `freebsd-in-the-amazon-ec2-cloud`：区域例外句移位；SSD“存储增加 10 倍”→“增加到 10 倍”；补译脚注 [10] ICMP type 3 code 4；插入 m3.medium 每小时 $0.07 费用提示块；删除 `firstboot_pkgs_list` 后“并自动启动相应服务”增译；`Drupal password: <12 characters>`；“AWS 可用性服务”→“AWS 易用性服务”；“优化可用性”→“优化易用性”
  - `svn-update`：Ports 提交 4096 位系英文原文自身错误，按禁止篡改技术参数保留原样
  - `ports-report`、`conference-report`、`letter-from-the-foundation`、`events-calendar`、`this-month-in-freebsd`：核对修订号、日期、会议日程、人名、数字均与英文一致，无问题
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2024-0910 期 Kyua、VPP、字符设备教程三篇，全期完成）
  - `enhancing-freebsd-test-suite-parallelism-with-kyuas-jail-feature`：TAP 重复“协议”、jail 数量限制与隐式参数句、由于/关于框架、作者简介领域列表。
  - `porting-vpp-to-freebsd-basic-usage`：VPP 全称改为 Vector Packet Processing，修复 show runtime 输出中拆开的 2265684，cache thrashing 改“缓存抖动”。
  - `character-device-driver-tutorial`：重写字符设备语义句，一款→一个，panic 措辞、bare character 常量改用反引号，清单 6 缩进与 malloc 类型大小写。
  - markdownlint 0 问题。

- 2026.12.20（补遗复核：2014-0910 期 10 篇）
  - `why-set-up-pf-on-your-freebsd-systems`：“有史以来最彻底的网络门挡”→“堪称网络门挡的典范”；“但尽管如此”→“但无论怎么尝试”（还原 try as one might 让步语义）
  - `lldb`：代码块 `_M_p  =` 双空格改为单空格，与英文源一致
  - `this-month-in-freebsd`：OpenStack “宿主机”→“计算宿主机”（compute host）
  - `science-systems-and-freebsd`：Swinburne University of Technology 通行译名“斯威本科技大学”
  - `conference-report`：补译 upstreaming ASLR patches（上游化）；OCR 误拼 Andy Tanembaum→Tanenbaum
  - 其余 5 篇（ule、svn-update、events-calendar、ports-report、foundation-letter）核对修订号、日期、数字、链接一致
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2024-0910 期 pacing、paperless、Valgrind 三篇）
  - `adventures-in-tcp-ip-pacing`：修 ACK 时钟图注与“bottom arrow”、stretch ACK 与隔包确认、HPTS 的 callout 机制、monolithic→单调、tcp_output 标志与 Pacing 超时句、sysctl 表格五处描述。
  - `practical-ports-go-paperless`：栏目名与图注改为“实用 Port”，PAPERLESS_TIME_ZONE 的 UTF 改 UTC，hardening→加固，Let's Encrypt 品牌，目录→文件路径。
  - `valgrind-on-freebsd`：Port 术语（section 移植→Port）、推测执行、动态链接器（rtld）、Red Hat 拼写、以及多处“进行 + 抽象名词”改具体动词。
  - markdownlint 0 问题。

- 2026.12.20（补遗复核：2014-1112 期，9 篇完成，video-drivers 待补图）
  - `pfsense-a-3-hour-tour`：补回“强大”防火墙（powerful）；“对底层组件一无所知”→“对如何手动配置底层组件一无所知或所知甚少”；“新用户”→“新接触 BSD 防火墙的用户”；Unbound 递归默认启用表述、内部网络“没有 NAT 规则”、“镜像服务器上不存放软件包文件”三处语义修正
  - `this-month-in-freebsd`：“演讲录像”→“演讲录音”（链接为 .ogg 音频）；unmap 句“删除文件释放的空间应当归还”→“删除文件所占用的空间应当释放”；clean-room 两处“从头实现”→“净室实现”
  - `book-review`：书名副标题 SSL-TLS→SSL/TLS（正文 4 处与 SUMMARY 同步），首次出现补英文原名 *Bulletproof SSL and TLS*
  - 其余 6 篇（conference-report、events-calendar、foundation-letter、no-more-printfs-digging-into-the-kernel-with-dtrace、ports-report、svn-update）核对数字、日期、链接、版本号无问题；DTrace 篇 `self->addr` 与示例中 `self->argv` 不一致属英文原文自身笔误，按禁止篡改代码块保留原样
  - 待办：`video-drivers` 英文原版有两幅架构图（图形栈层次图、Gallium 架构图），中文缺图；该期仅有 flipbook 链接（403）且 en 归档无 PDF，无法离线取图，待取得上游 PDF 后补入
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2024-0910 期 3 篇）
  - `september-october-2024-events-calendar`：品牌名 SCALE→SCaLE（三处），Southern California Linux Expo 统一为“南加州 Linux 博览会”。
  - `september-october-2024-we-get-letters`：《FreeBSD Developers Handbook》改“可免费获取”，补回 “Penultimately Blessed” 的双关，作者简介加粗并补书名号。
  - `embedded-freebsd-digression-into-bhyve`：VMWare→VMware（四处）、RedHat→Red Hat，修正“天赋神权”为《文明：权力的召唤》，恢复被误删的 24.6.5 节链接，修约翰斯·霍普金斯大学译名与 “last 20 years”。
  - `foundation-letter-3` 逐句核对无问题；markdownlint 0 问题。

- 2026.12.20（全库一致性清理：Port 术语 + 万能动词/介词框架）
  - Port 术语：`Ports 维护者` 统一为 `Port 维护者`（2017-1112、2019-0910、2020-0708 两处、2020-1112、2021-0708）；`Bacula Port 的维护者` 改为 `Bacula 的 Port 维护者`，`drm-kmod Port` 改为 `Port drm-kmod`，`security/nist-kat Port` 改为 `Port security/nist-kat`。
  - 万能动词：2022-0506/bell-private-cloud、2026-010203/consolations-for-kernel-hackers、2023-0506/davis-cambridge、2022-1112/reuschling-icinga 共 15 处“进行 + 抽象名词”改为具体动词。
  - 介词框架：2020-0708/building-and-running、2020-0708/warner-losh、2016-0708/foundation-spotlight 删去多余“由于”“关于”。
  - 全库扫描：无远程图片、无缺失本地图片、代码块无弯引号、SUMMARY 705 条标题与 H1 全部一致。
  - markdownlint 0 问题。

- 2026.12.20（补遗复核：2016-0102 期 9 篇）
  - `the-dos-and-donts-of-file-system-benchmarking`：LSM 的 compaction 由“压缩”改为“压实”（大压实、小压实、段压实），避免与 compression（压缩）混淆
  - `this-month-in-freebsd`：ZFS 优势中的 resiliency 由“容错性”改为“弹性”（resiliency 不等于 fault tolerance）
  - `using-fuzzy-testing-to-build-industrial-strength-systems`：“未映射未对齐”补顿号；作者邮箱去掉反引号
  - `letter-from-the-foundation`：“基石文章”改为“奠基性文章”
  - `events-calendar`：Hackathon 小节标题与正文统一为“黑客马拉松”，删去“第二届年度”中冗余的“年度”
  - 其余 4 篇（book-review-freebsd-device-drivers、building-distributed-applications-with-apache-zookeeper、ports-report、svn-update）核对数字、修订号、配置项、命令与英文源一致
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2024-0708 期 9 篇）
  - `july-august-2024-letter-from-the-foundation`：末句改为“深感荣幸与振奋”，Time Machine 统一为“时间机器”，署名补书名号。
  - `conference-report-bsdcan-2024`：修正 Alex Pshenichkin 拼写、Determinator 括号、会后提问与“明年再来”，作者简介补加粗。
  - `protecting-data-with-zfs-native-encryption`：合并被折行的 zfs create 命令，修“作为对比”重复、dd 输出句、unload-key 句与书名为《FreeBSD Mastery: Advanced ZFS》。
  - `july-august-2024-we-get-letters`：calculator 译为“计算员”、glamour 译为“魅惑”、灰烬句与作者简介加粗。
  - `july-august-2024-events-calendar`：三处“荣任”改为“很荣幸”，“推荐”改“担保”，LAN/WAN 与成功案例表述。
  - `introduction-to-tcp-large-receive-offload`：修正 stretch acknowledgment、排队与时间戳句、旧压缩方案句、quiesced 与作者简介语法。
  - `embedded-freebsd-rolling-your-own-images`：卷→期专栏、Ports 树、buildkernel 续行、sysinstall→sysutils、rc.conf DHCP 句、mkdir -p msdos/EFI/BOOT、全角括号。
  - `nvme-over-fabrics-in-freebsd-2`：块存储、Fibre Channel/RoCE 拼写、capsule completion 译为“完成项”、NQN 与 quiesced 句、恢复 ctl(4)/ctladm(8) 链接。
  - `freebsd-iscsi-primer`：SAN 供应商句、volblocksize“以降”、LUN 块大小句、完全限定域名、iscsictl L 选项与结尾段；删除代码块行尾空格。
  - markdownlint 0 问题。

- 2026.12.20（补遗复核：2016-0304 期 11 篇）
  - `a-brief-history-of-the-bsd-fast-filesystem`：补回英文原版「更多信息」段（mckusick.com/history）与「参考资料」[1]–[33] 全部文献（PDF 有 33 条，中文原缺，正文引用编号因此悬空）
  - `cheri-building-a-foundation-for-secure-trusted-computing-bases`：从 PDF 渲染并离线 256 位能力布局图（png/2016-0304/cheri-building-a-foundation-for-secure-trusted-computing-bases-01.png），正文“当前布局为：…”改为“如下图所示”并补 S 位与 1 位 tag；补回「参考资料」9 条与 DARPA 公开发布声明；修“进程范围内存能力”→“进程范围内的内存能力”、`packet` 指针→数据包指针、“我们发现的通用问题已合并”主语错位、“不写代码时”→“不摆弄计算机时”；首次出现补“能力（capability）”
  - `teaching-operating-systems-with-freebsd-through-tracing-analysis-experimentation`：图 1–3 图注按英文补全（USB 供电与通信、探针效应、“动态链接、多线程、jemalloc”列举）；“实验课开头有 30 分钟”删去原文没有的“开头”
  - `this-month-in-freebsd`：修正“是互联网上最大的流量来源”的主语（应为 Netflix OpenConnect CDN）；两处 upstream 作动词改为“回馈上游”“提交到上游”
  - `letter-from-the-foundation`：补译开头漏译的两句（40 年来操作系统课程变化不大）；文章名改为与 SUMMARY 一致的《用 FreeBSD 教授操作系统：跟踪、分析与实验》；删去正文前重复的“代表 FreeBSD 期刊编辑委员会”
  - `book-review-the-algorithm-design-manual`：昵称补注英文原名（The Hitchhiker's Guide to Algorithms）
  - 其余 5 篇（conference-report、events-calendar、meeting-report、ports-report、svn-update）核对数字、修订号、日期、链接无问题；`aio_read(2)` 英文原作 aio_read(4)，按 FreeBSD 实际手册页保留 (2)
  - markdownlint 0 问题

- 2026.12.20（补遗复核：2023-0102 期 9 篇 + 2024-0708 samba 篇）
  - `2023-0102` 全 9 篇再次逐段校对：munro-zfs 修正 physiological logging 的“简称”误译与 ZFS 记录混杂表述、pg_basebackup 静默启用、范围锁范围；angel-virtuallab 改“充当角色的欧化”“进行有趣的工作”等；dickison-desktop 修“桌面体验的影响”与 daily driver、operating system internals 等译法；goodkin-conference-report 修 bio 主语（基金会迎来第 15 年→她在基金会迎来第 15 年）、career fair 与“背后支持”；jones-wip 修 wish list、benchmark 结论与 github→GitHub；janfeb-letters 修“算不错吧”语气反转、live with 与 accidentally-on-purpose；janfeb-foundation-letter 改“来信→欢迎信”、FOSDEM 重复“刚”；janfeb-events-calendar 改 onramp 句；gurkowski-zfs-guide 改设备名识别句。
  - `2024-0708/samba-based-time-machine-backups` 完成三审三校（该期最后一篇）：修正“IT 弹性”为“韧性”、灾难“不期而至”误译、mount 说明与 %U 占位符句、Avahi 狐猴笑话误加书名号、tier 表述、fire-and-forget 误译“一键备份”；裸命令 chmod/chown/adduser 去反引号；表头图 alt 改为“实用 Port”。
  - 至此账本全部条目为“已完成”，markdownlint 0 问题。

- 2026.12.20（补遗复核：2016-0506 期 9 篇）
  - `freebsd-on-cavium-thunderx-system-on-a-chip`：补译整段漏译——ITS「最基本的配置」三项（私有表、命令队列含 GITS_CWRITER、LPI 配置表与挂起表）及「中断映射按设备、按重分发器创建」一段（含 ThunderX 的 Node:ECAM.number、内外 PCIe 单元 ID 差异、CPU 亲和性匹配）；移植阶段列表被合并成 5 项，按英文拆回 6 项（`locore.S` 单列）
  - `bhyve-ata-emulation`：修正两处施事颠倒——PCI ATA 适配器是为 ATA 旧版驱动仿真控制器硬件（原译说成仿真驱动）；传输完成中断由仿真器触发、客户机驱动清除 Start/Stop Bus Master 位（原译说成驱动触发中断）
  - `svn-update`：`the Internet` 误译为“物联网”，改为“互联网”；“If that wasn't enough support for Haswell” 误作条件句，改为“在 Haswell 支持之外”
  - `armv8-enabled-as-tier-1-architecture`：补回英文原版的「链接／参考链接」区块（Cavium ThunderX 主页、FreeBSD 基金会项目、ARM Cortex-A 系列主页、ARMv8 架构参考手册、Semihalf 主页；PDF 无超链接注解，按原文标题保留）
  - 其余 5 篇（building-community-around-the-google-summer-of-code、conference-report、events-calendar、letter-from-the-foundation、this-month-in-freebsd）逐段对照英文源无问题
  - 术语统一收尾：2017-0304 的 letter-from-the-foundation（2 处）与 svn-update（5 处）“可复现构建”一并统一为“可重现构建”，全库术语一致
  - markdownlint 0 问题

- 2017-0304 期 4 篇补完三审三校（全期 11 篇完成）：conference-report 修正原文链接标题 FOSEDM→FOSDEM，修复 Olimex 博文链接缺失连字符（联网核验标题与内容一致），纠正“与 Sevan Janiyan 面对面接受指导”的方向错误（应为 Benedict 指导 Sevan），补正董事会会议议程与峰会聚餐两句的漏译与错译，删除“关于……问题”“最后一日”等生硬表达；new-faces-of-freebsd 修正 “quick thing” 误译为“快事”、补回 “so-called” 自谦语气，重写 HPC 影响范围一句，“庞大的 Ports”改为“Ports 树”、《手册》补为《FreeBSD 手册》，删去“作为一个非常初级的成员”等欧化结构；svn-update 将 src.conf(5) 的 knob 由“旋钮”改为“选项”，删去重复“已”与“之一”；yes-cfengine-can-manage-that 系统改写欧化句（“作出 promise”“作为 Promise 理论的一部分”“由于这种力量”“在……语境下”等），修正 “2 dozen hosts” 直译“两打主机”为“二十来台主机”、foot-shooting 隐喻、tier 2 译为“二级平台”，CFEngine Champions 保留英文，补正 -policy-server 参数名与 <www.cfengine.com> 链接。

- 2017-1112 期 9 篇全部完成三审三校：monitoring-zfs 补全原文缺失的 10 段命令输出（zpool status、smartctl、zpool iostat、top -m io、zfs-stats、zfs-mon、gstat、DTrace 一行命令），从 PDF 提取嵌入截图为 png/2017-1112/monitoring-zfs-01..10.png；monitoring-and-trending-with-prometheus 补 6 张界面截图（png/2017-1112/monitoring-and-trending-with-prometheus-01..06.png）并修正作者名 ED SCHOUTEN；conference-report 修正人名 Lucas→Michael、补全董事会会议与聚餐等漏译，统一作者行格式；svn-update 修正 3 个小节标题、attach→挂接；new-faces-of-freebsd 修 PC 初学者、CAM 接管、Port 维护者等欧化表述；stddev-it-didnt-happen 补测试计划一行、双峰分布→分叉；what-is-icinga 统一 FreeBSD Port/软件包、工单模板；events-calendar 删除重复 "第 16 届" 中的 "年度"。

- 2026.12.20（补遗复核：2016-0708 期 11 篇 + 术语统一）
  - `scaleengine-and-freebsd`：作者行误写为 **ScaleEngine**，按英文署名 “By Allan Jude” 改为 **Allan Jude**
  - `new-faces-of-freebsd`：删去“我不会说自己已经形成了什么强项”中冗余的“已经”
  - 术语统一（经用户批准）：`hackathon` 全库统一为“黑客马拉松”，改 2016-0708 的 events-calendar（1 处）、foundation-spotlight（2 处）、getting-the-job-done（2 处）与 2018-0708/events-calendar（1 处）；`reproducible builds` 统一为“可重现构建”，改 2016-0304/conference-report（1 处）；两条术语已补入 AGENTS.md 术语表
  - 其余 9 篇（amateur-radio-and-freebsd、conference-report、events-calendar、foundation-spotlight、freebsd-and-rtems-unix-in-a-real-time-operating-system、getting-the-job-done、letter-from-the-foundation、svn-update、zfs-tuning-and-freebsd）逐段对照英文与 PDF 源无问题
  - 待办（已解决）：2017-0304 的 letter-from-the-foundation、svn-update 尚有“可复现构建”，并行会话提交该期后已统一为“可重现构建”（见 2026.12.20 2016-0506 条目）
  - markdownlint 0 问题

- 2026.12.19（补遗复核：2016-1112 期 swift-language 与 its-better-to-rust 代码块保真）
  - `swift-language`：REPL 错误输出缺漏 3 处错误指示行（`message3` 块的 `~~~~~~~~^`、常量错误块的 `^~~`、`binary operator` 块的第二个 `let result = four + five` 与 `^`），已补齐；`message2 += ", World!"`、`message3 += ", World!"` 两处与英文源不一致的空格改为无空格；首行与常量行的注释被并入代码行（`var message`、`let message3`），按英文拆为两行；`if foo = bar` 块补回 `~~~ ^ ~~~`
  - `its-better-to-rust-than-wear-out`：`extern crate libc;` 后的省略号由 `…` 改为 `...`（与英文一致）；C 原型块 `{` `}` 间补回 `....` 占位行；`fn main()` 中 `let dtrace_version = 3;` 与 `let flags = 0;` 顺序与英文相反，已调换；借用检查器错误信息中的 `v` 英文源用反引号包裹，改为双反引号 `` `` error: use of moved value: `v` `` ``；"again (see following page)" 补译"（见下页）"
  - 其余 10 篇（book-review、conference-report、eurobsdcon-behind-the-scenes、events-calendar、letter-from-the-foundation、new-faces-of-freebsd、starting-a-bsd-user-group、svn-update、teach-bsd、the-lld-linker-in-freebsd）逐段对照英文与 PDF 源无问题
  - 说明：`book-review` 英文 PDF 的 ISBN-13 作 978-020185953（仅 12 位，疑漏印一位），中文保留正确的 978-0201835953，未据错误英文改动
  - markdownlint 0 问题

- 2026.12.19（补遗复核：2016-0910 期 4 篇 + 2014-0910 ports-report）
  - `improving-high-bandwidth-tls-in-the-freebsd-kernel`：图 1、4、7 的 OpenSSL 图注补回英文原题中的“用户空间”（原文 user space OpenSSL），图 1 删去英文原题没有的“（基线）”；首段“TLS 加密对…上…的开销”双层介词拗口，改为“在…上进行高带宽视频服务时的开销”；iovec 一句“初始设置阶段填充，每个页面为 I/O 设置时填充”重复“填充”，合并为“初始设置阶段、每个页面为 I/O 进行设置时填充”
  - `geli-and-zfs-improvements`：启动环境列表表头声明 NAME/USED/AVAIL/REFER/MOUNTPOINT 五列，数据行漏写 MOUNTPOINT 的 `/`，按英文原表补齐 11 行；AsiaBSDCon 论文链接由反引号包裹改为 `<...>`（三次核验均 200）
  - `book-review`：作者简介书名《FreeBSD 设备驱动程序开发》属增译，按英文原题与仓库书名惯例改为《FreeBSD Device Drivers》
  - `running-freebsd-azure`：删去英文原版没有的“## 起点”小节标题（该段在原文仍属“How It Began”）
  - `new-faces-of-freebsd`：“我不会说我已经形成了什么明显的专长”删去冗余“已经”，改为“我不会说自己形成了什么明显的专长”
  - `2014-0910/ports-report`：4 处 PDF 提取残留的裸方括号 URL（`[http://…]`）改为合法 `<...>` 链接；其中 blogs.freebsdish.org（全站 404）与 youtu.be（本机网络不可达）两个 URL 按原文保留未改
  - markdownlint 0 问题

- 2026.12.19（三审三校：2016-1112 期 12 篇，全期完成）
  - `swift-language`：补译遗漏的 `let result = four + six` 示例；两处 error 输出前补回缺失的右花括号，与英文原版 REPL 会话一致
  - `svn-update`、`teach-bsd`：作者行由正文式 `**作者：…**` 改为仓库标准列表式`- 作者：**…**`；`teach-bsd` 两位作者按仓库惯例分别加粗
  - `its-better-to-rust-than-wear-out`：补上缺失的 `- 作者：**Graeme Jenkinson**` 行
  - 其余 8 篇（book-review、conference-report、eurobsdcon-behind-the-scenes、events-calendar、letter-from-the-foundation、new-faces-of-freebsd、starting-a-bsd-user-group、the-lld-linker-in-freebsd）逐句对照英文原版，无问题
  - 图片 4 张全部为本地引用且存在；markdownlint 0 问题

- 2026.12.19（三审三校：2016-0910 期 10 篇，全期完成）
  - `improving-high-bandwidth-tls-in-the-freebsd-kernel`：修复表 I——原表仅有 3 列且只剩 Rev H 一列数据，按英文原表与各图说明重建 Rev F/Rev H/Rev N 三组 cpu%/带宽数据；补译遗漏的“参考资料”一节（[1]–[7]），并经联网核实修正 [4] 论文链接为`asiabsd_2015_tls.pdf`
  - `svn-update`：7 个小节标题原用合并目标修订号（如 r302901），与英文原版采用的源修订号（如 r297187）不符，逐条改正；正文行改为仅保留链接，与仓库既有 svn 专栏排版一致
  - 其余 8 篇（book-review、freebsd-toolchain、geli-and-zfs-improvements、letter-from-the-foundation、new-faces-of-freebsd、running-freebsd-azure、tcp-improvements-in-freebsd、welcome-to-freebsd-11）逐句对照英文原版，无问题
  - 图片 9 张全部为本地引用且存在；markdownlint 0 问题

- 2026.12.19（三审三校：2016-0708 期 11 篇，全期完成）
  - `conference-report`：作者简介 `iX Systems` → `iXsystems`（公司官方拼写，与仓库主流写法 39 处一致）
  - `letter-from-the-foundation`：副标题“暑期阅读”由独立正文行改为二级标题，与 2015-1112 等同栏目信件一致
  - 其余 9 篇（amateur-radio-and-freebsd、events-calendar、foundation-spotlight、freebsd-and-rtems-unix-in-a-real-time-operating-system、getting-the-job-done、new-faces-of-freebsd、scaleengine-and-freebsd、svn-update、zfs-tuning-and-freebsd）逐句对照英文原版，无问题
  - markdownlint 0 问题

- 2026.12.19（三审三校：2016-0506 期 9 篇，全期完成）
  - `events-calendar`：BSDCan、SouthEast LinuxFest 两处“第 N 届年度”改为“第 N 届年会”，消除“届/年度”叠用冗余
  - `armv8-enabled-as-tier-1-architecture`：ThunderX 工作负载优化 SOC 改为 SoC（与下文“双核和四核 SoC”及英文 SoC 缩写一致）
  - 其余 7 篇（bhyve-ata-emulation、building-community-around-the-google-summer-of-code、freebsd-on-cavium-thunderx-system-on-a-chip、letter-from-the-foundation、svn-update、this-month-in-freebsd）逐句对照英文原版，无问题
  - markdownlint 0 问题

- 2026.12.19（三审三校：2016-0102 期 9 篇，全期完成）
  - `letter-from-the-foundation`：删去正文前重复的“代表 FreeBSD 期刊编辑委员会”一行
  - `this-month-in-freebsd`：`sysutil/beadm` → `sysutils/beadm`、`sysutil/zxfer` →
    `sysutils/zxfer`（上游原文笔误，Ports 分类实为 sysutils，与仓库既有写法一致）；
    `PCBSD` → `PC-BSD`（2 处）、`IllumOS` → `illumos`（仓库主流写法）
  - 其余 7 篇（book-review-freebsd-device-drivers、building-distributed-applications-with-apache-zookeeper、
    events-calendar、ports-report、svn-update、the-dos-and-donts-of-file-system-benchmarking、
    using-fuzzy-testing-to-build-industrial-strength-systems）复核无问题
  - markdownlint 0 问题

- 2026.12.19（三审三校：2015-1112 期 9 篇，全期完成）
  - `conference-report`：删文末 PDF 残留 `•`
  - `growing-freebsd-contributors-with-the-doc-lounge-concept`：删文末 `•`
  - `spotlight-on-the-foundation-gratitude`：删文末 `•`
  - `the-bsd-router-project`：删文末 `•`
  - 其余 5 篇（letter-from-the-foundation、migrating-jail-management-from-warden-to-iocage、
    ports-report、this-month-in-freebsd、using-vagrant-to-test-on-freebsd）复核无问题
  - markdownlint 0 问题

- 2026.12.19（三审三校：2015-0708 期主会话续完，全期 11 篇完成）
  - `foundation-letter`：逐句核对无问题
  - `book-review`：删文末 PDF 残留 `•`
  - `conference-report`：删文末 PDF 残留 `•`
  - `events-calendar`：OpenZFS 开发者峰会 URL 修正
    `OpenZFS_Developer_Summit_2015` → `OpenZFS_Developer_Summit_2Q15`（与原文一致）
  - `freebsd-the-isilon-experience`：逐句核对，删文末 PDF 残留 `•`
  - `groupon-s-deal-on-freebsd`：逐句核对无问题
  - 其余 5 篇（inside-the-freebsd-foundation、ports-report、reflections-on-freebsd-org-packages、
    svn-update、this-month-in-freebsd）由子代理完成并已提交
  - markdownlint 0 问题

- 2026.12.19（三审三校：2015-0708 / 2015-1112 / 2016-0102 部分完成）
  - 三个子代理各审校一部分文章（2015-0708 已改 5 篇、2015-1112 已改 1 篇、2016-0102 已改 1 篇），
    代理反复 600s 无进展中断，已停止并改由主会话串行续做；本批已改文件 lint 0 问题、diff 抽查合理
  - 剩余未审文章由主会话按三轮 + 复查逐篇完成

- 2026.12.19（三审三校：2017-0304 期，6 篇完成，4 篇待续）
  - `puppet-on-freebsd`（子代理）：补译「受支持的」软件包提供者；`pick up an entire directory` 的「捡起」改为「收集」
  - `saltstack-on-freebsd`（子代理）：裸命令 `salt-key`、`hostname` 去反引号，符合「裸命令不加反引号」规范
  - `vagrant`（子代理）：`/dev/nmdm0B` 由反引号改为路径加粗，`cu -l` 保留行内代码
  - `letter-from-the-foundation`：删除期号主题横条「配置管理——从这里开始！」（版式元素，与其他各期来信一致）
  - `the-configuration-management-pipe-dream`：作者网址补 `https://`
  - `book-review`、`events-calendar`：ISBN/定价/页数（1,152）、五条会议链接核对一致
  - `conference-report`、`new-faces-of-freebsd`、`svn-update`、`yes-cfengine-can-manage-that`：结构扫描无问题，逐段复核留待后续
  - 终检：本期 markdownlint 0 问题

- 2026.12.19（三审三校：2015-0910 期 11 篇，子代理完成）
  - `book-review`：删作者介绍“一名”（规则 2）
  - `cloudabi`：多处理化（确保/再也无法访问…便、指示内核、去“在……中”与被动、删“已/则”、获知、Nuxi 公司定位）
  - `freebsd-virtualization-options`：补“那样/且/就”、去“在……中”、OpenZFS 优势句、路径加粗
  - `improving-memguard-support-for-uma-on-uma`：去“某一/之中/由于”、表格居中、6 图齐全
  - `this-month-in-freebsd`：Porter's Handbook 弯引号改直引号、补“许可协议”等
  - `zfs-and-boot-environments`：数据集中 zroot/var/mysql、zroot/var/www 路径加粗
  - 其余 5 篇复核无问题；markdownlint 0 问题

- 2026.12.19（三审三校：2016-0304 期 11 篇，子代理完成）
  - `a-brief-history-of-the-bsd-fast-filesystem`：大量欧化汉语（由于/一个/抽象主词/长定语/及/们/之一/在……中/重复/被动/复杂度）
  - `meeting-report`：URL 修正 `.www.gandi.net` → `www.gandi.net`
  - `svn-update`：解决+来源搭配不当
  - `this-month-in-freebsd`：`aio_read(4)` → `aio_read(2)`（系统调用）、去“在……中”
  - 其余 7 篇复核无问题；markdownlint 0 问题

- 2026.12.19（三审三校：2017-1112 期，2 篇完成，7 篇待续）
  - `foundation-letter`：删除版式标题「## 来自董事会的祝福」（与 H1 重复的 PDF 排版元素，同 2018-0304 处理）
  - `events-calendar`：FOSDEM 2018、AsiaBSDCon 2018、SCALE 16x 三条链接与原文一致
  - 其余 7 篇（`conference-report`、`monitoring-and-trending-with-prometheus`、`monitoring-zfs`、`new-faces-of-freebsd`、`stddev-it-didnt-happen`、`svn-update`、`what-is-icinga`）已完成结构扫描（无软换行、`•` 残留、`man 页面`；`框 1`–`框 16` 为代码块编号标签，格式一致），逐段内容复核留待后续补做
  - 终检：本期 markdownlint 0 问题

- 2026.12.19（三审三校：2018-0102 期 8 篇）
  - `tapes-not-dead`：磁带机能力表六列原为左对齐，按表头显示宽度重算分隔行为全表居中（`:----:`、`:------:`），其余数据（TS1155/TS1150/LTO-8/LTO-7/T10000D 容量与速度）与原文一致
  - `a-review-of-storage-multipathing`：核对 MC/S、ALUA 四种状态（Unavailable/Standby/Active-Non-optimized/Active-Optimized/Transitioning）、GEOM MULTIPATH 元数据策略、TrueNAS 双控制器 CTL 代理叙述，无问题
  - `tracing-ifconfig-commands-from-userspace-to-device-driver`：核对 `lib80211(3)`→`ioctl(2)`→`net80211(4)`→`taskqueue(9)` 路径、`SOCK_DGRAM`、FreeBSD 12.0-CURRENT 表述，无问题
  - `svn-update`：14 个条目均为 `##` 小标题 + changeset 链接，`BIO_ORDERED`、`newfs msdos` 等标识符格式正确，无问题
  - `letter-from-the-foundation`、`book-review`、`conference-reports`、`events-calendar`：逐段核对无问题（书评 ISBN/定价/页数、四条会议链接与原文一致）
  - 终检：本期 markdownlint 0 问题

- 2026.12.19（2018-0304 补做：三篇长文逐段复核，全期完成）
  - `freebsd-laptop-shootout`：逐段核对 Laptops Wiki 各列含义、四款机型配置（XPS 13 的 128G/256G/512G/1T、Galago Pro 32G/QuadHD、T470 与 X270 的 16G/32G）、续航（8–10 h、4 h、14–18 h、12 h）、`scfb`/`vesa`/`drm-next` 与挂起恢复叙述，均与原文一致；修 1 处——代码块 `vfs.zfs.arc_max=4026259968` 末尾混入英文句号（PDF 排版残留），会导致配置值不可直接使用
  - `pain-and-suffering-on-the-road-to-resume`：核对 APM/ACPI 演进、S0–S5 状态表、`hw.acpi.*` 九个节点默认值、X220 实测值、`shutdown -p`/`halt -p`/`acpiconf -s`、`device_suspend`/`device_resume` 职责、FreeBSD 5.0（i386）与 8.0（amd64）时间点、`i915kms.ko` 规避方法，均一致；仅删除文末 `•`
  - `zfs-2018-and-onward`：核对各项目季度（2018Q1–Q4、2019Q1）、RAID-Z2 由 6 盘扩至 7 盘、Zstandard 19 级压缩、`freebsd-boot`/`whole_disk`/`zfsd` 叙述、2010 分道与 2013 成立、50% 代码重写，均一致；仅删除文末 `•`
  - 至此 2018-0304 全期 9 篇完成
  - 终检：本期 markdownlint 0 问题

- 2026.12.19（三审三校：2018-0304 期，6 篇完成 + 3 篇结构修复）
  - `illuminating-the-desktop-paradigm`：`appliance` 误译「专机」（私人飞机）共 3 处改为「专用设备」；`既可选项`→`都是可选项`；`XFCE`→`Xfce`；`其它`→`其他`
  - `foundation-letter`：删除与 H1 重复的 PDF 版式标题「来自董事会的信」
  - `book-review`：删除文末 `•`
  - `conference-report`：删除文末 `•`；5000/651/690/57/33/42/11 等会议数据核对一致
  - `svn-update`：`1200058`、60k/80k/430k/115KB、50–100KB 等数据核对一致，无改动
  - `events-calendar`：四条会议链接与原文一致，无改动
  - `freebsd-laptop-shootout`、`pain-and-suffering-on-the-road-to-resume`、`zfs-2018-and-onward`：删除文末 `•`（PDF 转换残留），逐段内容复核留待后续补做
  - 终检：本期 markdownlint 0 问题

- 2026.12.19（三审三校：2018-0506 期 9 篇）
  - `capsicum-just-apply-me`：3 处 `man 页面`→`手册页`；`proctl(2)`（原文漏字）→ **procctl(2)**；`nv(9)` 引用格式统一
  - `new-faces-of-freebsd`：`man 页面`→`手册页`；`Dr Dobb’s Journal` 弯撇号改直撇号并补句点；`内核比特`→`内核相关代码`；`工作进度集合`→`我手头还有两百多个 Port 在开发中`
  - `svn-update`：`amd riscv`（原文漏字）→ `amd64、riscv`；标题 `后读/预读`→`后读与预读`
  - `events-calendar`：`usemix.org`（原文拼写错误，域名无法解析）改为 `usenix.org`，三次联网核验均 200
  - `foundation-letter`：2 处（「不是通常的基金会更新」重写、「是其长寿和增长的原因」改「正因…才得以长存并不断壮大」）
  - `best-security-practices`：修复一处三「但」连用的病句；作者网址补 `https://`
  - `choosing-freebsd-as-a-production-environment`：正文裸露的 `\< something \>` 改为行内代码 `A stop job is running for <something>`
  - `protect-your-secrets-with-yubikey`：型号对比表首列左对齐改为全表居中（compact + aligned_delimiter 按 CJK 显示宽度对齐）
  - `conference-report`：逐段核对无问题
  - 记录（未改动，上游原文自身不一致）：`choosing-freebsd` 文中人名一处作 `Ahmed Uways Zulkurnain`、两处作 `Ahmad Uways Zulkurnain`；`capsicum` 文中 `sysctl capmode_coredump` 实际应为 `kern.capmode_coredump`
  - 过程说明：本段曾按用户批准并行派出 4 个子代理，四者均在 15 分钟无进展后被判定卡死并停止，改由主会话串行完成
  - 终检：本期 markdownlint 0 问题

- 2026.12.18（2015-0506 逐篇三轮第 22 段，3 篇，全期完成）
  - `measure-twice-code-once`：正文 6 处（PTP 依 GB/T 25931—2010 改“精确时间协议”；
    “其次”→“首先”；“配以…经验实例”→“辅以…实践实例”；“32ns”→“32 纳秒”；
    “该测什么”→“该测量什么”）；补入原文表 1-7（此前正文引用却缺失，数据取自
    archive.org 全文 OCR，表 3 标准差按原文保留 11595）
  - `go-based-content-filtering-software-on-freebsd`：补入漏译的两句图注说明
    （图 1/图 2 内存使用）；“撰写过关于 Bacula 的文章”→“介绍 Bacula 的文章”；
    代码块前补空行修 MD031
  - `how-to-install-bacula-on-freebsd-and-get-your-first-backup-running`：修复 3 处
    PDF 空格丢失（`bacula-dir -u bacula -g bacula -v -c`、`bsmtp -h localhost -f`、
    initdb 输出的 `postgres -D`/`pg_ctl -D`/`--auth-local`）；3 处“关于”精简
  - 至此 2015-0506 全期 12 篇逐篇三轮 + 复查完成
  - 终检：markdownlint 0 问题

- 2026.12.18（2018-0708 补做：`hadoop-of-freebsd-with-zfs`、`pnfs` 逐段内容复核）
  - `hadoop-of-freebsd-with-zfs`：逐段核对 playbook 变量、`recordsize 1M`、`lz4`、`128MB` HDFS 记录、`fs.defaultFS hdfs://…:9000`、`io.file.buffer.size 131072`、`{{master}}:8025/8030/8050`、`8088/50070/50070` 等参数与原文一致；补 1 处（Puppet/Chef/SaltStack 品牌大小写）
  - `pnfs`：逐段核对 `soft,retrans=2` 例外说明、`vfs.nfsd.default_flexfile`、`vfs.nfsd.pnfsstrictatime`、`vfs.nfsd.flexlinuxhack`、`-maproot=root`、`186`/`274`/`586` 字节示例、`pnfsdskill`/`pnfsdscopymr` 流程一致；补 4 处（`nfsuserd`、`pnfsdsfile` 反引号，`Flexible File` 大小写，文末补注）
  - **发现两处上游原文自身的不一致，未擅自更改，待用户裁定**：① `hadoop` 文中 "yarn-site.xml Template" 下的内容实为 `dfs.*`（属 hdfs-site），"hdfs-site.xml Template" 下为 `mapreduce.job.tracker`（属 mapred-site），疑似 PDF 排版错位或原文笔误；② 两处 `hadoop jar` 示例路径一为 `/usr/local/hadoop2.9.0/…`，另一为 `/usr/local/hadoop-2.9.0/…`，与全文 `hdp_destdir` 定义不一致

- 2026.12.18（三审三校：2015-0506 期第 20-21 段，9 篇）
  - `foundation-letter`：3 处（「不在读博客」→「没在读博客」；删「一名…经历」滥用；
    「入职谷歌」补「这段经历」使主语完整）
  - `book-review`：3 处（「现代化」→「现代的」；「避免挫败」→「避免挫败感」；
    「PF 是一个很好的基础」→「PF 是很好的基础」，去抽象名词前的「一个」）
  - `conference-report`：3 处（「30 块麦乐鸡块」→「麦乐鸡」；「爆炸的午餐盒」→
    「便当盒」与同文「便当」一致；「他们的活动数量」→「他们参与的活动数量」；
    删「一个…迷宫」中的「一个」）
  - `events-calendar`：1 处（「参与一场关于开源益处的座谈」→「小组讨论」，
    对应英文 panel）
  - `svn-update`：修复代码块 6 处损坏（`xz-T`→`xz -T`、`ls-al`→`ls -al`，
    与原文 `xz -T 1 -k` 等一致）；`ls` 输出权限串 `-rw-r-r-`→`-rw-r--r--`；
    `misc/compat4x` 由反引号改加粗（路径规则）；表述 3 处（「sysctl(8) 变量」语序、
    「额外测试 xz 的 -e 标志」、「约从 2007 年起」）
  - `this-month-in-freebsd`：4 处（GSoC 缩写重复 3 处统一为 GSoC；
    ATF 全称误译「Automatic」→「Automated」；「资源量也很可观」→「也谈不上可观」，
    修正语义反转：英文「Not to say that … would be significant」表示资源并非难点；
    删「一名…起步」滥用）
  - `freebsd-foundation-updates`：2 处（「USENIX FAST ’15」弯撇号→直撇号；
    「panel」→「小组讨论」）
  - `ports-report`、`freebsd-project-grant-proposal-submission`：逐句复核无问题
  - 终检：markdownlint 0 问题

- 2026.12.18（三审三校：2018-0708 期 9 篇）
  - `freebsd-and-nvm-express`：PDF 转换损伤最重的一篇，合并 14 处硬断行、`•` 项目符号改为列表、补 `### nvme_request 与 nvme_tracker` 子标题；标识符加反引号（`nvme_register_consumer()`、`nvme_sim`、`BIO_READ/WRITE/DELETE`、`struct nvme_command`、`nvme_qpair_process_completions()` 等）；脚注改上标 ¹²³⁴⁵；`%sudo` 补空格、去多余缩进与文末 `•`
  - `svn-update`：12 个条目原为纯文本段落，统一改为 `##` 小标题并把 changeset 链接移到下一行（与其余各期一致）；修 5 处（hpts「推进数据包」→「安排发送节奏」、`down-clocked` 误译「下时钟核心」→「已降频的核心」、DSs 镜像级别表述、unix 套接字争用句、`cron` 间隔句）；补 `kern.cp_time`、`snd_una`、`snd_max`、`aflags`、`SO_REUSEPORT_LB` 反引号
  - `freebsd-in-scientific-computing`：6 个小标题退化为普通段落，恢复为 `##`；`Redhat` 统一 `Red Hat`；修 3 处（「轮换门」→「旋转门」、文末 `•`、Blob 句）
  - `high-performance-computing-freebsd`：修 7 处（双层「因此」、「完整、连续的集成」→「持续集成」、「HPC 景观」→「格局」、OpenCL 句、`libomp` 审查句、结尾句、文末 `•`）
  - `we-get-letters`：3 处 `man 页面`→`手册页`；bio 书名补书名号
  - `events-calendar`：`USENIX Security ‘18` 弯引号改直撇号
  - `letter-from-the-foundation`：逐段核对无问题
  - `hadoop-of-freebsd-with-zfs`、`pnfs`：完成 PDF 结构修复（`pnfs` 17 处 `•` 改列表、DS/MDS 主机名并入条目、`nfsdontlist`/`nfsrv_recalllist` 加反引号；`hadoop` 配置管理工具名统一 Puppet/Chef/SaltStack），内容逐段复核留待后续补做
  - 终检：本期 markdownlint 0 问题

- 2026.12.18（2015-0304 逐篇三轮第 19 段，1 篇，全期完成）
  - `build-a-port`：三轮逐句复核无问题（Ports 树结构、示例 1-9、依赖变量、portlint/poudriere 测试流程与作者简介均与原文一致）；修复 PDF 提取损坏的 shar 命令（缺闭合反引号、`` ` `` 与 `>` 粘连），恢复为 ``shar `find sash` > sash.shar``
  - 至此 2015-0304 全期 10 篇逐篇三轮 + 复查完成
  - 终检：markdownlint 0 问题

- 2026.12.18（2015-0304 逐篇三轮第 18 段，4 篇）
  - `this-month`：三轮逐句复核无问题（GSoC 十年数据、commit bit 分布与想法列表一致）
  - `sgingles-magnetic-recording`：三轮逐句复核无问题；修正 `BPR` → `BPM`（位模式化介质的正确缩写，与同文第 10 行一致；7 张图引用与图片齐全）
  - `whats-new`：三轮逐句复核无问题（启动环境、更新机制、VAAI 原语、8 张图一致）
  - `zfs-best-practices`：三轮逐句复核无问题（21 行存储池布局表、磁盘标签、压缩/去重/预留/调优各节数值全部一致）
  - 终检：改动 1 篇 markdownlint 0 问题

- 2026.12.18（2015-0304 逐篇三轮第 17 段，5 篇）
  - `letter`、`book-review`、`ports-report`、`at-15`、`events`：三轮逐句复核无问题（第八期来信、DNSSEC Mastery 书评、Ports 报告与统计、Justin Gibbs 基金会创立自述、4-8 月 BSD 会议日历均与原文一致）
  - 无需改动，未产生正文提交

- 2026.12.18（2015-0102 逐篇三轮第 16 段，5 篇，全期完成）
  - `a-journey-from-adoption-to-contribution`：三轮逐句复核无问题（Verisign 采用 FreeBSD、邮件列表/会议网络、六个参考链接与两位作者简介）
  - `svn-update`：三轮逐句复核无问题（mailwrapper/rc/linux/bsdinstall/crypto/vxlan/gre 各节与快照下载信息一致）
  - `this-month-in-freebsd`：三轮逐句复核无问题（Glen Barber 发布工程五问访谈一致）
  - `arm64`：三轮逐句复核无问题（ARMv8 规范、arm64 项目、启动环境与内核实现，PDF 启动输出残留已正确剔除）
  - `getting-involved`：三轮逐句复核无问题（贡献指南、附加资源与作者简介一致）
  - 至此 2015-0102 全期 11 篇逐篇三轮 + 复查完成
  - 无需改动，未产生正文提交

- 2026.12.18（2015-0102 逐篇三轮第 15 段，5 篇）
  - `foundation-letter`、`conference-report`、`book-review`、`ports-report`：三轮逐句复核无问题（创刊贺信、meetBSD 报告与演讲者、《FreeBSD 操作系统设计与实现》第 2 版书评、Ports 报告年度数据均与原文一致）
  - 无需改动，未产生正文提交

- 2026.12.18（2014-1112 逐篇三轮第 14 段，4 篇长篇，全期完成）
  - `this-month-in-freebsd`：三轮逐句复核无问题（vt/UEFI/autofs/UDP-Lite/VAAI/bhyve/ARM 板卡/ZFS 各节与原文一致）
  - `pfsense-a-3-hour-tour`：三轮逐句复核无问题（IPsec/strongSwan、出站 NAT、GEOM 镜像、9 张图引用均与原文一致）
  - `video-drivers`：三轮逐句复核无问题（内核驱动迁移、DRM/TTM/GEM、PRIME、Mesa/Gallium/udev/Piglit 各节一致）
  - `no-more-printfs-digging-into-the-kernel-with-dtrace`：三轮逐句复核无问题（D 脚本、Perl 后处理、推测追踪一致；PDF 字形伪影 `Ox%p`、`vn_fullpathl`、`rel`、`self->asgv` 均按技术正确形式呈现）
  - 至此 2014-1112 全期 10 篇逐篇三轮 + 复查完成
  - 无需改动，未产生正文提交

- 2026.12.18（2014-1112 逐篇三轮第 13 段，6 篇）
  - `svn-update`、`foundation-letter`、`conference-report`、`ports-report`、`book-review`、`events-calendar`：三轮逐句复核无问题（致谢信、Grace Hopper 大会报告、Ports 报告、HTTPS 权威指南书评、2015 年第一季度会议日历均与原文一致）
  - 无需改动，未产生正文提交

- 2026.12.18（2014-0910 逐篇三轮第 12 段，4 篇长篇，全期完成）
  - `science-systems-and-freebsd`：正文与 25 条参考文献逐句复核无问题；补译文末作者简介（George Neville-Neil）
  - `ule`：正文含 3 个等式、CPU 选择条件与日历队列逐句复核无问题；补译两位作者简介及文章出处说明
  - `why-set-up-pf-on-your-freebsd-systems`：正文含 pf.conf 各代码块与状态跟踪选项逐句复核无问题；补译文末作者简介（Peter N. M. Hansteen）
  - `lldb`：正文含命令对照表与断点输出逐句复核无问题（修正 PDF 提取的 `ls'`、`Is.c`、`file.line` 等字形伪影）；补译文末作者简介（Ed Maste）
  - 至此 2014-0910 全期 10 篇逐篇三轮 + 复查完成
  - 终检：4 篇 markdownlint 0 问题

- 2026.12.18（2014-0910 逐篇三轮第 11 段，6 篇）
  - `conference-report`：正文逐句复核无问题；补译文末作者简介（Daniel Peyrolón）
  - `foundation-letter`：三轮逐句复核无问题
  - `ports-report`：正文逐句复核无问题；补译文末作者简介（Frederic Culot）
  - `events-calendar`：三轮逐句复核无问题
  - `svn-update`：正文逐句复核无问题；补译文末作者简介（Glen Barber）
  - `this-month-in-freebsd`：正文逐句复核无问题；补译文末作者简介（Dru Lavigne）
  - 终检：4 个改动文件 markdownlint 0 问题

- 2026.12.18（2014-0708 逐篇三轮第 10 段，全期完成）
  - `conference-report`、`events-calendar`、`letter-from-the-foundation`：三轮逐句复核无问题
  - `ports-report`：修正人名笔误 `Tabthorpe` → `Abthorpe`（依据同段上下文）
  - `svn-update`：修正 PDF 分栏导致的修订号错配——`stable/9@r266269` 原误挂于 vt(4) 节，经联网核实为 Xen `xenhvm.ko` 的 MFC（2014-05-16），已移至“可加载 Xen 内核模块”节
  - `this-month-in-freebsd`：三轮逐句复核无问题（Jordan Hubbard 访谈）
  - `the-use-method`：补译漏译的 `bustop` 示例（基于 PMC、显示总线与互联的工具）
  - `xen`：按原始 PDF 修正图 2 表——原始表为 4 列（磁盘和网络、中断和定时器、模拟主板、特权指令与页表），中文版多出的“引导过程”列实为末列重复；并修正“模拟主板”列 HVM 与带 PV 驱动程序的 HVM 两行应为 VS 的值
  - `using-bhyve-for-freebsd-development`、`freebsd-in-the-amazon-ec2-cloud`：三轮逐句复核无问题（示例 6-10 代码块、实例类型表、configinit/Drupal 流程均与原文一致）
  - 至此 2014-0708 全期 10 篇逐篇三轮 + 复查完成
  - 终检：改动 3 篇 markdownlint 0 问题

- 2026.12.18（三审三校：2018-0910 期 10 篇）
  - `freebsd-and-processor-trends`：修正 1 处结构性错位——英文中「支持任意数量读取者、每次读获取涉及原子更新」两句属 `rwlock`，中文误并入 `rmlock`，致同段自相矛盾，已移回 `rwlock`；`基元` 统一为 `原语`（全库 20:4）；另修 4 处生硬表达（表读取者获取锁的重复用词、「容易定义的理想」、曲线变平的条件、rmlock 释义）
  - `svn-update`：GEOM 的 taste-and-attach 误译「尝试验证和附加」改为「探测并附加」；`lib386/biosdisk.c`、`geli/gelidev.c` 路径加粗；`devsw`、`DEVT_DISK`、`open_file`、`disk_devdesc`、`WITH_LOADER_GELI` 等标识符改反引号；`IO` 改 `I/O`；`less is more` 双关语重写
  - `we-get-letters`：`**Autofs(5)**` 改为小写 `**autofs(5)**`（全库惯例）；修 5 处表达（「双手剑与…的优点」、两处「将」重复、「它很快，当然」、`extfs(5)` 句「虽然…所以」搭配、「我的意思是」漏字）
  - `tcp-stack-validation-at-netflix`：修 6 处（goodput 释义补「应用」、「包含在名称中的版本号」、「逃离实验室测试」、「向…部署的平滑过渡」、「这些事情…的范式」双重定语）
  - `new-faces-of-freebsd`：修 5 处（「没有技能在深处改变」、「找到家的感觉」重复句、两处欧化语序、「经历是独特的」）
  - `a-quick-tour-of-sdn-using-mininet`：修 4 处（「最近也已加入」、示例脚本句重复「示例脚本」、作者行规范为列表项、「坚定的不可知论者」）
  - `conference-report`：修 3 处（`by factor 2x` 误译「增加了两倍」→「翻了一倍」；作者行规范为列表项；演讲紧张句重写）
  - `internetworking-in-freebsd`：修 2 处（「位移」改「位置向后挪」；socket(2) 句语序）
  - `foundation-letter`、`events-calendar`：三轮逐句复核无问题（会议日期、链接、资助说明与原文一致）
  - 终检：本期 markdownlint 0 问题

- 2026.12.18（2014-0506 逐篇三轮第 9 段，全期完成）
  - `exploring-network-activity-with-dtrace`：三轮逐句复核无问题（九个 DTrace 示例脚本、探测器清单 36492-36503、各段输出数据与原文一致；UDP 脚本注释已译、代码引号为直引号）
  - `tcp-connection-rate-scaling`：三轮逐句复核无问题（C10K、56,000/62,000/69,000/120,000 连接速率、225–450/480–960 Mbits、锁剖析与表格数据一致）
  - 至此 2014-0506 全期 10 篇逐篇三轮 + 复查完成
  - 终检：两篇 markdownlint 0 问题

- 2026.12.18（2014-0506 逐篇三轮第 8 段，三篇长篇）
  - `data-distribution-with-dnssec`：三轮逐句复核无问题（SSHFP/TLSA 记录、SHA256 哈希、RFC 6698、DNSSEC 信任链叙述一致）
  - `ipfw-an-overview`：三轮逐句复核无问题（规则/管道/队列编号体系与示例 5001-5016、30003-30016、40005-40011、NAT/Jail 配置一致）
  - `kqueue-madness`：三轮逐句复核无问题（kevent 结构、EV_* 标志表、示例代码与原文一致，含原文 `EV_SET` 括号笔误保留）
  - 终检：三篇 markdownlint 0 问题

- 2026.12.18（补遗 + 2014-0506 逐篇三轮第 7 段）
  - 补遗（经用户批准）：`2014-0304/ports-report` 补入 en PDF 第 41 页「WHAT'S ON THE HORIZON?」侧栏，新增「未来展望」一节：pkgng 支持基础设施将取代旧 `pkg_*`，旧软件定于 2014 年 9 月 1 日停用（EOL），建议先在测试环境试用 `pkg(8)`，并指向 wiki 与本期文章
  - 逐篇三轮第 7 段（2014-0506 五篇短篇）：`events-calendar`、`letter-from-the-foundation`、`ports-report`、`svn-update` 三轮逐句复核无问题（会议日期、$19.99、修订号 r262706/r262331/r262362/r262564/r263038/r263170/r263817/r264106/r264246 等逐条核对）
  - `this-month-in-freebsd`：修正 1 处欧化被动（「被那场会议的社交氛围所打动」改为「那场会议的社交氛围打动了我」）；Dan Langille 访谈日期、BSDCan 第 11 年、$2,000、more(1)/less(1) 年代等核对一致
  - 终检：markdownlint 0 问题

- 2026.12.18（2014-0304 逐篇三轮第 6 段，全期完成）
  - `poudriere`：三轮逐句复核无问题（框 1-4 代码块、set/ATOMIC_PACKAGE_REPOSITORY 用法、10 套包集/16 小时等细节一致）
  - `svn-update`：修正 1 处（「开发者们」→「开发者」，规则 10）；七个修订号 r258838/r259581/r259016/r262282/r261504/r261909/r260913 逐条核对
  - `this-month-in-freebsd`：修正 3 处（`GSOC` 统一为 `GSoC`；首段「谷歌」出现 3 次违反术语表去重规则，改为首次「谷歌 Summer of Code（GSoC）」、其后「编程之夏」）
  - `understanding-application-and-system-performance-with-hwpmc4`：修正 1 处（删除冗余「关于」）；194 种事件、CPI 0.44、27527655088/1343590、12263、1642/526 等数据与图 1-11 逐项核对一致
  - 至此 2014-0304 全期 9 篇逐篇三轮 + 复查完成
  - 终检：四篇 markdownlint 0 问题

- 2026.12.18（2014-0304 逐篇三轮第 5 段）
  - `events-calendar`、`journaled-soft-updates`、`letter-from-the-foundation`：三轮逐句复核无问题（会议日期、16MB/4MB 日志、128 条/4KB、恢复时间 0.9 秒/27 分钟/10 小时/1800 倍等数据逐项核对一致）
  - `from-1-x-to-11-x-the-ongoing-evolution-of-the-pbi-format`：修正 1 处搭配（「大量复杂度」改「相当大的复杂度」）；英文原文 `LOCABASE` 笔误按上下文正确译为 `LOCALBASE`
  - `ports-report`：修正 1 处量词不一致（「一位扩展了自身职责范围的……提交者」删「一位」，与并列项及规则 2 统一）
  - 待核事项（未擅自增补）：`2014-0304/ports-report` 的 en 归档 PDF 第 41 页含「WHAT'S ON THE HORIZON?」pkgng EOL 侧栏（9 月 1 日停用旧 pkg_*），中文译本未收录，是否补译待确认
  - 终检：五篇 markdownlint 0 问题

- 2026.12.18
  - 三审三校（2018-1112 期 10 篇）：
    - `conference-report`：「man 页面」改为全库统一的「手册页」
    - `debugging-the-freebsd-kernel`、`events-calendar`、`freebsd-12-0-toolchain-update`、`letter-from-the-foundation`、`new-faces-of-freebsd`、`svn-update`、`the-daemons-dozen-introducing-freebsd-12-0`、`we-get-letters`、`zpool-checkpoint`：三轮逐句复核无问题（`malloc(9)`/UMA 与 MemGuard、`beadm(8)`/`bectl(8)`、`vt(4)` 提速四倍与 Lua 加载器、LLD 取代 GNU BFD 等逐项核对一致）
  - 三审三校（2019-0102 期 11 篇，均无需改动）：`conference-report`、`download-a-guide-to-getting-started-with-freebsd-on-virtual-and-real-hardware`、`events-calendar`、`freebsd-for-developers`、`getting-started-with-java-development`、`letter-from-the-foundation`、`new-faces-of-freebsd`、`svn-update`、`upstreaming-a-documentation-bugfix`、`we-get-letters`、`writing-manual-pages` 三轮逐句复核无问题（`pkg(8)` 与目录层级、`EINTEGRITY` 与 `mount(8)`/`fsck(8)`、`groff(7)`/`mandoc(1)`/`mdoc(7)` 标记语言说明、RISC-V 的 `copyin(9)`/`copyout(9)` 等逐项核对一致）；markdownlint 0 问题
  - 三审三校（2019-0304 期 9 篇）：
    - `excess-ldap-connection-using-dtrace`：「相关 man 页」改为「相关手册页」
    - `the-automated-testing-framework`：「在 **atf(7)** man 页中有文档」改为「手册页中有文档」
    - `conference-report`、`debugging-with-gdb-on-freebsd`、`events-calendar`、`letter-from-the-foundation`、`new-faces-of-freebsd`、`svn-update`、`we-get-letters`：三轮逐句复核无问题（`info proc` 与 `catch syscall`、`ps(1)`/`procstat(1)` 手册链接、ASLR 与 `WITH_PIE=yes`、`/usr/tests` 与 Kyua 等逐项核对一致）
  - 三审三校（2019-0506 期 9 篇）：
    - `svn-update`：「man 页面」改为全库统一的「手册页」
    - `conference-report`、`events-calendar`、`introduction-to-hardware-hacking-on-freebsd`、`letter-from-the-foundation`、`media-servers-on-non-rpi`、`new-faces-of-freebsd`、`running-icinga2-on-the-raspberry-pi3`、`we-get-letters`：三轮逐句复核无问题（BeagleBone Black 的 `umodem`/`/dev/gpiocX`、Plex 与 `minidlna`、`dumpon(8)` 的 `-C chacha`、`/etc/fstab` 中挂载 `/dev/fd` 加速 Python 等逐项核对一致）
  - 三审三校（2019-0708 期 8 篇，均无需改动）：`advanced-jail-management-with-ezjail`、`conference-report`、`events-calendar`、`hashicorp-nomad`、`iocage-the-one-true-jail-manager`、`letter-from-the-foundation`、`new-faces-of-freebsd`、`we-get-letters` 三轮逐句复核无问题（`ezjail.conf` 与 `dozer/jails` 数据集、Nomad agent 的 58MB RSS/2% CPU/3MB `/var`、`iocage get/set` 与 `jls(8)`、`kcov(4)` 与 Syzkaller 等逐项核对一致）；markdownlint 0 问题
  - 三审三校（2019-0910 期 8 篇，均无需改动）：`capsicum-update-2019`、`conference-reports`、`configuring-full-disk-encryption`、`events-calendar`、`improving-memory-permissions-in-freebsd`、`interview-with-pawel-dawidek`、`letter-from-the-foundation`、`we-get-letters` 三轮逐句复核无问题（`cap_enter(2)`/`cap_rights_limit(2)` 与 50 余种 capability、`wc(1)`/`head(1)` 的 fileargs 用例、CHERI 相关作者信息等逐项核对一致）；markdownlint 0 问题
  - 三审三校（2019-1112 期 8 篇，均无需改动）：`an-interview-with-kirk-mckusick`、`arranging-your-virtual-network-on-freebsd`、`conference-reports-my-year-of-bsd-conference-talks`、`events-calendar`、`jail-migration`、`letter-from-the-foundation`、`new-faces-of-freebsd`、`we-get-letters` 三轮逐句复核无问题（`security(7)` 手册页引用说明、`/etc/jail.conf`、`epair(4)` 与桥接、`iocage start` 与 `iocage/images` 导出、`poudriere(8)` 与 Cliqz Port 等逐项核对一致）；markdownlint 0 问题
  - 三审三校（2020-0102 期 9 篇，均无需改动）：`events-calendar`、`foundation-letter`、`freebsd-foundation-report`、`freebsd-in-network-research-and-standardization`、`getting-started-with-freebsd-risc-v`、`interview-with-trenton-schulz`、`jail-vnet-by-examples`、`new-faces-of-freebsd`、`we-get-letters` 三轮逐句复核无问题（RISC-V 的 `CROSS_TOOLCHAIN`/`ROOTDEVNAME`、`vtnet(4)` 与 `vnet(9)`、`epair(4)` 配对语义、`ix(4)` VF 等逐项核对一致）；markdownlint 0 问题
  - 三审三校（2020-0304 期 9 篇，均无需改动）：`conference-report-scale-18x`、`events-calendar`、`foundation-letter`、`freebsd-foundation-project-development-update-toolchain-modernization`、`fuse-driver-update`、`new-faces-of-freebsd`、`openzfs-encryption-arrives-on-freebsd`、`the-humble-bridge`、`we-get-letters` 三轮逐句复核无问题（`fusefs(5)` 的 `nosuid` 与 37 行 Hello World、GELI 的 AES-256/XTS 与 OpenZFS 2.0 特性标志回退、`netmap(4)` 与 `pmcstat(8)`、`mutex(9)` 等逐项核对一致）；markdownlint 0 问题
  - 三审三校（2020-0506 期 8 篇）：
    - `freebsd-guides-freebsd-desktop-distrobutions`：首段重复文章标题的加粗与多余空格清理
    - `an-interview-with-michael-w-lucas`、`events-calendar`、`freebsd-guides-bulk-ports-management-with-poudriere`、`letter-from-the-foundation`、`new-faces-of-freebsd`、`tls-offload-in-the-kernel`、`we-get-letters`：三轮逐句复核无问题（《Sudo Mastery》第二版与校验和验证、`portsnap fetch`/`extract`/`update`、TLS 记录与 `sendfile()` 工作流图题、RISC-V 与 Axiado 等逐项核对一致）
  - 三审三校（2020-0708 期 8 篇）：
    - `we-got-letters`：删除「联邦 hold my beer 协会」中的英文强调加粗
    - `building-and-running`、`events-calendar`、`foundation-letter`、`freebsd-friday`、`minecraft-server`、`new-faces`、`warner-losh`：三轮逐句复核无问题（`portsnap fetch`/`extract`/`update` 流程、FreeBSD Friday 系列安排、VAX-11/750 与 FreeBSD 1.0 GAMMA 等逐项核对一致）
  - 三审三校（2020-0910 期 12 篇）：
    - `doc-committer`：方括号裸 URL 改为尖括号自动链接（Bugzilla 文档产品页）
    - `freebsd-translator`：删除「**不要** 在」中加粗后的多余空格
    - `articles-for-freebsd-journal`、`code-review`、`events-calendar`、`foundation-letter`、`new-faces`、`summer-of-code`、`warner-losh`、`we-get-letters`、`why-do-you-use-freebsd`、`writing-commit-messages`：三轮逐句复核无问题（`style(9)`、TUHS 与 Unix 文物档案、2013 年编程之夏项目、`ftp(1)` 源码阅读等逐项核对一致）
  - 三审三校（2020-1112 期 9 篇）：
    - `practical-ports`：4 处方括号裸 URL 改为尖括号自动链接（`reviews.freebsd.org`、`noping.cc`、`excess.org/speedometer`、`wiki.freebsd.org/WantedPorts`）
    - `mini-git`：清理正文强调加粗（`rebase`、`重新应用`、`显式`）
    - `book-review`、`events-calendar`、`foundation-letter`、`kernel-fuzzing`、`online-conference`、`we-get-letters`、`year-update`：三轮逐句复核无问题（syzkaller 与 `kcov(4)`/SanitizerCoverage 机制、`ioctl(2)` 与 `addr2line(1)`、16 周年等逐项核对一致）
  - 三审三校（2021-0102 期 9 篇）：
    - `bally-wulf`：点号格式的 `rc.8` 改为项目规定的 **rc(8)** 加粗格式（2 处）
    - `practical-ports`：点号格式的 `ps.1` 改为 **ps(1)**
    - `events-calendar`、`foundation-letter`、`freebsd-for-scholar`、`netflix-open`、`new-faces`、`tarsnaps-freebsd`、`we-get-letters`：三轮逐句复核无问题（AMI 构建 20 分钟、`/mnt` 挂载与 AMI 语义、内核 TLS 架构、Netflix 篇各图题等逐项核对一致）
  - 三审三校（2021-0304 期 10 篇）：
    - `we-get-letters`：书名《$git sync murder》统一为全库惯例《$ git sync murder》
    - `events-calendar`、`freebsd-13-0-tool-chain`、`freebsd-vendor-summit`、`is-there-a-new-loader-in-freebsd-13-0`、`letter-from-the-foundation`、`looking-to-the-future`、`practical-ports-cant-git-enough`、`tcp-cubic-is-ready-to-take-flight`、`zstandard-compression-in-openzfs`：三轮逐句复核无问题（GPLv3 2007、2010 年 6 月导入 Clang、2012 年默认切换、11 月 11-13 日峰会、`INDEX.fonts` 与 `vtfontcvt(8)`、Cubic 的 70% 与 D2xxxx 系列、Zstd 的 127 种算法上限等逐项核对一致）
  - 三审三校（2021-0506 期 8 篇）：
    - `the-copyinout-framework`：20 处清单图题由 `**清单** N. …` 统一为全库惯例 `**清单 N. …**`（正文内「见 **清单** N」引用保持不动，与全库 23 处写法一致）
    - `capsicum-case-study-got`、`events-calendar`、`letter-from-the-foundation`、`security-scanning-a-jail`、`seven-ways-to-increase-security-in-a-new-freebsd-installation`、`using-tls-to-improve-nfs-security`、`we-get-letters`：三轮逐句复核无问题（4 个警告与 15 个建议、Umask 027、`su(1)`/`sudo(8)` 对比、`rpc.tlsclntd(8)`/`rpc.tlsservd(8)` 与 AUTH_TLS 等逐项核对一致）
  - 三审三校（2021-0708 期 10 篇）：
    - `a-straight-path-to-the-freebsd-desktop`：清理正文加粗（「不要选择最新的硬件」「硬件支持说明（Hardware Notes）」）
    - `updating-freebsd-from-git`：一组 `•` 项目符号改为 markdown 列表
    - `events-calendar`、`human-interface-device-hid-support-in-freebsd-13`、`julyaugust-book-review`、`julyaugust-foundation-letter`、`julyaugust-new-faces`、`practical-ports`、`the-panfrost-driver`、`we-get-letters`：三轮逐句复核无问题（活动日期、HID 子系统组件与年份、617 页书评、60 FPS 与 `sys/arm64/iommu` 等逐项核对一致）
  - 三审三校（2021-0910 期 7 篇）：
    - `simple-usb-driver-for-freebsd`：修正清单 9 与 12/13 中的 PDF 提取残留——`" ornata "` 字符串内多余空格、`" ornata lock "`、`#define` 与宏名之间缺失空格、`" / dev / ornata0 "` 被拆散的空格
    - `freebsd-code-review-with-git-arc`、`kernel-development-recipes`、`letter-from-the-foundation`、`programmers-programming-potpourri`、`septoct-events-calendar`、`weve-got-letters`：三轮逐句复核无问题（`tools/tools/git` 路径与 `Stack` 选项卡、822 个模块与 `MODULES_OVERRIDE`、125 万美元目标与 20 万美元进度、各 Port 名称等逐项核对一致）
  - 三审三校（2021-1112 期 8 篇）：
    - `wip-cft-occambsd`：双作者署名分隔符 `&` 改为「、」
    - 补源：`en/2021-1112-storage-2/events-calendar.md` 原归档的是 9/10 月刊日历，已按 catalog 重新下载 `Events-Calendar-Nov.Dec-2021.pdf` 覆盖（含 FOSDEM 2022、SCALE 19x、FreeBSD Fridays、Office Hours）
    - `27-years-with-the-perfect-os`、`building-freebsd-communities`、`importing-a-zfs-zil-via-iscsi`、`letter-from-the-foundation`、`open-channel-ssd`、`we-get-letters`：三轮逐句复核无问题（486/16 MB/64K 线路、PE 次数 100,000/1,000–3,000/100–300、`zpool remove` 流程、PAM 广告语等逐项核对一致）
  - 三审三校（2022-0102 期 10 篇）：
    - `cbsd-part-1-production`：`cbsd jcreate` 命令补回 PDF 折行；两组 `•` 项目符号改为 markdown 列表
    - `janfeb-letters`：删除两个引号之间的多余空格
    - `mingrone-revised`：还原 `git clone` 命令的 PDF 折行
    - `reuschling-practical-ports`：`Youtube` 统一为 `YouTube`
    - `conferencereports`、`contributing-to-the-freebsd-ports-collection`、`events-calendar`、`letter-from-the-foundation`、`porting-openbsds-pf-syncookie-code-to-freebsds-pf`、`wipcft-mkjail`：三轮逐句复核无问题（EuroBSDCon 注册数与工具、Xpdf 补丁与 PR 261376/D33984、pf syncookie 提交哈希与 12.3/13.1 版本、mkjail 链接与作者信息逐项核对一致）
  - 三审三校（2022-0304 期 8 篇）：
    - `acpi-support-for-embedded-controllers`：清理正文加粗滥用（架构名、ACPICA、ECAM、SMCCC、XHCI/AHCI、清单号等 40 余处），仅保留图题、清单题与作者名；还原清单 1 中 2 处 PDF 行合并（`})` 与 `Name(_CRS...)`、`)` 与 `Interrupt(...)`）
    - `events-calendar-1`：补齐英文源给出的 4 条活动链接（BSDCan、开发者峰会、SCaLE 19x、Office Hours，均联网核实 200/301）
    - `marchapril-letters`：`Threat or Menace?` 误译「危害」改为「祸害」
    - `practical-ports`：恢复被改动的配置值 `hostname = "Time Machine"`；`refquota` 句补回「仅为备份分配」
    - `wipcft`：双作者署名分隔符「和」改为「、」；两处方括号裸 URL 改为尖括号自动链接（Lumina 博客、GitHub 仓库，均 200）
    - `data-science-on-freebsdarm64`、`freebsd-on-the-pinebook-pro`、`letter-from-the-foundation`：三轮逐句复核无问题（ThunderX2 规格、Pinebook 端口与包版本、arm64 晋升一级架构时间线逐项核对一致）
  - 三审三校（2022-0506 期 9 篇）：
    - `bell-private-cloud`：清理主机名与存储池名的过度加粗（改反引号）、「pull 复制」加粗；还原 5 处代码块 PDF 折行（`$TARGET`、`/tmp/source-snap`、`zfs clone`、`xargs -I%`、`grub-bhyve` 相关），引号改弯引号
    - `hiroki-ipv6`：正文 IPv6 地址与前缀统一为加粗（`fe80::`、`ff02::1/2`、`::1`、`10/8` 等），配置变量与区域标识符保留反引号；补齐正文 11 个脚注上标；项目符号 `•` 改 `-`；还原 3 处代码块折行（`options=` 长行、`debug1: Connecting to`、`::` 两行）
    - `kernal-debugging`：`Panic` 统一为小写 `panic`（10 处，依英文原文）；还原代码块 `debug.kdb.panic: 0` 粘连与 2 处 frame 地址折行
    - `letters`：`Threat or Menace?` 误译「福音」改为「祸害」
    - `practicalports`：还原 `zfs set sharenfs=` 命令的 PDF 折行
    - `wipcft-freebsd`：双作者署名分隔符 `&` 改为「、」
  - 三审三校（2022-0708 期 11 篇）：
    - `angel-workshop`：清理正文加粗滥用（用户组、SCaLE 活动名、人名、软件名、Jail/iocage/MWL.io 等 20 余处改为普通文字或反引号），保留路径 **/etc/resolv.conf**、**/etc/rc.conf**、**/etc/wpa_supplicant.conf** 与作者名
    - `reuschling-teaching-unix`：清理正文加粗滥用（课程名、发行版名、回车键、shell/bootloader 等、bio 内团队名），修正 4 处内容（「全都算，也全都不算」还原 All of them and none；indoctrination 由「填鸭」改为「灌输」；Shell 脚本编程 I 补「重点讲解」；`gpart` ID 与重启时序两处补全）
    - `wip-cft-sockets`：清理标识符/函数名加粗（改为反引号），`**read(2)**`、`**syslog(3)**` 手册页引用保留加粗；裸 URL 改为尖括号自动链接
    - `advocating-for-freebsd`：清理社交账号、频道、播客名加粗
  - 逐篇三轮第 2 段（2014-0102 后两篇）：
    - `getting-started-with-freebsd-on-beaglebone-black`：修复 5 个代码块中的 PDF 换行断裂与丢失行（U-Boot SPL 标题行合并、`reading bbubldr` 误粘 `@8f246240`、ubldr 输出块缺 `Consoles`/`Compatible API signature` 两行并断行、内核启动块断行、mount root 块断词）；散文经三轮复核无需改动
    - `implementing-system-control-nodes-sysctl`：修正 2 处表达（「处理器还可用于读写现有变量之外的其他用途」改为「除了读写现有变量，还能提供其他行为」；删除「一个第四个数字」的量词冗余）；技术内容、示例 1-8 与表 1-4 逐项核对无误
  - 逐篇三轮第 3 段（2014-0102 第 6-8 篇，均无需改动）：`letter-from-the-foundation`、`ports-report`、`svn-update` 三篇三轮逐句复核无问题（编委会/出版信息等 PDF 残留已在旧轮清理，修订号与技术细节核对一致）
  - 逐篇三轮第 4 段（2014-0102 第 9-10 篇，均无需改动）：`the-future-of-storage`（容量/校验和/RAID-Z/LZ4 12.5% 阈值与 500/1500 MB/s 等数据逐项核对）、`this-month-in-freebsd`（各版本发布日期、Ritchie 献词、1.1-RELEASE 引文均一致）；至此 2014-0102 全期 10 篇逐篇三轮 + 复查完成
  - 终检：两篇 markdownlint 0 问题

- 2026.12.17
  - 术语统一：全项目 `Ports 集合` 15 处改为 `Ports`（含专名 CloudABI Ports、freebsd-timeline 等处逐个核对）；`AGENTS.md` 术语表同步修订，明确不再使用 `Ports 集合` 写法，并新增「Port 作前置定语调整为 Port xx」「描述第三方软件倾向用第三方软件」两条规则
  - 欧化汉语定向复核（2014-2026）：清理万能动词 + 抽象名词（做出贡献/进行分析/进行测试/加以支持/做出调整等）约 60 处；修正倒装句与主语缺失（如「在……领域，都做出了贡献」「除了提供的 lldb-server 外，还支持……」补出主语）约 30 处；清理「地」字副词冗余（成功地/有效地/缓慢地等）10 处；`一个/一名` 表身份滥用 1 处
  - 子代理误改回退：`2024-0102/sr-iov`、`2024-0506/practical-ports-developing-custom-ansible-modules`、`2024-0304/freebsd-kernel-development-workflow`、`2024-0506/mfsbsd-in-base`、`2023-0708/pizzamiglio`（误删图形标注编号 (1)-(28) 与图片说明）五篇被误改的代码块/编号全部恢复原状；`2025-456/embedded-freebsd-custom-hardware` 恢复被误译的字符串字面量 `"matched ssd"`
  - 修正 `MITRE ATT&CK©` → `®`（依英文原文）
  - 终检：markdownlint 120 个改动文件 0 问题
  - 代码块修复专项（经用户批准）：`2024-0506/mfsbsd-in-base` 代码块因 PDF 转换丢失换行，四处粘连（`releasemake`、`release/ls -lh`、`bs=1Mreboot`、`distmount`/`freebsd-distcp`/`bsdinstall`）已逐行还原；另加 `script/scan_codeblocks.py` 高精度扫描，确认全库仅此一处
  - 逐篇三轮启动（第 1 段：2014-0102 前三篇）：`clang-in-10` 修正 3 处（`bug ports` 误译、语序「对全局可见」、长定语）、`events-calendar` 修正 1 处（「关于」冗余）、`freebsd-and-commercial-workloads-managed-services-at-nyi` 修正 1 处（「通过……得到解决」被动）；三篇均完成三轮 + 一轮复查，图片与脚注核对无误

- 2026.12.16
  - 分支收尾：`retranslate/full-project-2026-12` 合并进 `main` 并推送，远端与本地分支删除；仓库内散落的 5 张 `2023-0304/*.png` 移入 `png/2023-0304/` 并更新引用，二进制仅保留 `png/` 下的文章配图
  - CI 更新链路实测与修复：PDF 工作流因 Ubuntu 26.04 移除 `ttf-wqy-*` 包、初始标签重复创建、缺 `python-docx`、无可用 `sinceTag`、以及四级嵌套列表触发 Word 样式缺失而连续失败；已分别改为 `fonts-wqy-*`、先取远端标签、补装 `python-docx`、回退最早标签，并把 `2021-0506/using-tls-to-improve-nfs-security.md` 的四级列表压平为三级
  - 三校重大补遗：`2014-0304` 的活动日历、Ports 报告、svn 更新、本月动态四篇原指向 `2014/05` 的 5/6 月刊文件，与 `2014-0506` 完全重复；已改用 `2014/03` 的正确单篇 PDF，svn 更新、活动日历、本月动态三篇按正确原文重译，Ports 报告仅修正链接，`catalog.tsv` 对应四行同步更正
  - 第三轮（三审）语言清理：2025-2026 清理残余万能动词 21 处、叠字残句 1 处；2022-2024 清理 21 处；2020-2021 与 2014-2019 复扫，仅余正常搭配，未改
  - 欧化专项：角色类“们”（开发者们、程序员们、专家们、系统管理员们、爱好者们、贡献者们）改为单数通称 13 处；“地”字副词（安全地进行委托、隐式地进行访问、高效地实现）改为直接动词 3 处
  - 格式统一：正文文件路径 25 处、IP 地址与网段 20 处由反引号改为加粗；术语括注（Boot Environments、Base System、TPM、RPO/RTO、IID、SLAAC、Morello、LTbw、POSIX、API 等）统一为全角括号 16 处
  - 术语与代码块：`基础系统` 改为 `基本系统` 1 处；5 个代码块内 6 处字面量弯引号（panic 消息、`scrape_configs`、`rule_files`、`slow-mode`、`demo`、`HARD`）改为直引号
  - 校名统一：德国应用科学型高校（h_da、FH Münster）三种混用译名统一为“应用技术大学”（44 处 / 41 篇），`AGENTS.md` 术语节补入规则；芬兰 Metropolia 保留既有“应用科学大学”
  - 逐句复核 8 篇高风险技术文（对照 `en/` 原文）：SYN 段处理（SACK 允许选项统一、补“如下一节所述”等 6 处）、静态 pacing（7 处，含 New Reno 阶段表述、“它认为已丢失的”、PRR“每两个入站确认发送一个分段”等语义校正）、ZFS 最佳实践（`warm spare` 误译“热备件”改为“温备件”）、OpenZFS 加密（清掉页面残留标题与拼版词、补作者行）、CheriBSD Ports（删重复导语、补“在……情况下”、更正 `<UTILITY>_CMD` 变量语序、统一 ELF 注释）、CHERI 调试、ZFS 原生加密、S0ix 三篇逐句核对无事实性问题；`D57137` 链接联网核实确为 **ppp(8)** 该处修复
  - 表格：cheribsd-ports 表 1 因括注改全角后列宽变化，按 MD060 重算分隔行
  - 补遗（en 源修复）：篇幅审计发现 25 个 `en/` 文件实为整期 PDF 全文却被当作单篇归档（如 `2022-0304/wipcft.md` 存的是整本 3/4 月刊）。按 `script/catalog.tsv` 逐篇重新取源：PDF 类 15 篇重新下载单篇 PDF 并抽取（校验 `%%EOF`、页数与可读文本），网页类 10 篇走 articles API 取正文；旧文件备份至 `script/en-recovery/whole-issue/`。修复后 `en/` 与中文仍为 702:702，最低篇幅比由 0.01 升至 0.44（其余低值均为代码块占比高所致）
  - 复核追加：2016-0304 CHERI 篇（改动统计表 11 行、256 位能力布局、DE4/EdgeRouter、三篇论文标题均与原文一致）、2024-1112 Xen 篇（Linux 3.0/2012、Xen 4.19、MISRA 18 指令 182 规则中的 7/113、Secret Free Xen、Cirrus CI 2021 均核对一致）；Xen 篇修 `small footprint` 直译“体积”3 处、`CPU pinning` 补译
  - 结构对齐：`writing-effective-bug-reports` 两节由 H2 降回原文的 H3（内容未缺）
  - 修复源回验：用新取的 4 封基金会来信、Lumina 篇、Can't Git Enough 篇逐句对照，确认译文与单篇原文一致；顺带修正 2024-0910 来信 `Deputy Director` 误译“副执行董事”为“副主任”，补译 2023-0910 来信漏掉的标题“A New Release is On the Way!”
  - 二次补遗（404 源）：全库排查 “Page not found” 页，发现 4 个 en 源实际是 404 页——2021-0910 活动日历、2022-0708 与 2022-0910 基金会来信、2022-1112 活动日历。前三篇按 catalog 正确 PDF 重下重抽；2022-1112 日历的官方 `events.pdf` 为纯图片无文本层，改从该期整期 PDF 第 68 页取文本，并校验与中文逐条一致
  - catalog 纠错：2020-1112 `Foundation Letter` 行原指向只有版权页的 `Foundation-Letter.pdf`（正文不在此文件），改为 `dec_nov2020.pdf`（信件在 PDF 第 3 页），中文原文行同步对齐
  - 格式：中文引号两侧多余空格全库归一（39 篇 / 119 行）；2025-456 读者来信问答三行补空行，避免渲染成一段
  - 大会报道复核：CCCamp 2023、SCaLE20X、EuroBSDCon 2022、FOSDEM 2025 四篇逐句对照无误；补齐 3 处悬空指代的目标链接（Roller Angel 工作坊文本 `github.com/possnfiffer/bsd-pw`、开发者峰会 HackMD 页面、FOSDEM 2021 与 APRICOT 2021 官网），移除 1 处无目标可指的“（见此）”；新增链接除 hackmd.io 本机不可达外均返回 200
  - 原文行复核：702 篇逐条比对 catalog，637 条 https（网页/PDF）+ 65 条 http 翻页链接全部一致，0 偏差
  - 头部统一：12 篇原本写作 `- 原文：<裸链接>` 的补上英文标题并改为标准 `[标题](链接)`；其中 8 篇同时把“作者”与“原文”的顺序及空行改为统一格式（原文在上、作者在下、相邻两行）
  - 读者来信复核：2022-1112、2023-0506、2023-0708 三篇对照原文；修正 2023-0506 段落错序（“我就是在那儿学会 Perl”一段被挪到 ZX80 介绍之前，造成指代悬空，已按原文顺序重排），修正 2023-0708 “容器的品牌”误译（`their brand for containers` 指 iocage 对容器的品牌化叫法）
  - 错链修正：`2025-101112/printfhello-srcmgrn.md` 的原文行错指到同期的 GSoC 文章，改为其自身 URL（实测 200）；catalog 中 2022-0304 `wipcft.pdf` 的标题由上游索引误抓的 `WPT/CFT:mkjail` 更正为 `WIP/CFT: Lumina Desktop Calls for Developers`
  - 结尾格式：`2025-123` FOSDEM 旅行报告补上 `---` 分隔线并将作者简介人名加粗；`2023-1112` 新 Ports 提交者一篇的简介行去掉行首多余空格
  - 终检：markdownlint 全库 708 篇 0 问题；CJK 与英文/数字间缺空格 0 违例；SUMMARY 705 条引用无缺失，H1 与 SUMMARY 标题一致（`mu-lu.md` 为 CI 生成，按设计不同）

- 2026.12.15
  - 三审三校覆盖全部 73 期：2020 年六期、2021 年六期、2022 年六期、2023 年六期、2024 年六期、2025-2026 共七期逐句校对，清理万能动词、生硬被动、“关于/有关”与冗余介词框架；2017-2019 完成第二轮复查（首轮已完成）
  - 原文行全库统一：702 篇文章头部均为 `- 原文：[英文标题](链接)`，链接逐条与 `script/catalog.tsv` 对齐；修正 8 处指向整期 PDF 或失效地址的链接，补齐 13 篇缺失的原文行
  - 表格全库居中：统一为 `:--:` 居中分隔行，并按 CJK 显示宽度对齐 MD060 列宽，markdownlint 全库 0 问题
  - en 归档修复：2020-1112 基金会来信与年终更新内容归位，2021-0708 活动日历、2021-0910/1112 基金会来信、2015-0304 与 2016-0708/0910 三个损坏文件重新提取
  - 终检：SUMMARY 引用 705 条无缺失、正文硬换行 0、不可见字符与直角引号 0、图片引用 534 处全部存在

- 2026.12.14
  - 全项目英文源重建：抓取官方期号页生成 `script/catalog.tsv`（69 期、668 条，含每篇标题与 PDF 直链）；修复 54 个下载截断的 PDF，补下 529 个官方 PDF，重新提取 266 篇英文源
  - `en/` 归档整理：`en/<期号>-<主题>/` 与中文文件达成 1:1 对应（637 篇），多余的不同名副本移至 `en/_surplus/`，不再参与校对
  - slug 同步：2021-2023 各期共 60 篇按官方 PDF 文件名改名；2016-2020 各期沿用既有描述性 slug 并回写 en 归档；SUMMARY.md 路径与 `png/` 图片前缀同步更新，失效图片引用为 0
  - 补齐 12 篇缺失译文：
    - 2016-0304《用 FreeBSD 教授操作系统：跟踪、分析与实验》（George V. Neville-Neil、Robert N. M. Watson），配图 4 张
    - 2017-0910《从微服务到单体》（Dave Cottlehuber）、《SIGINFO：留在黑暗里》（Benedict Reuschling），后者配终端截图 4 张
    - 2018-0304《阐明桌面范式》（Ken Moore），裁取图 1、图 2 与表 1
    - 2020-1112《2020 年终更新》（Deb Goodkin）
    - 2021-0708 书评《Absolute FreeBSD》第 3 版（Corey J. Stephan）
    - 2023-0102《基金会来信》（John Baldwin）
    - 2023-0506《FreeBSD 时间轴》（海报渲染为大图并整理为编年文字）、《〈FreeBSD Journal〉简史》（George V. Neville-Neil）
    - 2023-1112《黑客松：十月的奥斯陆》（Tom Jones、Trenton Schulz），配图 8 张
    - 2024-0102《期刊十年》（Tom Jones）、《FreeBSD 基金会 2023 年回顾》（Deb Goodkin），配图 2 张
  - 目录完整性：按 catalog 逐期核对，各期条目数与中文文件数一致，缺口归零
  - 全库格式统一：224 篇补 `- 原文：` 链接（按 catalog 反查真实 PDF 或网页地址），196 篇作者名加粗，清理 34 个文件的行尾硬换行（670 处）
  - 术语统一：`hypervisor` 全库改为“管理程序”（36 处，保留一处首现括注）；`零复制` 统一为 `零拷贝`
  - 图片本地化：3 篇《活动日历》原本引用 `.pdf` 作为图片，渲染为 PNG 后替换引用
  - 权威源目录重建：改为从官方索引页全量抓取 73 期，`script/catalog.tsv` 现为 73 期、702 条，与中文文章一一对应；优先记录网页版链接（`web`），其余为 PDF 直链（`pdf`），2014-0910 至 2015-0910 六期补上早期数字发行版翻页链接（`flipbook`）
  - 三审三校：2014-2020 共 40 期逐句校对，清理万能动词与生硬句式；各期表格统一居中并对齐 MD060 列宽；补齐 15 篇缺失的 `- 原文：` 链接

- 2026.12.11
  - 2026-789 期（生产部署，Production Deployments）整体重译，按 `en/2026-789-production-deployments/` 归档同步文章 slug 与目录顺序
    - slug 与 en 对齐：`letter-from-the-foundation.md` → `foundation-letter-7.md`；`events-calendar.md` → `q3-calendar-of-events.md`；`we-get-letters.md` → `choice-of-agonies.md`
    - SUMMARY.md 目录顺序调整为：基金会来信、活动日历、读者来信、Sylve、云运维、USB、凭证检查、EuroBSDCon
    - 《读者来信》标题改为《读者来信：痛苦的抉择》，与上游 "We Get Letters: Choice of Agonies" 对应
    - 8 篇全部重译：基金会来信、活动日历、读者来信：痛苦的抉择、用 Sylve 整合家庭实验室、使用 FreeBSD 计算资源开展云运维、用户空间中的 USB、可审计的凭证泄露检查、EuroBSDCon 参会报告
    - 代码块与英文源逐行比对一致（仅注释翻译）；EuroBSDCon、凭证检查两篇补齐网页版作者简介
    - 术语统一："Port/Ports" 保持英文首字母大写（网络端口仍译 "端口"）；hypervisor 统一为 "管理程序"；boot environment 为 "启动环境"
    - 同步更新 AGENTS.md 术语节与 README.md

- 2026.10.7
  - 新增 2026-789 期（生产部署，Production Deployments）全部 8 篇文章翻译
    - 《基金会来信》（letter-from-the-foundation.md，Anne Dickison）：完整翻译
    - 《活动日历》（events-calendar.md，Florine Kamdem）：完整翻译；3 张图片离线至 `png/2026-789/`
    - 《用 Sylve 整合家庭实验室》（consolidating-a-home-lab-with-sylve.md，Sven Rüdiger）：完整翻译；5 个代码块保留
    - 《使用 FreeBSD 计算资源开展云运维》（cloud-operations-using-freebsd-compute.md，Jason Tubnor）：完整翻译；4 个代码块保留
    - 《用户空间中的 USB》（usb-in-user-space.md，Rick Parrish）：完整翻译；29 个代码块逐一保留
    - 《在 FreeBSD 上进行可审计的凭证泄露检查，无需发送完整密码》（Emre Çapan）：完整翻译；4 个代码块保留并补 `sh` 语言标记
    - 《EuroBSDCon 参会报告》（eurobsdcon-trip-report.md，Federico Angelilli）：完整翻译；1 张图片离线至 `png/2026-789/`
    - 《读者来信》（we-get-letters.md，Michael W Lucas）：完整翻译
  - 补齐 2026-456 期（改进软件质量）遗漏的 2 篇文章
    - 《FreeBSD WiFi 开发第三部分：调试》（wifi-development-part-3.md，Tom Jones）：完整翻译；20 个代码块保留
    - 《打包、CloudInit，以及重温“好的、坏的和丑陋的”》（packaging-cloudinit.md，Tom Jones 采访 Baptiste Daroussin）：完整翻译
  - SUMMARY.md 新增 `## 2026-070809 生产部署` 章节，并在 2026-456 期补入上述 2 篇条目
  - 作者行统一为 2026 期新版格式：`- 原文：[英文标题](URL)` + `- 作者：**姓名**`
  - 校验：markdownlint 0 错误；代码块与源文逐行比对一致（仅注释翻译）；URL、数字、技术标识符比对无缺失；SUMMARY 全部 691 个条目对应文件存在；H1 与 SUMMARY 标题一致

- 2026.7.10
  - 新增 2026-456 期（改进软件质量）全部 6 篇文章翻译，英文源已归档至 `en/2026-456-improving-software-quality/`
    - 《基金会来信》（letter-from-the-foundation.md，Deb Goodkin）：完整翻译
    - 《活动日历》（events-calendar.md，Anne Dickison）：完整翻译；图片离线至 `png/2026-456/events-calendar-01.png`
    - 《使用 CHERI 调试》（debugging-with-cheri.md，John Baldwin）：完整翻译；代码块标注 ```sh 语言标签
    - 《FreeBSD 上的现代 Java》（modern-java-on-freebsd.md，Tom Jones 采访 Harald Eilertsen）：完整翻译
    - 《来吧，友好的 SBOM》（come-friendly-sboms.md，Alice Sowerby）：完整翻译；MD060 表格分隔行对齐修复
    - 《读者来信》（we-get-letters.md，Michael W Lucas）：完整翻译
    - markdownlint 全部 6 篇通过（0 错误）
- 2026.7.10
  - 校对 2023-1112 期（FreeBSD 14.0）全部 7 篇文章，英文源已归档至 `en/2023-1112-freebsd-14-0/`
  - 4 篇新翻译：
    - 《基金会来信》（letter-from-the-foundation.md，John Baldwin）：完整翻译；避免 "之一" 滥用（"魅力之一" → "一大魅力"）
    - 《LinuxBoot：从 Linux 启动 FreeBSD》（linuxboot-cong-linux-qi-dong-freebsd.md，Warner Losh）：完整翻译；移除英中混排（"freely available（自由可用）" → "自由可用"）；路径加粗；man page 格式（`kexec.2`）
    - 《现在用 Webhook 触发我》（xian-zai-yong-webhooks-chu-fa-wo.md，Dave Cottlehuber）：完整翻译；代码块注释翻译为中文；路径加粗（如 **/var/log/messages**）；命令反引号（如 `openssl dgst`、`logger.1`）
    - 《新的 Ports 提交者：Joel Bodenmann》（xin-de-port-ti-jiao-zhe-oel-bodenmann-jbofreebsd.org.md，Tom Jones 采访）：完整翻译；修正 SUMMARY.md 标题拼写（"oel" → "Joel"，CI 自动同步 H1）；头部格式统一（`- 原文`/`- 作者` 顺序）；图片 alt 文本修正（"oel" → "Joel"）；欧化汉语修正（长定语 "设计用来执行特定任务的系统" → "为执行特定任务而设计的系统"、抽象名词做主语 "随着我熟悉程度的增加" → "随着我越来越熟悉"、三连 "的" 重构、"更新" → "升级" 准确性修正、"系统/组件" → "系统或组件"、删除 "已经" 滥用、句号改逗号修正句流）；作者姓名格式修正（"TOM JONES" → "Tom Jones"）
  - 3 篇校对（已有翻译）：
    - 《活动日历》（events-calendar.md）：逐段对照英文原文，翻译准确，无需修改
    - 《FreeBSD 容器镜像》（freebsd-rong-qi-jing-xiang.md）：逐段对照英文原文，翻译准确，无需修改
    - 《读者来信》（we-get-letters.md）：格式修正（"原文链接" → "原文"、作者加粗为 **Michael W Lucas**、添加 `---` 分隔符、移除期刊页脚 "——《FreeBSD 期刊》，2023 年 11/12 月"）
- 2026.7.9
  - 三工具全书清理第二轮（AutoCorrect、md-padding@latest、markdownlint），spec：three-tools-full-sweep-rerun-2
  - 重新生成三工具全量清单：markdownlint 28 处违规、AutoCorrect 112 条建议、md-padding 212 文件 +1496/-1475 行
  - markdownlint 逐项审核：采纳 0 处（27 处 spec 文件 + 1 处 prometheus.md 裸 URL 均为预存问题）
  - AutoCorrect 逐项审核：采纳 1 条（2023-0506/Promise.md:63 全角引号前后删空格），拒绝 111 条
  - md-padding 逐项审核：采纳 0 条，拒绝全部 1496 条
  - 总复核：无新错误，无批量接受，无 `--fix`，无脚本/sed/awk
- 2026.7.9
  - 校对 2023-0506 期（FreeBSD 三十周年纪念特刊）全部 13 篇文章
  - 子批次 1（5 篇，早期会话已完成）：基金会来信、CheriBSD、AArch64、Timeline、Installing
  - 子批次 2（4 篇）：ZFS、Promise（早期会话已完成）、Recollections、Unix
    - 校对《回忆》（Recollections.md，20 处修改）：删除 "一个" 滥用、改写万能动词 "给予...提升"、删除 "关于" 滥用、"进行操作" → 删除、"在...情况下" → "无论...都" 等
    - 校对《Unix》（Unix.md，31 处修改）：删除 "一个" 滥用、改写万能动词 "做出/进行"、删除 "在...中" 滥用、"由于" 滥用改写等
  - 子批次 3（4 篇）：
    - 校对《早期的 FreeBSD 移植》（Ports.md，17 处修改）："需要在许多不同的领域进行修改" → "许多不同领域都需要修改"、"进行条件执行" → "条件执行"、"进行分支预测" → "分支预测"、"对内存进行读-改-写操作" → "对内存做读-改-写操作"、"John Baldwin 对原子框架进行了扩展" → "John Baldwin 扩展了原子框架" 等万能动词 "进行" 改写
    - 校对《FreeBSD 30 周年：成功的秘诀》（30.md，13 处修改）：头部格式修正（作者加粗、"- 原文" 格式）、删除 3 处 pull quote 残留段、"对项目仓库进行修改" → "修改项目仓库"、"从光盘启动系统进行试用" → "从光盘启动系统试用"、"对硬件进行精挑细选" → "精挑细选硬件"、"它是一个用于创建..." → "它是用于创建..."、"构建一个定制的操作系统" → "构建定制的操作系统" 等
    - 校对《FreeBSD 在日本》（Japan.md，13 处修改）：作者加粗、"与美国计算机的一个主要区别" → "与美国计算机的主要区别"、翻译错误修复 "直到 1975 年，外国公司才能进入日本市场" → "1975 年之前，外国公司无法进入日本市场"、"并且还支持" → "也支持"、"在...期间/过程中" 滥用、"一个/一款" 滥用、"们" 字滥用、"之一" 滥用、被动句改主动、万能动词 "进行" 改写、"对...不容乐观" 结构混乱等
    - 校对《读者来信》（we-get-letters.md，15 处修改）：删除 PDF 页脚残留 "28 FreeBSD 期刊 • 2023 年 5/6 月"、作者加粗、"原文链接" → "原文"、删除 pull quote 残留、修复两处 PDF 分页截断的不完整句子（"但这些与"+"与真正的写作扯不上关系"、"经历过"+"让我看到"）、"一个/一种/一位/一家" 滥用、"们" 字滥用等
  - 英文原文已归档至 en/2023-0506-freebsd-30th-anniversary/（部分英文源 PDF 抓取失败，仅做欧化汉语排查）
- 2026.7.9
  - 校对 2023-0304 期（嵌入式）全部 7 篇文章
  - 校对《基金会来信》（格式头部统一 `- 原文链接` → `- 原文`、作者加粗）
  - 校对《活动日历》（格式头部统一；"商业供应商方面的来稿" → "商业供应商来稿" 删除 "方面的" 冗余；"将在会上举办" → "很高兴在会上举办" 翻译修正）
  - 校对《会议报告：SCaLE20X》（格式头部统一 `- 原文链接` → `- 原文`、作者加粗为 **Drew Gurkowski**）
  - 校对《读者来信》（格式头部统一；"在生产线部署" → "在生产环境部署" 用词修正；重构打断句子的 pull quote 为引用块）
  - 校对《CheriBSD Ports 与软件包》（格式头部统一；`***MACHINE_ARCH***` → `**MACHINE_ARCH**` 三重星号改为双星号；`git add -i` 加反引号；图 2/图 3 alt 文本修正，原误写为 "图 1"）
  - 校对《让我们来试试 ChatGPT》（作者加粗为 **Benedict Reuschling**；16 处 `***BCR***`/`***ChatGPT***` 三重星号改为双星号 `**BCR**`/`**ChatGPT**`；"展示一个解决方案时" → "展示解决方案时" 删除 "一个" 滥用；"一个争议问题" → "争议问题" 删除 "一个" 滥用）
  - 校对《GPU 直通》（作者加粗为 **Corvin Köhne** 和 **Daniel Kerkhoff**；3 处 pull quote 三重星号改为双星号；"显然选择" → "理所当然的选择" 翻译修正避免非标准搭配）
  - 英文原文已归档至 en/2023-0304-embedded/（全部 7 篇，PDF 兜底）
- 2026.7.9
  - 校对 2023-0102 期（构建 FreeBSD Web 服务器）全部 8 篇文章
  - 校对《活动日历》（格式头部统一 `- 原文链接` → `- 原文`；作者名加粗为 **ANNE DICKISON**；"所有演讲均在线上交付" → "所有演讲均在线上进行" 避免 "交付" 用于演讲不自然）
  - 校对《ZFS 的原子 I/O 与 PostgreSQL》（格式头部统一 `- 原文链接` → `- 原文`；翻译质量良好，保留译者注）
  - 校对《虚拟实验室——BSD 编程研讨会》（格式头部统一；ping 命令顺序调整与英文原文一致：`ping -c 3 10.66.6.1` 在前 `ping -c 3 bsd.pw` 在后）
  - 校对《ZFS 简介》（格式头部统一；代码块引号从双引号 `"da[0-9]|cd[0-9]"` 改为单引号 `'da[0-9]|cd[0-9]'` 与英文原文一致）
  - 校对《会议报告：落基山庆祝女性计算机科学家》（格式头部统一；3 处段落拆分——英文 7 段中文合并为 4 段，已拆分为 7 段与英文原文一致）
  - 校对《进行中的工作/征求反馈：数据包批处理》（格式头部统一；URL 错误修正 `bsdjhb:-freebsd:cxgbe_batching` → `bsdjhb:freebsd:cxgbe_batching` 删除多余的 `-`，联网复查确认）
  - 校对《基金会与 FreeBSD 桌面》（格式头部统一；2 处段落拆分——英文段 2+3 合并、段 7+8 合并，已拆分与英文原文一致）
  - 校对《读者来信》（格式头部统一；作者名加粗为 **MICHAEL W LUCAS**；段落重组——删除重复内容 "那文件系统呢？文件系统需要调优！胡说八道，我说！"、删除添加内容 "行了。你可以向管理层汇报...回去玩 nethack 吧"、按英文原文顺序重新组织段落、英文段 5-8 拆分为 4 个短段；删除文末 PAM Mastery 书籍广告 PDF 残留）
  - 英文原文已归档至 en/2023-0102-building-a-freebsd-web-server/（全部 8 篇，PDF 兜底）
- 2026.7.9
  - 校对 2022-1112 期（可观测性和衡量标准）全部 11 篇文章
  - 校对《基金会来信》（格式头部统一 `- 原文链接` → `- 原文`）
  - 校对《活动日历》（格式头部统一）
  - 校对《DDB 内核调试器》（格式头部统一）
  - 校对《DTrace：旧追踪系统的新增功能》（格式头部统一）
  - 校对《Icinga 证书监控》（格式头部统一）
  - 校对《activitymonitor.sh》（格式头部统一）
  - 校对《实用 IPv6（第四部分）》（格式头部统一）
  - 校对《EuroBSDCon 2022 会议报告》（格式头部统一）
  - 校对《实用 Port：Prometheus 的安装与配置》（补漏译 "左侧" 对应 on the left；"是一个不错的选择" → "是不错的起点" 避免 "一个" 滥用；删除增译 "具有清晰的架构" 和 "随时"；补漏译 "黑暗深处" 对应 dark depths；"文档贡献者" → "文档提交者" 术语一致性）
  - 校对《书评：Kill It with Fire》（作者行 `**BOOK REVIEW** & **TOM JONES**` → `审阅：**TOM JONES**` 参照 2022-0910 书评格式；"UNIX 已经五十与年" 错别字 → "UNIX 几年前已满五十"；"初衷" → "最初的主张" 翻译修正；"书中的教训" → "书中的经验" 用词修正；"填补管理和维护现有系统的团队之间的空白" → "弥合与现有系统维护和管理人员之间的鸿沟" 翻译修正；补漏译 "与团队一起" 和 "以更好地匹配现代实践"；"更有价值的数据" → "更确凿的数据" 翻译修正）
  - 校对《读者来信》（作者名加粗为 **Michael W Lucas**；文末署名 `**MICHAEL W LUCAS**` → **Michael W Lucas**；补漏译 "烤" 对应 roasted garlic；"因为出于一种合理的恐惧" → "出于一种合理的恐惧" 删除重复连词；删除文末 PAM Mastery 广告块 PDF 残留）
  - 英文原文已归档至 en/2022-1112-observability-and-metrics/（全部 11 篇，PDF 兜底）
- 2026.7.9
  - 校对 2022-0910 期（安全性）全部 11 篇文章
  - 校对《基金会来信》（格式头部统一）
  - 校对《活动日历》（格式头部统一）
  - 校对《CARP 防火墙故障转移》（格式统一）
  - 校对《内核安全》（格式统一）
  - 校对《PAM》（格式统一）
  - 校对《SSH》（格式统一）
  - 校对《实用 IPv6（第三部分）》（`IPV6-SERVER`、`ROUTED-IPV6-PREFIX`、`rtadvd(8)`、`service(8)`、`ipv6_defaultrouter`、`gif0`、`sshd(8)`、`tcp/22`、`syslogd(8)`、`gif(4)` 等手册页/参数由加粗改为反引号；`LLA` 去加粗；"可能无法正常工作" → "无法正常工作" 翻译语气修正）
  - 校对《书评》（删除 "一位"/"一个" 滥用 4 处；"谷歌" → "Google" 2 处品牌名一致性；"九章" 去加粗）
  - 校对《访谈：保障 FreeBSD 安全性》（PDF 提取人名空格修复：`PAMBAKER` → **PAM BAKER**、`ANNEDICKISON` → **ANNE DICKISON**、`GordonTetlow` →Gordon Tetlow、`EdMaste` →Ed Maste、`MarkJohnston` →Mark Johnston；术语空格修复：`ProductSecurityIncidentResponseTeam` →Product Security Incident Response Team、`DecisionIntelligenceForDummies` →Decision Intelligence For Dummies；`ports` → `Ports` 2 处首字母大写；"是一位多产" → "是多产" 删除 "一位" 滥用）
  - 校对《MCH 2022 会议报告》（"以及黑客实践" → "、黑客实践"；补全漏译 "UbaBot" 自动调酒机名称；"以及一个关于" → "、关于" 删除 "以及" 和 "一个" 滥用；"及旋钮" → "、旋钮"；"以及在父母的花园里" → "、在父母的花园里"）
  - 校对《读者来信》（作者名加粗为 **Michael W Lucas**；"HP/UX 以及其他 Unix" → "、其他 Unix"；"正义的背叛，以及那种" → "、那种"；"Java 以及其他诱人" → "、其他诱人"；"进行正经的投票" → "正经投票" 避免万能动词 "进行" 滥用）
  - 英文原文已归档至 en/2022-0910-security/（全部 11 篇，PDF 兜底）
- 2026.7.9
  - 校对 2022-0708 期（科研、系统与 FreeBSD）全部 11 篇文章
  - 校对《基金会来信》（`- 原文链接` → `- 原文`、作者改为 **John Baldwin** 去除 "编辑委员会"）
  - 校对《活动日历》（`- 原文链接` → `- 原文`、作者加粗为 **Anne Dickison**、"落基山庆祝女性计算机科学家 2022" → "落基山庆祝计算领域女性 2022" 翻译修正）
  - 校对《在 FreeBSD 上构建 Loom 框架》（`- 原文链接` → `- 原文`、作者 `BRIAN KIDNEY` → **Brian Kidney**）
  - 校对《教授本科生 Unix 课程》（`- 原文链接` → `- 原文`、作者 `BENEDICT REUSCHLING` → **Benedict Reuschling**）
  - 校对《FreeBSD 入门研讨会》（`- 原文链接` → `- 原文`、作者 `ROLLER ANGEL` → **Roller Angel**、文末署名同步修改）
  - 校对《实用 IPv6（第二部分）》（`- 原文链接` → `- 原文`、作者 **佐藤広生** 保持不变）
  - 校对《在 2022 年及以后推广 FreeBSD》（`- 原文链接` → `- 原文`、作者 `**ANNE DICKISON**` → **Anne Dickison**、文末署名同步修改、"坚定推广...的重要性" → "坚定地宣传...的重要性" 语法修正）
  - 校对《进行中的工作/征求反馈：Socket 缓冲区》（`- 原文链接` → `- 原文`、作者 `**TOM JONES** & **GLEB SMIRNOFF**` → **Tom Jones**、**Gleb Smirnoff**、文末署名同步修改、"寻找一个能让他为开源贡献的工作" → "寻找能让他为开源贡献的工作" 避免 "一个" 滥用）
  - 校对《FreeBSD 开发者峰会报告》（`- 原文链接` → `- 原文`、作者 `**ANNE DICKISON**` → **Anne Dickison**、文末署名同步修改、重写 "特别是她在...期间，帮助她树立了...信念" 句式为 "特别是她在...的工作经历，使她更加坚定地宣传...的重要性" 修正语法）
  - 校对《支持 Electromagnetic Field 2022》（`- 原文链接` → `- 原文`、作者 `**TOM JONES**` → **Tom Jones**、文末署名同步修改）
  - 校对《读者来信》（`- 原文链接` → `- 原文`、作者 `Michael W Lucas` → **Michael W Lucas** 加粗、文末署名 `**MICHAEL W LUCAS**` → **Michael W Lucas**、"一个从磁盘读过的文件" → "从磁盘读过的文件" 避免 "一个" 滥用）
  - 英文原文已归档至 en/2022-0708-science-systems-and-freebsd/（全部 11 篇，PDF 兜底）
- 2026.7.9
  - 校对 2022-0506 期（灾难恢复）全部 9 篇文章
  - 校对《基金会来信》（格式统一、标点统一全角）
  - 校对《活动日历》（补漏译 URL 多处、格式统一）
  - 校对《云上灾难恢复》（术语不一致修正：5 处指代 guest 虚拟机的 "客户端" 改为 "客户机"、"客户端 VPN" 保留；代码块内英文注释翻译为中文）
  - 校对《使用 LLDB 调试 FreeBSD》（图 4 说明中 `PT_DETACH` 和 `PT_CONTINUE` 加反引号）
  - 校对《IPv6 故障排除》（头部 `- 原文链接` → `- 原文`、多处命令/手册页加反引号：`grep`、`AddressFamily`、`nd6 options`、`AUTO_LINKLOCAL`、`ping6(8)`、`ifconfig(8)`、`scopeid`、`-alias`、`%zoneid`；"IPv6 节点配置" 补充 `###` 标题标记；**/etc/rc.conf** 路径加粗；"已经配置了" → "配置了" 避免 "已" 字滥用）
  - 校对《Netdump》（`NETDUMP_VMCORE`、`NETDUMP_KDH`、`NETDUMP_FINISHED` 消息类型常量加反引号；`dumpon(8)` 手册页引用加反引号；`netdumpd` 守护进程名加反引号）
  - 校对《FreeBSD 启动性能》（头部 `- 原文链接` → `- 原文`、FlameGraphs URL 从方括号 `[URL]` 改为尖括号 `<URL>`、`options TSLOG` 加反引号、`rtsold` 加反引号、"一个良好起点" → "良好起点" 避免 "一个" 滥用、sysctl 名称 `boottrace`/`runtrace`/`shuttrace` 加反引号）
  - 校对《实用 Port：在 OpenZFS 上设置 NFSv4 文件服务器》（头部 `- 原文链接` → `- 原文`、`readonly=on` 加反引号、多处路径从反引号改为加粗：**/etc/rc.conf**、**/etc/exports**、**/fileshare**、**/etc/fstab**、**/media**；`nfsuserd` 加反引号；`on` 加反引号与 `off` 格式一致）
  - 校对《读者来信》（头部 `- 原文链接` → `- 原文`、作者名加粗为 **Michael W Lucas**）
  - 英文原文已归档至 en/2022-0506-disaster-recovery/（全部 9 篇，PDF 兜底，已用 pdfplumber 提取为 Markdown）
- 2026.7.9
  - 三工具全书清理（AutoCorrect、md-padding@latest、markdownlint），spec：three-tools-full-sweep-rerun
  - 重新生成三工具全量清单：markdownlint 1 处违规（MD009）、AutoCorrect 109 条建议、md-padding 209 文件 +1209/-1188 行
  - markdownlint 逐项审核：采纳 1 处（2018-0102/book-review.md:12 MD009 行尾空格删除）
  - AutoCorrect 逐项审核：采纳 1 条（2017-0506/book-review-designing-bsd-rootkits.md:12 删除全角冒号前多余空格），拒绝 108 条（全角标点转半角、连字符加空格、书名号转引号、`+` 加空格等）
  - md-padding 逐项审核：采纳 0 条，拒绝全部 1209 条（代码块内加空格、sup 标签加空格、全角引号加空格、加粗标记加空格等）
  - 总复核：原 MD009 已修复；AutoCorrect 105 条建议均为已拒绝类别；md-padding 211 文件（原 209 + 2 新 spec 文件）0 采纳；无批量接受、无 `--fix`、无脚本/sed/awk
- 2026.7.9
  - 校对 2022-0304 期（ARM64 是一级架构）全部 8 篇文章
  - 校对《基金会来信》（`- 原文链接` → `- 原文`、URL 修正 2022/03→2022/04、作者改为 **Ed Maste** 去除 "编辑委员会"、删除 "已" 字 "已获得" → "获得"、调整工具链描述句式）
  - 校对《活动日历》（`- 原文链接` → `- 原文`、URL 修正 2022/03→2022/04、作者加粗为 **Anne Dickison**、Office Hours 段落末尾添加 YouTube 链接）
  - 校对《FreeBSD/ARM64 上的数据科学》（`- 原文链接` → `- 原文`、"所有基于 ARM 的 FreeBSD 系统" → "各种 ARM 平台上支持 FreeBSD"、"不仅仅是另一个 Web 服务器" → "不是又一个 Web 服务器或 NFS 存储阵列"）
  - 校对《Pinebook Pro 上的 FreeBSD》（`- 原文链接` → `- 原文`、多处 `ports` → `Ports` 首字母大写 4 处、"原版 Manjaro 和 Debian" → "原版 Manjaro 或 Debian"、"Port 和修改后的软件包" → "Ports 和修改后的软件包"、RockPRO64 注意事项中 `u-boot` → "U-Boot"）
  - 校对《嵌入式控制器的 ACPI 支持》（`- 原文链接` → `- 原文`、"FreeBSD ARM64 端口" → "FreeBSD ARM64 移植" 事实性错误修正、"已允许" → "现在允许" 避免 "已" 字滥用、"已在 FreeBSD 内核中实现" → "FreeBSD 内核已实现该方案"、"已探测到的驱动程序" → "探测到的驱动程序"、"这种灵活性经常被厂商滥用" → "厂商经常滥用这种灵活性" 被动句改主动句）
  - 校对《进行中的工作/征求反馈：Lumina 桌面征集开发人员》（`- 原文链接` → `- 原文`、链接文本改为英文原标题、作者加粗为 **TOM JONES** 和 **JT PENNINGTON**）
  - 校对《实用 Port：如何设置 Apple 时间机器》（`- 原文链接` → `- 原文`、"一切最新 ARM 板" → "任何较新的 ARM 板" 翻译修正、代码块 `grouadd` → `groupadd` 和 `groumod` → `groupmod` 拼写修正 3 处、路径格式去除反引号 `/usr/local/etc/afp.conf` 和 `/var/log/afp.log`、补全漏译段落 "unix charset" 和 "zeroconf" 两段、`\$u` → `` `$u` `` 转义字符修正）
  - 校对《读者来信》（`- 原文链接` → `- 原文`、URL 修正 2022/03/letters.pdf→2022/04/MarchApril-Letters.pdf、作者加粗为 **Michael W Lucas**、"花了太多十年" → "花了太多个十年" 量词缺失修正）
  - 英文原文已归档至 en/2022-0304-arm64-is-a-tier-1-architecture/（全部 8 篇）
- 2026.7.9
  - 校对 2025-789 期（嵌入式）全部 11 篇文章
  - 校对《基金会来信》（添加格式头部：原文链接 + 作者 **John Baldwin**）
  - 校对《活动日历》（添加格式头部：原文链接 + 作者 **Anne Dickison**、修正日期 en-dash 为连字符：25–28→25-28、6–7→6-7）
  - 校对《开启 FreeBSD 开发之路 —— 专访 Igor Ostapenko》（格式头部 `- [Starting...]` → `- 原文：[Starting...]`、"通往 FreeBSD 开发之路的有很多因素" → "通往 FreeBSD 开发之路有很多条"、"我更多专注在" → "我更专注于"、补全课程主讲人 Marshall Kirk McKusick、修正 "George Neville-Neil" → "George V. Neville-Neil"、"事实证明是最有效的方法" → "事实证明这是最有效的方法"、补全 VNET Jails 针对新实现的功能或修复的 bug 的说明、补全源码路径 **src/tests/sys/netpfil**、补全 Kristof 的 YouTube 演讲链接、补全漏译段落 "使用语言服务器协议（LSP）可以大大简化代码理解和导航"、"他们的积累可以" → "他们积累的知识和经验可以"、"虽然不是必须的" → "虽然不是必须的或所期望的"、"是一位 FreeBSD 提交者" → "是 FreeBSD 提交者"、"导航设备测试系统" → "导航设备操作与测试系统"、补全 "这里打个基于网络的比方"、补全漏译 "通往贡献的路径有很多种"、补全 Netlink 实现迁移说明 "（伴随现有工具的迁移工作）"、补全 VPP 全称 "Vector Packet Processing"、补全漏译段落 "每篇文章都不是涵盖所有细节..."）
  - 校对《CHERIoT》（前期已完成）
  - 校对《FreeBSD、Home Assistant 与 rtl_433》（前期已完成）
  - 校对《撰写有效的 Bug 报告》（前期已完成）
  - 校对《实现量子安全网站》（前期已完成）
  - 校对《FreeBSD WiFi 开发第二部分：驱动开发》（前期已完成）
  - 校对《嵌入式 FreeBSD：回顾与展望》（前期已完成）
  - 校对《会议报告：2025 BSDCan》（前期已完成）
  - 校对《读者来信》（添加格式头部：原文链接 + 作者 **Michael W Lucas**、"所以送货卡车之后才到" → "所以邮件在送货卡车之后才到" 补全 it 指代、"没记过任何有用的东西" → "没有记录过任何有用的东西"、修复损坏的邮箱链接 `[letters@freebsdjournal.](mailto:letters@freebsdjournal.org)org` → `<letters@freebsdjournal.org>`、作者署名加粗）
  - 英文原文已归档至 en/2025-789-embedded-2/（全部 11 篇）
- 2026.7.9
  - 校对 2022-0102 期（软件与系统管理）全部 10 篇文章
  - 校对《基金会来信》（`- 原文链接` → `- 原文`、作者行加粗、`贡献新 port` → `贡献新 Port`、`向 ports 贡献` → `向 Ports 贡献`、`同样主题下` → `类似地`、签名块加空行）
  - 校对《活动日历》（补全缺失 URL：SCALE、FreeBSD Fridays、Office Hours、Open Source 101 各自链接、调整段落顺序与英文原文一致、`- 原文链接` → `- 原文`）
  - 校对《为 FreeBSD Ports 做贡献》（`- 原文链接` → `- 原文`、多处小写 ports 改为 Ports："从 ports 构建" → "从 Ports 构建"、"自己编译 ports" → "自己编译 Ports"、"因为 ports 使得" → "因为 Ports 使得"、"为 FreeBSD ports 开发" → "为 FreeBSD Ports 开发"、"折腾 FreeBSD ports" → "折腾 FreeBSD Ports"、"ports 提交者" → "Ports 提交者"、"ports 补丁" → "Ports 补丁"、"ports 树" → "Ports 树"）
  - 校对《git-arc》（`- 原文链接` → `- 原文`、"创建或更新 port" → "创建或更新 Port"、"为树贡献新 port" → "为树贡献新 Port"、"扫描请求的 port 列表" → "扫描请求的 Port 列表"、"创建新 port" → "创建新 Port"、`<revision_id>` → `<revision>` 与代码块一致）
  - 校对《CBSD》（`- 原文链接` → `- 原文`）
  - 校对《将 OpenBSD 的 pf syncookie 代码移植到 FreeBSD 的 pf》（`- 原文链接` → `- 原文`）
  - 校对《进行中的工作/征求反馈：mkjail》（`- 原文链接` → `- 原文`、删除文末 PAM Mastery 广告块 PDF 残留）
  - 校对《书评：编程智慧》（`- 原文链接` → `- 原文`、日文引言翻译为中文 "去年 の 癡僧..." → "去年，一位愚僧。今年，依然如故。"、"良寛大愚" → "良宽大愚" 日文汉字转简体中文、`**PP BENEDICT REUSCHLING**` → `**BENEDICT REUSCHLING**` 删除 PDF 残留的专栏签名 PP）
  - 校对《会议报告：EuroBSDCon 2021》（`- 原文链接` → `- 原文`、删除 PDF 侧栏文本残留两处 "通常，EuroBSDCon 是一场线下活动，" 和 "但 COVID 疫情改变了规则。"、ports→Ports 首字母大写 2 处）
  - 校对《读者来信》（`- 原文链接` → `- 原文`、URL 修正 letters.pdf→JanFeb_letters.pdf、作者格式标准化为 `- 作者：**MICHAEL W LUCAS**`）
  - 英文原文已归档至 en/2022-0102-software-and-systems-management/
- 2026.7.9
  - 校对 2021-1112 期（存储）全部 8 篇文章
  - 校对《基金会来信》（添加原文链接 + 作者行、简化 "度过一个愉快的假期" → "假期愉快"、修正 "在这个又一个" 冗余、改 "享受了" 为 "喜欢"）
  - 校对《活动日历》（添加原文链接 + 作者行、去内联作者、改 "加入 FreeBSD 社区成员参加" 为 "与 FreeBSD 社区成员一起参加"）
  - 校对《开放通道 SSD》（原文链接文本 "Open Channel 固态硬盘" → "Open Channel SSD"、**sys/dev/nvme** 路径加粗、"实时反馈" → "主动反馈"、**lightnvm/control** 路径加粗、"划分并创建目标" → "划分并行单元并创建目标"、简化冗余缓存描述、"接下来" → "又一次"）
  - 校对《构建 FreeBSD 社区》（"FreeBSD 是个开源社区" → "FreeBSD 是一个开源社区"、"友好的小型技术会议" → "Friendly Wee Tech Conference"、"BSD 聚焦事件" → "BSD 主题活动"、"一同玩耍" → "一起钻研技术"、"在疫情爆发前" → "在疫情袭来之际"、"基于工作冒险的" → "基于 WorkAdventure 的"、"心理上要有准备接受失落" → "做好心理准备接受失望"、"一场自我肯定的赌注" → "对自尊心的考验"、"回顾着我曾经参与组织的日子" → "人们讲述着我参与组织的那天的故事"）
  - 校对《与完美操作系统同行 27 年》（ports→Ports 首字母大写、jail→Jail 首字母大写、Shell→shell、"更容易被记录和文档化" → "更容易文档化"、"待我离开公司" → "我离开公司后"、FreeBSD jail→FreeBSD Jail、FreeBSD ports→FreeBSD Ports、"更新一个包" → "更新包"、句子语序调整、"以及" → "、"、"进行日志记录" → "记录日志"、补全 "我在 FreeBSD 上的常规测试"、"两十年前" → "二十年前"、"图形功能" → "图形界面"、"待我再次拥有" → "一旦我再次拥有"、"跟踪 bug" → "关注 bug 跟踪系统"、补全 "关于 sudo 和 syslog-ng 的演讲"、"PPC 和 ARM" → "PPC 或 ARM"）
  - 校对《进行中的工作/征求反馈：OccamBSD》（原文链接文本改为英文、"本期" → "首期"、"无论这些功能" → "无论其"、jail→Jail、"和...以及" → "、"、"提供了一个关于...的一瞥" → "让人一窥"、"一个独特的机会" → "独特的机会"、"应该从哪里开始的地方" → "可以说应该开始的地方"、"一次很有价值的练习" → "有价值的练习"、"一个极简的系统实例" → "极简系统的实例"、"一个更小的学习环境" → "更小的学习环境"、"FreeBSD 基础的项目" → "基于 FreeBSD 的项目"）
  - 校对《通过 iSCSI 导入 ZFS ZIL》（原文链接加冒号、"适应 ARC" → "放入 ARC"、"待我们开始" → "一旦我们开始"、**/etc/ctl.conf** 等路径加粗、补全 "要么"、"ZIL 会确认" → "ZIL 会向应用程序（数据库）确认"、"集成问题" → "集成有多么糟糕"、"只要时间问题" → "这只是时间问题"、"缺失的 ZIL 设备挂载" → "带有缺失 ZIL 设备的池挂载"、"待完成" → "完成后"、`zpool status` 反引号、"应该休息" → "本该睡觉"、`net/ceph14` 等命令反引号、**volumes/ssdvolume** 路径加粗、`--id` 等选项反引号、**/dev/ggate0** 路径加粗、"zfs 发送" → "`zfs send`"、"衡量性能丧失的地方" → "测量性能损失发生的位置"、"记录每一步" → "为自己和同事记录每一步"、"教授...课程给本科生" → "为本科生教授...课程"）
  - 校对《读者来信》（作者格式标准化为 `- 作者：**Michael W Lucas**`、"以及" → "、"）
  - 英文原文已归档至 en/2021-1112-storage/
- 2026.7.9
  - 校对 2021-0910 期（FreeBSD 开发）全部 7 篇文章
  - 校对《基金会来信》（添加格式头部：原文链接 + 作者）
  - 校对《活动日历》（格式头部从内联改为标准格式）
  - 校对《FreeBSD 代码审查与 git-arc》（路径加粗 tools/tools/git 和 /usr/local/bin、jq 链接补全、"待提交的审查" → "候选提交" 误译修正）
  - 校对《如何为 FreeBSD 实现简单的 USB 驱动程序》（补译 2 段漏译正文、清单标题统一为 "清单"、清单 10/11 标题误复制修正、"KMOD 调试工具" → "KMOD 变量" 误译修正、路径加粗）
  - 校对《内核开发技巧》（SoC 误译修正 "掌中宝般的小型系统" → "掌心大小的 SoC"、"待从" 误译修正、万能动词 "进行" 多处修正、"加快构建时间" → "缩短构建时间" 搭配错误修正、路径加粗 /tmp/kernel、/boot/loader.conf、/etc/rc.local、tools/test/stress2 等、转义字符 \${SRCDIR} 加粗、"提供一个第二个" → "提供第二个" 冗余修正等，共 21 处修改）
  - 校对《程序员编程杂谈》（ports→Ports 首字母大写、"三角象限" → "德尔塔象限" delta quadrant 误译修正）
  - 校对《读者来信》（添加格式头部：原文链接 + 作者、作者署名 MICHAEL W LUCAS 加粗）
  - 英文原文已归档至 en/2021-0910-freebsd-development/
- 2026.7.9
  - 校对 2021-0708 期（桌面/无线网）全部 9 篇文章
  - 校对《基金会来信》（补译 "recent"、添加作者元数据）
  - 校对《活动日历》（作者元数据格式规范）
  - 校对《通往 FreeBSD 桌面的直接路径》（误加 "之一" 删除、误加 "可能" 删除）
  - 校对《FreeBSD 13 中的 HID 支持》（"later in 2000" 误译修正、驱动名 cons→hcons、漏译 game controllers 补全、item 误译修正）
  - 校对《FreeBSD 上的 Panfrost 驱动》（tiling/tiler/tile 混淆修正、Vulcan→Vulkan、缺陷 → 怪癖、路径加粗、补冒号、FDT 语序修正、您 → 你）
  - 校对《用 Git 更新 FreeBSD》（您 → 你 3 处、补译漏译 -CURRENT、语序修正、URL 拼写修正 gitstash→git-stash 和 gitmerge→git-merge、修复重复代码块）
  - 校对《FreeBSD 的新面孔》（补译漏译句 "我在 Linux 上曾用过一段时间"、作者名加粗）
  - 校对《想给你的桌面加点佐料？》（翻译质量高，逐段对照后无需修改）
  - 校对《读者来信》（作者署名 MICHAEL W LUCAS 加粗，与本 issue 其他文章格式一致）
  - 英文原文已归档至 en/2021-0708-desktop-wireless/
- 2026.7.9
  - 校对 2021-0506 期（安全）全部 8 篇文章
  - 校对《基金会来信》
  - 校对《活动日历》
  - 校对《提升 FreeBSD 安全性的七种方法》
  - 校对《copyinout 框架》（清单标题格式修正、ABIs→ABI、PDF 残留 stray 代码块删除、拷贝 → 复制、一个 XX 删除、已字删除等）
  - 校对《使用 TLS 改善 NFS 安全性》（host/@REALM 补全、一个 XX 删除、进行万能动词删除、待完成 → 完成后误译修正、POSIX 用户凭证空括号补全、路径加粗等）
  - 校对《Capsicum 案例研究：Got》（一个 XX 删除、因此冗余删除、隐性 → 隐蔽、为其使用 → 供其使用、精细 → 微妙、/tmp 加粗、文件路径加粗、1Capsicum helpers` typo 修复、黑客操作 → 拼凑、AT_FDCWD 反引号等）
  - 校对《对 Jail 进行安全扫描》（以及 → 和、命令反引号、/tmp 和 /var 加粗、家庭目录 → 主目录误译修正、导致问题或阻止工作 → 导致或避免问题、/etc/login.conf 加粗等）
  - 校对《读者来信》（签名补全 "为勒索软件"，匹配英文 TBMfR 缩写）
  - 英文原文已归档至 en/2021-0506-security/
- 2026.7.9
  - 校对 2021-0304 期（FreeBSD 13.0）全部 10 篇文章
  - 校对《基金会来信》
  - 校对《活动日历》
  - 校对《展望未来》（作者简介格式统一）
  - 校对《FreeBSD 13 工具链》（作者简介格式统一）
  - 校对《FreeBSD 13 中的新加载器》（路径加粗、teken 译名修正、多处欧化汉语修正）
  - 校对《TCP Cubic 准备起飞》（作者元数据去加粗、误译修正 running these numbers/aggression、多处欧化修正）
  - 校对《OpenZFS 中的 Zstandard 压缩》（作者元数据去加粗、量词删除、万能动词删除、命令行参数格式修复、术语统一包 →Port）
  - 校对《会议报告：FreeBSD 供应商峰会》（作者元数据去加粗、误译 update→ 工作汇报、被动句改主动、个别视频 → 各场视频）
  - 校对《Git 不够吗？》（作者元数据去加粗、补译漏译专栏引言、习语 rolling them back 修正、多处欧化修正）
  - 校对《读者来信》（补加缺失元数据头部、补译 incorruptible/tantrum/meat machine、误译修正）
  - 英文原文已归档至 en/2021-0304-freebsd-13-0/
  - 全部作者元数据与文末简介统一为不加粗格式（参照 2023-0708 期规范）
- 2026.7.9
  - 三工具全书清理（AutoCorrect、md-padding@latest、markdownlint）
  - markdownlint：680 个 .md 文件检查，0 违规
  - AutoCorrect：121 条建议逐项审核，23 条采纳（CJK-Latin 加空格，如 "Ports 中" → "Ports 中"），1 条特殊修复（FOSDEM 括号位置），97 条拒绝（全角标点/连字符复合词/书名号/脚注标记/CLAUDE.md 表格）
  - md-padding：784 条建议逐项审核，全部拒绝（237 条引号两侧加空格、69 条代码内加空格、4 条 HTML sup 标签、2 条脚注标记、1 条 ^W 修辞符号、其余为标点/代码内容修改误报）
  - 修改涉及 16 个文件，23 处采纳修改 + 1 处特殊修复
  - 总复核：重新运行三工具验证，markdownlint 0 违规、AutoCorrect 99 条建议均为已拒绝类型、md-padding 183 文件 +784/-765 均为已拒绝误报
  - 全部采纳均使用 Edit 工具逐个手动修改，无 --fix、无批量接受
- 2026.7.9
  - 校对 2021-0102 期（案例研究）全部 9 篇文章
  - 校对《基金会来信》（无需修改）
  - 校对《活动日历》（1 处语法修正）
  - 校对《Tarsnap 的 FreeBSD 集群》（6 处修正，含漏译补全、因果关系颠倒、弯引号、官方称号误译）
  - 校对《BALLY WULFF》（3 处修正，含万能动词、误译、时态错误）
  - 校对《Netflix Open Connect》（3 处修正，含漏译整段引言、语序混乱）
  - 校对《FreeBSD 的新面孔》（1 处译者注格式修正）
  - 校对《写作学者的 FreeBSD》（6 处修正，含译者注格式、句子结构、指代补全、之一滥用、术语一致性）
  - 校对《在世界之巅》（1 处术语一致性修正）
  - 校对《读者来信》（5 处段落拆分，恢复原文喜剧节奏）
  - 英文原文已归档至 en/2021-0102-case-studies/
- 2026.7.9
  - 校对 2023-0708 期（容器与云）全部 9 篇文章
  - 校对《基金会来信》（3 处欧化修正）
  - 校对《悼念：Hans Petter Selasky》（13 处修正）
  - 校对《活动日历》（1 处格式修正）
  - 校对《在 Firecracker 上的 FreeBSD》（2 处修正）
  - 校对《使用 pot 和 nomad 管理 Jail》（5 处修正，含 1 处漏译补全）
  - 校对《会议报告：C 与 BSD 正如拉丁语与我们——一位神学家的旅程》（17 处修正）
  - 校对《抒怀之旅：与 Doug Rabson 的访谈》（约 45 处修正）
  - 校对《基于 Jail 的广告拦截教程》（15 处修正）
  - 校对《我们收到的来信》（9 处修正）
  - 英文原文已归档至 en/2023-0708-containers-and-cloud/
- 2026.7.8
  - 校对 2023-0910 期（Ports and Packages）全部 8 篇文章
  - 校对《基金会来信》
  - 校对《活动日历》
  - 校对《回忆录：与 Warner Losh（@imp）的访谈》
  - 校对《在你自己的仓库中定制 Poudriere 源》
  - 校对《Wazuh 和 MITRE Caldera 在 FreeBSD Jail 中的使用》
  - 校对《PEP 517》
  - 校对《CCCamp 2023 旅行报告》
  - 校对《读者来信》
  - 归档英文原文至 en/2023-0910-ports-and-packages/
- 2024.11.16 校对《实用软件：开发定制 Ansible 模块》
- 2024.11.15
  - 校对《TCP LRO 简介》
  - 校对《TCP/IP 历险记：TCP BBLog》
  - 校对《FreeBSD 中的 RACK 栈和替代 TCP 栈》
  - 校对《FreeBSD 14 中有关 TCP 的更新》
  - 校对《FreeBSD 中的 NVMe-oF》
  - 校对《使用 ZFS 原生加密保护数据》
  - 校对《嵌入式 FreeBSD：打造自己的镜像》
  - 校对《基于 Samba 的时间机器备份》
  - 校对《从零开始的 ZFS 镜像及 makefs -t zfs》
  - 校对《if_ovpn 还是 OpenVPN》
- 2024.11.14
  - 校对《FreeBSD 与 KDE 持续集成（CI）》
  - 校对《实用软件：使用 Zabbix 监控主机》
  - 校对《BATMAN：更优的可移动热点网络方式》
  - 校对《FreeBSD 接口 API（IfAPI）》
  - 校对《FreeBSD 内核开发工作流程》
  - 校对《更现代的内核调试工具》
  - 校对《配置自己的 VPN——内置 FreeBSD、Wireguard、IPv6 和广告拦截（基于 FreeBSD）》
  - 校对《SR-IOV 已成为 FreeBSD 的重要功能》
  - 校对《FreeBSD iSCSI 入门》
- 2024.11.10
  - 校对《新的 Port 提交者：oel Bodenmann (<jbo@freebsd.org>)》
  - 重新机器翻译 2024-0708、2024-0506、2024-0102、2024-0304、2023-1112
  - 校对《现在用 Webhook 触发我》
- 2024.8.16 校对《提升 Git 使用体验》、重命名为“期刊”，杂志不符合原意。
- 2024.8.15 校对《嵌入式 FreeBSD 面包板》
- 2024.8.14 校对《2024 年 5-6 月来信》
- 2024.8.12 校对《Hashicorp Vault》、《在 GitHub 上向 FreeBSD 提交 PR》
- 2024.7.30 校对《rdist》
- 2024.7.29 校对《基本系统中的 mfsBSD》
- 2024.7.9 机器翻译 2024-0506、2024-0102、2024-0304、2023-1112。校对《悼念 Mike Karels》
