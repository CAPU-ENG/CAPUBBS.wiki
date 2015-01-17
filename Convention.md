> For better CAPUBBS, we need some conventions.

## Workflow

* 每一次 commit 的 message 都必须有实际意义。实际意义指别人可以不看代码就知道你大概修改了什么。
* 所有修改都必须在自己 fork 的 repo 中进行，然后提交 pull request 通过别人的 review 之后再 merge 到主分支。
* Use <key>space</key> for indent, evil <key>tab</key>! (Though there are many <key>tab</key> in current codebase, we shouldn't add MORE!)

## Code Style

* 字符串连接运算符 `.` 的左右必须空且仅空一个空格，e.g. `echo 1 . 2; //prints the string "12"`
* 缩进统一使用4个空格，不要用`tab`（尽管现在的代码里可能大部分是tab）