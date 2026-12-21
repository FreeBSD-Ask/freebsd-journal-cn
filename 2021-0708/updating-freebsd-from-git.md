# 用 Git 更新 FreeBSD

- 原文：[Updating FreeBSD from Git](https://freebsdfoundation.org/wp-content/uploads/2021/08/Updating-FreeBSD-From-Git.pdf)
- 作者：**Drew Gurkowski**

随着 FreeBSD 从 Subversion 迁移到 Git 的工作持续推进，从源代码更新 FreeBSD 的机制也做了相应调整。本指南介绍如何从 Git 获取源代码、更新源代码，以及如何对源代码进行二分查找，目的是向普通用户介绍这套新的操作机制。

## 1. 保持 FreeBSD 源代码树的最新状态

首先，必须下载源代码树。这其实很简单。第一步：克隆源代码树，这会下载整个源代码树。下载有两种方式。默认情况下，Git 会执行完整克隆，这符合大多数人的需求。不过，有时你可能希望改用浅克隆。

### 1.1 分支名称

新 Git 仓库中的分支名称与 Subversion 中的名称类似。稳定分支的名称是 stable/X，其中 X 是主版本号（如 12 或 13）。新仓库中 -CURRENT 的开发分支是 main。

注意：如果省略下面的 `-b` 分支选项，默认分支就是 main。

### 1.2 仓库

- 面向公众的官方地理分布式镜像是 git.FreeBSD.org，访问 URL 为：<https://git.freebsd.org/src.git>
- 该仓库也可以通过 SSH 访问：`ssh://anongit@git.freebsd.org/src.git`
- 还有几个官方维护的外部镜像，列表可在 <https://docs.freebsd.org/en/books/handbook/mirrors/#external-mirrors> 查找
- 如果使用 Web 浏览器查看内容，可以通过 cgit Web 界面访问：<https://cgit.freebsd.org/src>
- 还有一个旧的实验性 GitHub 仓库，位于 <https://github.com/freebsd/freebsd-legacy/>（以前是 <https://github.com/freebsd/freebsd>），与新的 Git 仓库类似。然而，该 GitHub 仓库中有大量错误，因此当我们迁移到以 Git 仓库作为项目的权威来源时，不得不重新生成导出。

新旧仓库的哈希值并不相同。要从旧仓库迁移到新仓库，请参阅 <https://github.com/freebsd/freebsd-legacy/commit/de1aa3dab23c06fec962a14da3e7b4755c5880cf>

在以下命令中，使用你选择的仓库替换 `$URL`。

#### 1.2.1 从 Ports/Pkg 安装 git

在克隆源代码树之前，需要先安装 git。最简单的安装方法是通过包管理器：

```sh
# pkg install git
```

还有 git-lite 和 git-tiny 两个仅包含基本依赖的包。这些包足以执行本文中的命令。

#### 1.2.2 完整克隆

完整克隆会拉取整个源代码树以及所有的历史记录和分支。这是最简单的方法。它还允许你使用 git 的 worktree 功能，将所有活动的分支检出到不同的目录中，但只保留一个仓库副本。

```sh
% git clone $URL -b branch [dir]
```

这是完整克隆的命令。`branch` 应该是 1.1 节中列出的分支之一；如果省略，则使用仓库的默认分支 main。`dir` 是可选目录，用来放置克隆的内容（默认是所克隆仓库的名称，即 `src`）。例如：

```sh
% git clone https://git.freebsd.org/src.git
```

如果你对历史感兴趣、打算在本地做修改，或计划在多个分支上工作，那么你应该使用完整克隆。它也最容易保持最新。如果你对历史感兴趣，但只在一个分支上工作且空间有限，也可以使用 `--single-branch` 只下载一个分支（不过有些合并提交不会引用合并来源分支，这对关心详细历史的用户可能很重要）。

#### 1.2.3 浅克隆

浅克隆仅复制最新的代码，而没有或仅有少量历史记录。当你需要构建 FreeBSD 的特定修订版本，或者刚刚开始并计划更全面地跟踪源代码树时，浅克隆非常有用。你也可以用它来限制历史记录，仅包含若干个修订版本。

```sh
% git clone -b branch --depth 1 $URL [dir]
```

使用默认分支的示例如下：

```sh
% git clone --depth 1 https://git.freebsd.org/src.git
```

这会克隆仓库，但只包含仓库中的最新修订版。其余的历史记录不会被下载。如果你以后改变主意，可以使用 `git fetch --unshallow` 来获取完整的历史记录。

## 2. 从源代码构建和更新

克隆 FreeBSD 仓库后，下一步是从源代码构建。构建过程相对没有变化，仍然使用 make 和 install。Git 提供了 `git pull` 和 `git checkout`，用来更新和选择特定的分支或修订版本。

### 2.1 从源代码构建

可以按照手册中的说明构建，例如：

```sh
% cd src
% make buildworld
% make buildkernel
% make installkernel
% make installworld
```

注意，你可以给 make 指定 `-j`，利用并行来加速构建。

### 2.2 从源代码更新

以下命令将更新两种类型的源代码树。它会拉取上次更新以来的所有修订版本。

```sh
% git pull --ff-only
```

这将更新源代码树。在 git 中，快进合并是指只需要设置新的分支指针，而无需重新创建提交。始终执行快进合并/拉取，可以确保你的副本与 FreeBSD 树完全一致。如果你想维护本地补丁，这一点非常重要。

见下文了解如何管理本地更改。最简单的方式是使用：

```sh
% git pull --autostash
```

不过还有更精细的选项可用。

### 2.3 选择特定的修订版

在 git 中，`git checkout` 命令不仅可以用于切换分支，也可以用于检出特定的修订版本。git 的修订版是长哈希值，而不是顺序编号。

当你检出特定的修订版时，只需在命令行中指定你想要的哈希值（`git log` 命令可以帮你确定该用哪个哈希值）：

```sh
% git checkout 08b8197a74
```

然而，与许多 git 操作一样，这并不像看起来那么简单。你将看到类似以下的消息：

```c
Note: checking out '08b8197a742a96964d2924391bf9fdfeb788865d'.
You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by performing another checkout.
If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -b with the checkout command again. Example:
git checkout -b <new-branch-name>
HEAD is now at 08b8197a742a hook gpiokeys.4 to the build
```

其中最后一行由你正在检出的哈希和该修订版提交消息的第一行生成。哈希值也可以缩写。这就是你在不同命令或其输出中会看到长度不同的原因。这些超长哈希往往在若干字符之后便已唯一，具体取决于仓库的大小，因此 git 允许缩写，只是在向用户显示时不太一致。使用 `git rev-parse --short <full-hash>` 会显示长度足以在仓库中区分的短哈希。目前 FreeBSD 源代码仓库的哈希长度是 12。

## 3. 二分查找/其他注意事项

### 3.1 使用 `git bisect` 进行二分查找

有时候，事情会出错。上一个修订版还能用，但你刚更新的修订版却不行了。开发者可能会要求你使用二分查找来追踪哪个提交导致了回归问题。

如果你读过上一节，可能会想：“我该怎么在这种疯狂的修订号下做二分查找？”那么本节正是为你准备的。如果你没有这么想，但也想进行二分查找，本节同样适合你。

幸运的是，git 提供了 `git bisect` 命令。下面简要介绍它的用法。更多细节，我建议查阅 <https://git-scm.com/docs/git-bisect>。该手册页很好地说明了可能出错的情况、修订版无法构建时该怎么办、想使用 good 和 bad 以外的术语时该怎么办等，这些内容本文都不会涉及。

`git bisect start` 将启动二分查找过程。接下来，你需要指定要遍历的范围。`git bisect good XXXXXX` 会告诉它哪个修订版是好的，`git bisect bad XXXXX` 会告诉它哪个修订版是坏的。坏的修订版几乎总是 HEAD（它是表示你当前检出内容的特殊标签）。好的修订版则是你上一次检出的那个。

顺便提一下：如果你想知道上一次检出的修订版，可以使用 `git reflog`：

```sh
5ef0bd68b515 (HEAD -> master, origin/master, origin/HEAD) HEAD@{0}: pull --ff-only: Fast-forward
a8163e165c5b (upstream/master) HEAD@{1}: checkout: moving from b6fb97efb682994f59b21fe4efb3fcfc0e5b9eeb to master
...
```

这段输出显示，我先把工作树切换到 master 分支（a816...），然后又从上游更新（到 5ef0...）。在这种情况下，坏的修订版是 HEAD（或 5rf0bd68），好的修订版是 a8163e165。从输出中可以看到，`HEAD@{1}` 通常也有效，但如果你在更新之后、发现需要二分查找之前又对 git 树做了其他改动，它就不一定可靠。

回到 `git bisect`。先设置好的修订版，再设置坏的修订版（顺序无关紧要）。设置坏的修订版时，它会给出该过程的一些统计信息：

```sh
% git bisect start
% git bisect good a8163e165c5b
% git bisect bad HEAD
```

```sh
Bisecting: 1722 revisions left to test after this (roughly 11 steps)
[c427b3158fd8225f6afc09e7e6f62326f9e4de7e] Fixup r361997 by balancing parens.
```

然后，你需要构建/安装该修订版。如果它是好的，就输入 `git bisect good`，否则输入 `git bisect bad`。每一步你都会看到类似上面的消息。完成后，把坏的修订版报告给开发者（或者自己修复 bug 并发送补丁）。`git bisect reset` 会结束该过程，带你回到最初的位置（通常是 `main` 的最新提交）。同样，`git-bisect` 手册页（如上链接）在遇到问题或不寻常情况时是很好的参考。

### 3.2 文档和 Ports 考虑事项

文档树是第一个转换为 git 的仓库。该仓库只有一个开发分支 `main`，包含了 [https://www.freebsd.org](https://www.freebsd.org) 和 [https://docs.freebsd.org](https://docs.freebsd.org) 的源代码。

- 仓库 URL 是 [https://git.freebsd.org/doc.git](https://git.freebsd.org/doc.git)
- 该仓库也可以通过 SSH 访问：`ssh://anongit@git.freebsd.org/doc.git`
- 以及 cgit Web 仓库浏览器：[https://cgit.freebsd.org/doc](https://cgit.freebsd.org/doc)

Ports 树的运作方式类似。分支名称不同，仓库位置也不同。

- 仓库 URL 是 [https://git.freebsd.org/ports.git](https://git.freebsd.org/ports.git)
- 该仓库也可以通过 SSH 访问：`ssh://anongit@git.freebsd.org/ports.git`
- 以及 cgit Web 仓库浏览器：[https://cgit.freebsd.org/ports](https://cgit.freebsd.org/ports)

与 Ports 一样，最新的开发分支是 `main`。季度分支的命名与 FreeBSD 的 svn 仓库相同。`pkg` 的最新分支和季度分支都使用它们。

### 3.3 处理本地更改

下面是几个较为深入的话题，面向持续跟踪 FreeBSD 的用户。如果你没有本地更改，可以到此为止（这是最后一节，跳过也无妨）。

有一点对以上所有内容都很重要：所有更改在推送之前都是本地的。与 svn 不同，git 使用分布式模型。对用户来说，大多数情况下差别不大。然而，如果你有本地更改，可以用从 FreeBSD 拉取更改时所用的同一套工具来管理它们。所有未推送的更改都是本地的，可以轻松修改（下文讨论的 `git rebase` 做的就是这件事）。

### 3.4 保留本地更改

保留本地更改（尤其是微小的更改）最简单的方法是使用 `git stash`。在最简单的形式下，你使用 `git stash` 来记录更改（这会将它们推送到堆栈中）。大多数人使用此方法在更新树之前保存更改，正如上面所述。然后，他们使用 `git stash apply` 将更改重新应用到树中。`stash` 是一个更改堆栈，可以用 `git stash list` 查看。`git-stash` 手册页（[https://git-scm.com/docs/git-stash](https://git-scm.com/docs/git-stash)）包含了所有详细信息。

这种方法适合对树做细微调整。当改动不那么琐碎时，最好维护本地分支并进行 rebase。它还与 `git pull` 命令集成：只需在命令行中加上 `--autostash`。

## 4. FreeBSD 分支

### 4.1 保持本地分支

与 Subversion 相比，用 Git 维护本地分支要容易得多。在 Subversion 中，你需要合并提交并解决冲突。这尚可应付，但可能留下错综复杂的历史，以后若要推送到上游，或需要复制时会很困难。Git 也允许合并，但同样存在这些问题。这也是管理分支的一种方式，但灵活性最差。

Git 提供了“rebase”的概念，可以用它避免这些问题。`git rebase` 命令基本上会把所有提交重放到父分支上更新后的位置。本部分简要介绍如何操作，但不涵盖所有情况。

### 4.2 创建分支

假设你想修改 FreeBSD 的 **ls(1)** 命令，使其永远不使用颜色显示。做这个修改有很多原因，但这个例子将以此为基准。FreeBSD 的 **ls(1)** 命令会不时发生变化，你需要处理这些变化。幸运的是，通过 `git rebase`，这通常是自动完成的。

```sh
% cd src
% git checkout main
% git checkout -b no-color-ls
% cd bin/ls
% vi ls.c # 把改动写进去
% git diff # 检查更改
```

```c
diff --git a/bin/ls/ls.c b/bin/ls/ls.c
index 7378268867ef..cfc3f4342531 100644
--- a/bin/ls/ls.c
+++ b/bin/ls/ls.c
@@ -66,6 +66,7 @@ __FBSDID("$FreeBSD$");
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
+#undef COLORLS
#ifdef COLORLS
#include <termcap.h>
#include <signal.h>
```

```sh
% # 看起来没问题，提交修改...
% git commit ls.c
```

提交时，git 会打开编辑器，供你描述所做的更改。填写完毕并保存后，你就在 git 仓库中有了自己的本地分支。像平常一样，按照手册中的说明构建并安装。git 与其他版本控制系统的不同之处在于，你必须明确告诉它使用哪些文件。本例是在 commit 命令行中完成的，但你也可以使用 `git add`，许多更深入的教程都会讲到这一点。

## 5. 更新到新的 FreeBSD 版本

### 5.1 更新到新的 FreeBSD 修订版

当需要引入新修订版时，操作几乎与没有分支时一样。你仍像上面所述那样更新，但更新前和更新后会各多一条命令。以下假设你的树未被修改。开始 rebase 操作时，树必须是干净的，这一点很重要（git 通常要求这样）。

```sh
% git checkout main
% git pull
% git rebase -i main no-color-ls
```

这会打开编辑器，列出所有提交。在这个例子中，不要做任何更改。这通常就是更新基线时要做的事（不过你也可以用 `git rebase` 命令整理分支中的提交）。

完成上述操作后，你就把对 `ls.c` 的提交从 FreeBSD 的旧修订版迁移到了较新的修订版上。

有时会出现合并冲突。没关系，不要慌张。你可以像处理任何其他合并冲突一样处理它们。为了简单起见，我只描述你可能遇到的常见问题。更完整的处理方法见本节末尾的链接。

假设上游大幅转向 terminfo，并更改了选项名称。更新时，你可能会看到类似这样的内容：

```c
Auto-merging bin/ls/ls.c
CONFLICT (content): Merge conflict in bin/ls/ls.c
error: could not apply 646e0f9cda11... no color ls
Resolve all conflicts manually, mark them as resolved with
"git add/rm <conflicted_files>", then run "git rebase --continue".
You can instead skip this commit: run "git rebase --skip".
To abort and get back to the state before "git rebase", run "git rebase --abort".
Could not apply 646e0f9cda11... no color ls
```

这看起来很吓人。如果你打开编辑器，会看到这是典型的三方合并冲突解决方式，你可能在其他源代码管理系统中也见过（其余 `ls.c` 内容已省略）：

```c
<<<<<<< HEAD
#ifdef COLORLS_NEW
#include <terminfo.h>
=======
#undef COLORLS
#ifdef COLORLS
#include <termcap.h>
>>>>>>> 646e0f9cda11... no color ls
```

新代码在前，你的代码在后。正确的修复方法是先在 `#ifdef` 前加上 `#undef COLORLS_NEW`，然后删除旧的更改：

```c
#undef COLORLS_NEW
#ifdef COLORLS_NEW
#include <terminfo.h>
```

保存文件。rebase 中断了，因此你需要完成它：

```c
% git add ls.c
% git rebase --cont
```

这告诉 git：`ls.c` 已更改，并让它继续执行 rebase 操作。由于存在冲突，git 会打开编辑器，你可能需要更新提交信息。

如果在 rebase 过程中卡住了，不要慌张。`git rebase --abort` 可以让你回到干净的状态。不过，开始时树必须是未修改的，这一点很重要。

想进一步了解这个主题，可以参考 [freeCodeCamp 的终极指南](https://www.freecodecamp.org/news/the-ultimate-guide-to-git-merge-and-git-rebase/)，讲解得相当详尽。它涵盖了许多我为了简化而略过的案例，这些案例时不时就会出现，很有参考价值。

### 5.2 更新到新的 FreeBSD 分支

假设你想把 FreeBSD 从 stable/12 跳到 current。只要有完整克隆，这也很容易做到：

```sh
% git checkout main
% # 在这里构建并安装...
```

这样就完成了。不过，如果你有本地分支，则有一两点需要注意。首先，rebase 会重写历史，因此你可能需要设法把它保存下来。其次，跳转分支往往会遇到更多冲突。假设上面的例子是基于 stable/12 的，那么要转到 main，我建议执行以下操作：

```sh
% git checkout no-color-ls
% git checkout -b no-color-ls-stable-12 # 给这个分支另起名字
% git rebase -i stable/12 no-color-ls --onto main
```

上述命令的作用是：先切换到 no-color-ls 分支，再为它另起新名（no-color-ls-stable-12），以防你需要回到它。接着把它 rebase 到 main 分支上。这会找出当前 no-color-ls 分支的所有提交（回溯到它与 stable/12 分支交汇的地方），再把这些提交重放到 main 分支上，在那里生成新的 no-color-ls 分支（这就是我让你先建占位名称的原因）。

## 参考文献

[1] 使用 Git，FreeBSD 手册，<https://docs.freebsd.org/en/books/handbook/mirrors/#git>
[2] Git，FreeBSD 维基，<https://wiki.freebsd.org/Git>
[3] 从源代码更新 FreeBSD，FreeBSD 手册，<https://docs.freebsd.org/en/books/handbook/cutting-edge/#makeworld>

---

**Drew Gurkowski**，来自 FreeBSD 基金会
