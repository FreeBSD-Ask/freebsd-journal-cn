# Michael W. Lucas《Absolute FreeBSD》（第 3 版）：一位学者的书评

- 原文：[Michael W. Lucas's Absolute FreeBSD (3rd Edition): A Scholar's Review](https://freebsdfoundation.org/our-work/journal/browser-based-edition/desktop-wireless/book-review/)
- 作者：**Corey J. Stephan**

在《Absolute FreeBSD: The Complete Guide to FreeBSD》（第 3 版）的倒数第二页，Michael Lucas 给出了一个建议：初来乍到的人要想在这个操作系统里找到自己能贡献的位置，最好的办法是回答一个简单问题——“你是做什么的？”我的答案同样简单：像 Lucas 先生一样，我做研究、写作、教非虚构类课程，只不过我是历史学者，而非系统管理员。这么说来，我为《FreeBSD Journal》写的第二篇稿子是一篇书评，评的是 Lucas 这本 617 页的操作系统指南——正是它把形形色色的极客聚到一起，倒也算恰当。

即便作为一个典型爱挑刺的学者，我也很难对《Absolute FreeBSD》说出什么负面评价。唯一比较要紧的一点，是它的副标题“The Complete Guide to FreeBSD”。这本书并不缺什么；恰恰相反，作为面向系统管理员的指南，它该有的内容都有。不过在看来，一本该操作系统的“完全指南”应当包含若干章讲桌面使用。更何况，FreeBSD 在传统服务器与桌面环境之外的用例正在增多。Pine64 和树莓派基金会出品的低功耗单板 ARM 计算机，往往是业余爱好者接触类 Unix 操作系统的第一个入口。若能在书中提上一笔这些非系统管理员的新手“Beastie”通常会走上的路径，对《Absolute FreeBSD》的第四版会大有裨益。

当然，“某某本该写上某某”是对他人已出版作品最廉价的批评，而这也是我对《Absolute FreeBSD》唯一的批评——这本身就预告了我的总体评价。《Absolute FreeBSD》是一项宏大的教学成就，对 Lucas 本人如此，对整个 FreeBSD 项目亦然。617 页的每一个字我都读了。尤其是在前几章，我好几次难以把书放回书架、回去处理工作或家事。

《Absolute FreeBSD》的成功与它在技术上是否正确关系不大。对任何已出版的非虚构作品，准确只是可接受的最低标准。《Absolute FreeBSD》已是第 3 版，出版方专营计算机科学图书，还有四位 FreeBSD 名家的推荐：Marshall Kirk McKusick、John Baldwin、Benno Rice 和 George V. Neville-Neil。它的事实可靠性不言自明。可是没人会（也不该）坐下来通读《FreeBSD Handbook》——可靠，却严格实用、百科式。《Absolute FreeBSD》则不同，它有一股活泼的个性，读起来实在愉快。

那位让我妻子（推理小说迷）和我（极客）在约会之夜并排读《git commit murder》时双双发笑的 Michael Lucas，把叙事本领倾注进这本书：它不是干巴巴的参考书，而是一本生动如故事的指南。《Absolute FreeBSD》之所以出色，是因为作者骨子里是个小说家。

在引言里，Lucas 说他希望《Absolute FreeBSD》被“从头到尾读一遍”。他带着读者一步步动手学习，要求真的安装并使用这个操作系统。就我自己的学习而言，我在自组的（AMD64）桌面上装了带 ZFS 的 FreeBSD，又在（ARM）树莓派 4 上装了用 UFS 的 FreeBSD，因此书中布置的练习大多能做完（至少做到“y/n”提示那一步）。

《Absolute FreeBSD》最重要的章节是第一章、第二章和最后一章（第二十四章）。第一章讲如何利用各种渠道求助：手册页、FreeBSD Handbook、最适合初学者的邮件列表，以及 FreeBSD 论坛。除了听从 Lucas 的建议加入 #freebsd-questions 和 #freebsd-security-notifications，我还加入了 #freebsd-arm，在树莓派 4 获得 13.0-RELEASE 官方支持之前，就在那里学会了怎么在它上面跑 FreeBSD。多年使用其它操作系统，把我“训练”成一有风吹草动就打开最爱的搜索引擎；Lucas 揭示了更好的办法——FreeBSD 用户的办法，通常从 `man` 加上你要查的名字开始。第二章讲如何规划一次新的安装。从 EFI 到 swap，Lucas 保持着一种体贴的简洁，让最令人生畏的任务也能轻松完成。最后一章讲 FreeBSD 崩溃或其它故障时怎么办，包括如何提交有用的缺陷报告。

《Absolute FreeBSD》的主体从第 3 章贯穿到第 23 章。大学的数学、哲学、解剖学课程各有其内在递进，《Absolute FreeBSD》同样是一门井然有序、自成一体的课程。从安装（第 3 章）、启动（第 4 章）、备份（第 5 章）、内核配置（第 6 章），到高级安全（第 19 章）、系统监控（第 21 章），它一路向前，毫不松劲。

然而在这趟旅程中，Lucas 展现出的分寸感让练习做起来比预想的更有趣。《Absolute FreeBSD》全面而不压人，细致而不晦涩。Lucas 那种令人耳目一新的天赋，一部分在于他知道什么不该写。我太熟悉那种五百页的学术专著了：出版前本该压缩到两百页（哪怕一百页）。Lucas 从不东拉西扯，也不拿多余的事实把版面灌满。第一版我没读过——No Starch Press 出它的时候，我还小得没资格拥有自己的电脑（如今我已结婚生子，正在读博）——但这第 3 版仍让我觉得是精心修订的成果：既因为它的生命跨越了二十年，也因为它没有一句废话。

《Absolute FreeBSD》的枢纽悄悄出现在第 14 章“探索 **/etc**”。正文中这一章之前的部分（第 3 至 13 章）都在讲如何让 FreeBSD 跑起来；这一章之后的部分，则讲如何让东西在 FreeBSD 里面跑起来。于是“探索 **/etc**”成了全书两半之间的歇脚处，帮学生停下来回味已学的一切，同时展示如何配置 FreeBSD 的许多关键设置。当我逐个打开 **/etc** 下的目录及对应的手册页，才体会到：在这位 Lucas 所称“原初 Unix”的后裔里，几乎每个文件都有自己的合乎逻辑的位置。

尽管 Lucas 面向的是信息技术从业者，我敢说《Absolute FreeBSD》真正的读者是各类计算机极客。对自由开源软件和/或类 Unix 操作系统只有淡淡兴趣的人，大概应当避开这本费劲的指南，乃至避开 FreeBSD 本身（日常使用的话，Ubuntu GNU/Linux 挺好）。但对我这样热爱计算机、崇尚软件自由的纯粹派来说，学会让整个操作系统听命于自己，是极有回报的事。翻开《Absolute FreeBSD》之前，我已装过多年电脑、在类 Unix 系统里摸爬滚打，却从未受过正规的 IT 训练。如今，`rc.conf` 是干什么的、单用户模式究竟是什么，我再也忘不掉；我还学到许多能迁移到日常工作中的技能。无论专业人士还是业余爱好者，《Absolute FreeBSD》都能带来一段妙趣横生的学习经历。妙趣横生？Lucas 的俏皮机智贯穿全书。

---

**Corey Stephan** 是威斯康星州密尔沃基马凯特大学神学系的博士候选人，专攻历史神学。他自豪地只用自由开源软件工具辅助自己研究基督教神学史。个人网站是 coreystephan.com。
