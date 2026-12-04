**基础**

cd ~/(文件位置) ；git init 初始化 ；git add->暂存区 ；git commit->本地仓库

git status 查看仓库状态

git commit -m "注释''

git log 查看commit历史  ;  git log --oneline 每个commit只占一行  —— 按q退出

cls 清屏

---



**回滚**

 1.在工作区

git restore <文件名1> <文件名2>

git restore . ——当前目录都回滚

 2.在暂存区

git restore --staged .

（*再git restore*）

 3.在仓库

(1)  git reset --hard HEAD~1 ——包括工作区和暂存区

（*HEAD  HEAD~1  HEAD~2 时间新到老*）

ctrl+t

|         | 工作区 | 暂存区 | 提交历史 |
| ------- | ------ | ------ | -------- |
| --hard  | 回滚   | 回滚   | 回滚     |
| --mixed | 保留   | 回滚   | 回滚     |
| --soft  | 保留   | 保留   | 回滚     |

*注*  git reset HEAD~1  = git reset --mixed HEAD~1

(2)不删历史  

git revert HEAD

esc +  :wq 退出

---

**忽略**

vim .gitignore

esc +  :wq 退出

再add  commit

---

**分支**

（1）git branch <分支名>

git branch ——查看分支

*——当前所在分支

 （2）git switch <切换的分支>

(1)+(2) git switch -c <分支名>

---

**合并**

先切到主分支

再 git merge <分支名>

*删分支*  git branch -d <分支名>

*挪分支*  git rebase main

---

**github**

git status

git add 

git commit -m ""

*git push*