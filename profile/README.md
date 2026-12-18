# 欢迎来到 PetaHertZ Studio 🙌

每个仓库都有各自的描述以说明仓库的用途，在这里我就不多说啦。

需要创建自己的Repos（仓库）请随意，前提当然是关于团队的相关内容～
仓库公开前需要询问!

知道不少人其实对Git的熟悉不那么多，包括我也是。
如果你是来找 [GitManager](https://github.com/PetaHertZ-Studio/GitManager) 的，点名字就到啦～

 下面是Github功能的一些相关简介，助你速通Github：
 
## GitHub 咋用？[GitHub Hello,World!](https://docs.github.com/zh/get-started/using-github/hello-world)

简单来说，Git 帮你在自己电脑上记录每次提交改了什么，GitHub 让大家能围着同一个仓库一起写代码。

GitHub 上放项目的地方叫**仓库（Repository，简称 Repo）**。点进一个仓库，除了代码，你大概还会看到这么几个东西。

- **Issue** 可以理解成仓库里用来提问题的地方。发现了 Bug，或者觉得加个什么功能会很好用，都可以来这里聊聊。
- **Fork** 就是把别人的仓库复制一份到自己的 GitHub 账号下。你在自己这份里随便折腾，原仓库也不会跟着变。
- **Pull Request（简称 PR）** 就是改完以后，问问原作者「我这儿改了点东西，你看看能不能合进去？」对方可以看你改了哪几行，跟你讨论（Review），也可以把这些修改合并（Merge）进去。

<details>
<summary>那 Actions、Discussions、Wiki 和 Projects 又是干嘛的？</summary>

- **Actions** 是Github自带的一个功能，就是在你将代码提交到仓库之后执行一段脚本，执行脚本的服务器由Github免费提供。可以帮你自动干些重复的活儿。比如每次有人提 PR，就自动跑一遍测试，看看有没有把原来好好的功能改坏（）某种意义上来说这可以用来做自动化工作流，各种自动监管自动签到之类的都可以做。
- **Discussions** 是近几年GitHub新加的功能，不同于issue，他可能不那么正式，相当于项目的小论坛，适合聊想法、问用法。
- **Wiki** 用来放文档。README 里没写怎么用，说不定就放这里去了。
- **Projects** 用来规划接下来要做什么、谁在做、哪些做完了。可以理解成大家共用的待办清单（虽然我会更想用Linear和Slack）。

</details>

## Git 基操

Git 的功能实在太多了，其实我也没全搞明白。咱们先把平时用得最多的几个过一遍～

### 本地仓库和远程仓库

你电脑上那份顾名思义叫**「本地」仓库**，放在 GitHub 上那份叫**远程仓库**。两边都有各自的提交记录。

这两份不会自动同步，你在本地提交之后，还需要推（push）到远程仓库上去，才能在远程仓库上显示。

### `git clone` 把仓库克隆到电脑上

这个命令你可能比我还熟，平时把别人的项目弄下来跑着玩儿就靠它了😋

比如想把咱们的 GitManager 克隆下来，在仓库页面点 **Code**，复制 HTTPS 地址，打开终端执行下面两行。

```sh
git clone https://github.com/PetaHertZ-Studio/GitManager.git
cd GitManager
```

如果你已经配好了 SSH，也可以把第一行换成 `git clone git@github.com:PetaHertZ-Studio/GitManager.git`。两种方式选一个就行。

**Fork 和 Clone 有啥区别？** Fork 完，副本在你的 GitHub 账号下。Clone 完，项目和提交历史才到了你电脑上。想给别人的项目提 PR 的话，记得克隆你自己 Fork 的那份。

### `git init` 和 `git remote` 
手头已经有个项目了，咋办？

比如你在电脑上写了半个月的代码，今天才想起来要用 Git。用终端进入项目文件夹，执行 `git init`，这里就多了个隐藏的 `.git` 目录，本地仓库也就建好了。

如果还想把它放到 GitHub 上，先在 GitHub 创建一个空仓库，复制地址，把下面的 `仓库地址` 换成你刚复制的内容。

```sh
git remote add origin 仓库地址
git remote -v
```

`origin` 是给这个远程仓库起的名字，省得你每次都要敲一长串地址。第二行可以看看这个名字到底指向哪儿。要是地址填错了，用 `git remote set-url origin 正确的仓库地址` 就能改。

如果项目是用 `git clone` 克隆下来的，上面这些活儿一般都已经帮你干完了，跳过就好。

### 分支（Branch）

每个仓库都有多个分支，主分支一般叫master或者叫main。
一般情况下，分支必须开两个以上，一个master一个dev，以避免某些错误代码难以回滚。

假设你要给 App 加个登录功能，写到一半，登录没写完，App 也打不开了。这个时候让其他人怎么用嘛（

所以我们可以从主分支（一般叫 `main`，有些旧项目叫 `master`）开一个新分支，切过去慢慢写。等写完、测完，再合并回去。有些团队也会先合到 `dev` 分支，等大家的改动一起测过了再合到 `main`。q

- `git branch` 列出本地分支，前面带 `*` 的就是你当前所在的分支。
- `git switch -c login` 从当前位置新建一个叫 `login` 的分支，并切过去。
- `git switch main` 切回已有的 `main` 分支。
- `git branch -d login` 合并完、切回主分支后，可以用它删掉本地的 `login` 分支。

老教程里经常出现的 `git checkout -b login` 和 `git checkout main`，对应的就是上面新建并切换、切回已有分支这两个操作。

### 三件套！`git add` → `git commit` → `git push`

接着拿你自己的 App 举例。假设你在 `login` 分支上写好了登录功能，顺手还改了两行 README。代码测过了，文档还没写完，这次只想提交代码，咋办？

#### `git add` 暂存，挑出这次要交的改动

```sh
git status
git add Login.swift
git diff --staged
```

第一行看看哪些文件动过，第二行把 `Login.swift` 现在的改动放进**暂存区**，第三行看看这次准备提交的具体内容。README 没选，先放着，等写完了再说。

如果你在项目根目录执行 `git add .`，那两行没写完的 README 也会被选进去。还有，暂存以后又改了几行代码，想把新改的几行也带上，记得再 Add 一次。

#### `git commit` 提交，在本地存个档

```sh
git commit -m "添加账号密码登录功能"
```

**一次 Commit 就是 Git 在本地仓库里记下的一个版本。** 刚才暂存的改动会被记进去，`-m` 后面那句话叫提交说明，告诉别人，也告诉过两个月就忘了自己写过啥的你，这次到底改了什么。

哪怕断了网，你也照样可以 Commit。等 README 写完了，咱们再单独给文档存个档。

```sh
git add README.md
git commit -m "补充登录功能的使用说明"
git log --oneline -2
```

最后一行会列出最近两次提交。现在你电脑上多了两条提交记录，GitHub 上呢？

**一条都没多。** 还差下面这一步。

#### `git push` 推送，把本地的提交发到远程仓库

```sh
git push -u origin login
```

这句话的意思就是，把本地 `login` 分支上远程还没有的提交推送到 `origin` 的 `login` 分支。**刚才两次 Commit，可以一次 Push 上去。** 只改了还没提交的内容，哪怕已经 Add 了，也不会跟着推上去。

`-u` 顺便帮这两个分支建立了跟踪关系。以后在这个分支上，通常直接敲 `git push` 就行了。

> 「我明明提交了啊，怎么你那儿看不到？」
>
> 先看看有没有 Push。推过了？再看看你推到了谁的仓库、哪个分支。你推到自己 Fork 的 `login` 分支，我一直在原仓库的 `main` 里找，咱俩找到明天也找不着啊（

### `git pull` 别人推了新代码，我这边怎么更新？

比如你已经切回了 `main`，同事刚把登录功能合进了远程的 `main`，这时候就可以用下面这条命令把更新拉回来。

```sh
git pull origin main
```

Pull 会取回远程的更新，再把指定分支的改动整合到**你当前所在的分支**。所以敲之前先用 `git branch` 看一眼自己在哪个分支。已经设置好跟踪关系的话，通常直接 `git pull` 就行。

## 拿这篇 README 练练手

比如你在这篇 README 里发现了一个错别字，可以给我们[提个 Issue](https://github.com/PetaHertZ-Studio/.github/issues)，告诉我们「第几行，哪个字写错了」。

### 「有这工夫我都改完了，能自己改吗？」

当然可以！刚才那套操作，这就用上了。

1. 打开[这个仓库](https://github.com/PetaHertZ-Studio/.github)，点 **Fork**，在自己的 GitHub 账号下复制一份，再用 `git clone` 把它下载到电脑上。
2. 从主分支 `main` 新建一个**分支（Branch）**，比如 `fix-typo`。切过去，打开 `profile/README.md`，把那个字改掉。
3. 用 `git add` 把这次想提交的改动放进暂存区，再用 `git commit` 在本地记下这次修改。提交说明就写「修正 README 里的错别字」。
4. 用 `git push` 把这个分支推送到你 Fork 的仓库，然后向我们发起一个 **Pull Request（简称 PR）**。

我们收到 PR 后会看一下你改了什么（Review），确认没问题就可以合并（Merge）到主分支。再刷新一下这个页面，你改的字就出现在这儿啦～

> 「我就改一个字，还得把整个仓库下回来？」
>
> 确实不用。点开[这篇 README](https://github.com/PetaHertZ-Studio/.github/blob/main/profile/README.md)，点右上角的小铅笔，跟着 GitHub 的提示在网页上改完提个 PR 就行。

## 「道理我都懂，但这命令咋敲来着？」

如果你已经分得清提交（Commit）和推送（Push），但自己上手敲命令还是不太习惯，可以试试用图形界面（GUI）来操作 Git。
你可以选择GitHub官方的GitHub Desktop，或者其他第三方工具

趁机给自己打个广告，欢迎围观我和我的Codex写的 **[GitManager](https://github.com/PetaHertZ-Studio/GitManager)**（

这是一个基于 `Magpie Artifacts` 做的 Git 管理看板。

现代因为有了AI与Agent协作，所以增加了不少与时俱进的功能，例如Co-Contributer附带上对应Agent的GitHub账号、小规模合作时使用pr不够方便而选择模型手动合并功能冲突（Merge）、Git仓库出现玄学问题时直接提问特殊处理的入口（不占用你的对话历史，不会让你的agent客户端或Cli乱七八糟）的功能。

UI也是特意为了AI时代打磨过的活动视图（实则是我提的想法说还原Codex然后GPT-6.3Astra发力了哈哈哈哈哈哈哈哈哈

想上手的话，可以从[安装看板](https://github.com/PetaHertZ-Studio/GitManager#在-macos-上安装)开始，跟着[试一次提交](https://github.com/PetaHertZ-Studio/GitManager#试一次提交)走一遍。
