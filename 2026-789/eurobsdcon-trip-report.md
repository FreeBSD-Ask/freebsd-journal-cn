# EuroBSDCon 参会报告

- 原文：[EuroBSDCon Trip Report](https://freebsdfoundation.org/our-work/journal/browser-based-edition/production-deployments/eurobsdcon-trip-report/)
- 作者：**Federico Angelilli**

## 在比利时布鲁塞尔的 EuroBSDCon '26 演讲，2026 年 9 月

![EuroBSDCon 2026](../png/2026-789/eurobsdcon-trip-report-01.jpg)

今年我有幸参加了 FreeBSD 项目的谷歌 Summer of Code。每年夏天，谷歌都会赞助这项活动，把学生与开源项目的导师配对。学生为项目工作几周（我这里是 12 周），然后获得一笔津贴作为回报。

我偶然得知这个机会。我喜欢做底层内核编程，选择 FreeBSD 项目就显得很自然。我的提案“FreeBSD 内核的实时补丁”获批后，我工作了三个月，做出该子系统及相关工具的第一版。我的导师 Bojan Novkovic 和 Mateusz Piotrowski 建议我参加 [EuroBSDCon](https://2026.eurobsdcon.org/)，并邀请我去[开发者峰会](https://wiki.freebsd.org/DevSummit/202609)，在那里我可以把自己的工作展示给其他开发者，收集反馈来改进。

我决定听从建议。因为还是学生，我向基金会申请了差旅补助，他们慷慨批准了。今年的活动持续五天（9 月 9 日至 13 日），头两天是 FreeBSD 开发者峰会，一天用于教程，之后才是正式会议。地点选在布鲁塞尔这座可爱城市的 VUB 校区，此前我只去过一次。往返扎芬特姆的布鲁塞尔机场都很方便，我找的住处离会场只有 2 公里。

我已与开发者峰会组织者 Benedict Reuschling 确认了演讲安排。出乎意料的是，我拿到了第一天 10:30 的第一场演讲。结果这反倒成了好事，我很容易就破了冰。紧张了几分钟后，我顺利地讲了下去。所幸大家都很友善，提出了有用的反馈和值得思考的问题。起初我很担心资深开发者会不喜欢我的工作。我的顾虑大概来自其他圈子：在那些地方，年轻人或外来者的贡献一旦碰到关键组件，就会被看轻。然而在 FreeBSD 社区，我完全没见到这种情况，这一点我真的很喜欢。相反，我立刻收到了很好的问题和反馈，就像你会给“同行”开发者的那种提问和反馈。例如，markj@ 问如何把安全公告的补丁作为实时补丁模块应用，看看将来能否这样部署。

我的场次结束后，我继续听了当天的其他演讲。我有很多机会与许多与会者见面交谈：Robert Clausecker、Olivier Certner、Aymeric Wibo、Kyle Evans、Mark Johnston、Kristien Nielsen、Christos Longro、Charlie Li，仅举几例。总的来说，我的实时补丁工作反响相当不错，这让我很受鼓舞。

第二天我继续听演讲。我特别喜欢 olce@ 关于调度器改进的那场。我和同为年轻与会者的 George（Polarian）和 Goran 聊了不少。在会议上还见到几位意大利同胞，比如 Vanja Cvelbar、Toni Tiveron 和 Stefano Marinelli，我很高兴。我与 Eirik Overby 聊得很好，他带了几台老式计算机来，其中包括一台 486。后来他还邀请我和他以及几位 Entersekt 的同事共进晚餐。

第三天上午，我听了几场 EuroBhyveCon 的演讲。下午，我跟了 Mateusz 的 [Ports Any% Speedrun 教程](https://events.eurobsdcon.org/2026/talk/KHHBZE/)。这一天以一顿美妙的晚餐收尾，Aymeric 在当地一家餐厅为我和其他年轻与会者做了安排。在那里，我还有幸与 Kirk McKusik 和 Eric Allman 同桌用餐。

周六是正式会议的第一天。当天我听了以下演讲：

- 那晚，我的 142 台服务器升上了云。物理意义上。（Stefano Marinelli）
- 现代异构系统的运行时重优化（gnn@）
- BSD 作为日本全国半导体教育的基础平台（Hiroki Sato）
- 生产环境中的基本系统软件包：实用概览（Lukas Engelhardt）

当晚的社交活动在城郊的非洲博物馆举行。我们乘坐一辆漂亮的老式有轨电车前往。食物、伙伴和活动地点都让我非常享受。

周日是活动的最后一天，相当忙碌。上午 Pontus Stenetorp 组织了一场小抽奖，我竟然赢了一套 nRF52 开发套件。当天我参加的场次有：

- bhyve 管理程序中的热插拔历险（Bojan）
- 用 CHERI 为 BSD 带来内存安全（Brook Davis）
- ELKE——加密且可爱的 Kage 环境，基于 FreeBSD（Vinícius）
- 跟上 Ports 中基于语言的打包系统（尤其是 Python）（Charlie Li）

我还参加了为大会收尾的最后一场活动，其中包括传统的失物拍卖。

最终，我从这次会议中学到了很多，许多东西难以言表。但我要说：这个社区虽然相对不大，却十分珍贵，必须守护。对所有同学，我想说：一定要来参加会议，哪怕你不是 BSD“专家”。我交谈过的每个人都十分友善，乐于帮助你融入社区。

再次感谢 FreeBSD 基金会赞助我参加自己的第一场 BSD 会议。——Federico Angelilli

---

**Federico Angelilli** 是意大利学生，目前正在罗马大学（Sapienza）完成计算机工程学士学位。他热衷于操作系统、系统编程，以及为开源社区做贡献。
