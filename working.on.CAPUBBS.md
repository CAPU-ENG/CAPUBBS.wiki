# CAPUBBS合作开发工作流程
By 老蒋
## 前言
为了保证所有人能够正常合作，这篇文档是每一个北大车协论坛开发者必读的，涉及开发过程中的工作流程。请每一位开发者务必认真阅读这篇文档的每一个要求并正确操作。协会感谢每一位开发者在此的劳动。

为避免冗余信息，本文假设各位读者都已经了解git的基本操作并能够熟练使用Github。
## 合作模式
现在从你刚刚加入这个开发团队开始讲起。
* 登陆你的Github帐号，进入存放代码的[repo](https://github.com/CAPU-ENG/CAPUBBS.git)，点击右上角的fork；
* 页面跳转到你fork的链接，复制这个链接（页面右下角），为clone备用；
* 打开终端(*nix)或者git bash(Windows)，用`cd`命令选择一个合适的工作目录（推荐`cd ~`）；
* `git clone repo`，用你fork的地址替换`repo`；
* 现在你的工作目录下会出现一个文件夹`CAPUBBS`，执行`cd CAPUBBS`（切记这一步，否则很容易出错）；

到这里，你已经成功地将代码复制到了你的电脑上。以后所有修改代码的工作都在**_本地_**进行，切忌在线修改代码！

在你想对代码进行修改之前，请告诉你的队友们你要做什么。然后执行以下步骤来使你的本地代码和主分支同步：
* `git remote add upstream https://github.com/CAPU-ENG/CAPUBBS.git`
* `git fetch upstream`
* `git merge upstream/master`
* `git push origin master`

这个时候，你的本地代码和fork的代码都已经和总的主分支同步。

接着，你可以在本地对代码进行各种修改。修改完成后将你新修改的文件用命令行git提交到你fork的repo中（注意不是原始的repo！）。**_记得一定要在message中写清楚你干了什么！_**

下面，进入到你fork的repo，`https://github.com/.../CAPUBBS`。这时你会看到文件目录的上方出现显示你的repo比你fork的原始repo超前了若干个commit。右侧有个绿色按钮，可以提交pull request，点击之，然后按照提交申请的要求写清楚你做的修改，交由总负责审核后进行merge操作。**_注意除了总负责以外的任何人都不得修改原始repo中的任何文件！_**

## 最后
再次强调请大家遵守以上操作流程，并在进入实际操作以前通读所有wiki，确保团队合作的顺利进行。

协会感谢每一个在此付出的人。