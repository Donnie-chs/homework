## git教程

## 1 基础了解

### 1.1 什么是git

Git 是一个**分布式版本控制系统**（Distributed Version Control System），用于跟踪文件的变化，最常用于软件开发中管理源代码

它可以追踪文件的每一次修改，让你能够：

- 记录项目的历史变更
- 回退到任意历史版本
- 多人并行开发而不冲突
- 创建分支进行实验性开发

### 1.2 Git 与 GitHub 的关系

| Git                | GitHub               |
| ------------------ | -------------------- |
| 本地版本控制工具   | 云端代码托管平台     |
| 命令行工具         | Web 平台 + 桌面应用  |
| 可在无网络下工作   | 需要网络连接         |
| 没有中央服务器概念 | 以远程仓库为中心协作 |

## 2. 准备工作

### 2.1 安装 Git

**Windows**：

1. 访问 https://git-scm.com/download/win
2. 下载 `.exe` 安装包，一路默认安装即可
3. 安装完成后右键菜单会出现 "Git Bash Here"

在哪里运行

1.Git Bush

2.PowerShell

**验证安装**：

```bash
git --version
# 输出示例：git version 2.44.0
```



### 2.2 初次配置

安装完成后，首先配置你的身份信息

```bash
# 配置用户名（会显示在每次提交记录中）
git config --global user.name "你的名字"

# 配置邮箱（与 GitHub 注册邮箱一致）
git config --global user.email "your-email@example.com"

# 配置默认分支名（GitHub 现在默认使用 main）
git config --global init.defaultBranch main

# 配置换行符处理（Windows 推荐）
git config --global core.autocrlf true

# 查看所有配置
git config --global --list
```

## 3. Git 基础概念

### 3.1 三个区域

Git 工作流涉及三个核心区域：

```
工作目录         暂存区            本地仓库          远程仓库
(Working    →   (Staging    →    (Local       →   (Remote
 Directory)      Area)            Repository)      Repository)
   |               |                  |                |
 写代码         git add           git commit       git push
 (修改文件)     (选择哪些          (确认保存        (上传到
                变更要提交)        快照)            GitHub)
```

| 区域               | 说明                 | 对应命令                |
| ------------------ | -------------------- | ----------------------- |
| **工作目录**       | 你实际编辑文件的地方 | 直接修改文件            |
| **暂存区 (Index)** | 准备提交的文件清单   | `git add`               |
| **本地仓库**       | 存储提交历史的数据库 | `git commit`            |
| **远程仓库**       | GitHub 上的云端副本  | `git push` / `git pull` |

## 4.本地仓库操作

### 4.1 创建仓库

```bash
# 在现有项目中初始化
cd 项目所在位置 #使环境处于项目所在位置
git init      #初始化仓库，创建项目的仓库

# 克隆已有仓库
git clone https://github.com/username/repo.git
git clone git@github.com:username/repo.git   # SSH 方式
```

### 4.2 基本工作流

```bash
# 1. 查看当前状态（最常用的命令之一）
git status

# 2. 将文件添加到暂存区
git add file.txt           # 添加单个文件
git add .                  # 添加所有变更
git add *.js               # 添加所有 .js 文件
git add -p                 # 交互式选择要添加的变更块

# 3. 提交到本地仓库
git commit -m "描述本次修改的提交信息"
git commit -m "标题（50字以内）" -m "详细描述（可选）"

# 4. 查看提交历史
git log                    # 完整历史
git log --oneline          # 简洁一行版本
git log --graph --oneline  # 带分支图的简洁版本
git log --oneline -5       # 最近 5 条
```

### 4.3 撤销操作

```bash
# 撤销工作区的修改（还没 add）
git restore file.txt        # 危险，改了的内容直接没了
git restore .               # .为当前目录的意思，包含所有文件

# 撤销暂存区的文件（已经 add 但没 commit）
git restore --staged file.txt      # 文件内容不变，只是不参与这次提交,回到工作区
git restore --staged .

# 修改最近一次提交信息
git commit --amend -m "新的提交信息"

# 忘记添加文件到最近一次提交
git add forgotten-file.txt
git commit --amend --no-edit       # 不修改提交信息

# 回退到历史版本
## HEAD:提交历史中最新的commit HEAD~1:第二新的commit HEAD~2:第三新的commit 以此类推，会随提交的更新实时改动
## --hard:工作区、暂存区和提交历史全部回滚 
git reset --soft HEAD~1   # 撤销 commit，保留修改在暂存区和工作区
git reset --mixed HEAD~1  # 撤销 commit 和 add，保留修改在工作区（默认）
git reset --hard HEAD~1   # 彻底丢弃最近一次提交的所有修改，工作区、暂存区和提交历史全部回滚（危险！）
## 建议操作
git revert HEAD #生成一个原commit未提交的commit，及反向提交，改了什么改回来
                #按:wq 回车推出revert界面
```

### 4.4 查看差异

```bash
# 查看工作区与暂存区的差异
git diff

# 查看暂存区与最新提交的差异
git diff --staged

# 查看两个提交之间的差异
git diff commit1 commit2
git diff HEAD~1 HEAD      # 最近一次提交的变更

# 查看某个文件的变更历史
git log -p file.txt
```

``` bash

```

### 4.5 .gitignore 文件

在项目根目录创建 `.gitignore` 文件来忽略不需要追踪的文件：

``` bash
touch .gitignore             # 创建空文件
notepad .gitignore           # 用记事本打开（或 code .gitignore）
#.gitignore文件需要提交

```

``` bash

# ========== 密钥与环境变量（最优先，漏了会出事） ==========
.env
.env.*
!.env.example
*.key
*.pem
*.p12
*.pfx
secrets.*
credentials.json
*.token

# ========== 依赖目录 ==========
node_modules/
.venv/
venv/
env/
vendor/
.gradle/

# ========== 构建产物 ==========
dist/
build/
out/
target/
.next/
.nuxt/
.svelte-kit/
*.pyc
*.pyo
*.class
*.o
*.obj
*.tsbuildinfo
__pycache__/
*.egg-info/

# ========== 日志与缓存 ==========
*.log
logs/
.cache/
.tmp/
tmp/
*.tmp
.pytest_cache/
.mypy_cache/
.ruff_cache/
.eslintcache
.coverage
htmlcov/

# ========== 运行时数据 ==========
*.sqlite
*.sqlite3
*.db
uploads/
data/
coverage/

# ========== 系统文件 ==========
.DS_Store
._*
Thumbs.db
Desktop.ini
```

为什么需要忽略特定文件？

**协作效率和安全性**

- 安全泄露：数据库密码、API Key、私钥一旦提交并推到 GitHub，就永久留在历史里。即使后来删掉，`git log` 里仍能翻出来（GitHub 上曾有大量爬虫专门扫公开仓库的密钥）

- 仓库体积暴涨，git运行效率下降

## 5. 分支

### 5.1 为什么用分支

分支让你在不影响 `main` 的情况下做一个功能或实验：做完合并回去，做坏了直接删掉。

> 分支不是复制整个项目，只是一个指向某次提交的指针。创建和切换几乎瞬间完成。

### 5.2 基本操作

```bash
git branch                        # 看本地分支，* 表示当前分支
git branch feature/hello          # 新建分支，仍在主分支
git switch feature/hello          # 切换分支
git switch -c feature/hello       # 新建并切换到feature/hello

# 删除分支
git branch -d feature/hello       # 安全删除（已合并）
git branch -D feature/hello        # 强制删除（未合并）

#合并分支
# 方式一：merge（保留完整历史）
git switch main                   # 合并分支是当前所在分支合并选择的分支，所以合并前需要切换为主分支
git merge feature/hello
#如果有冲突，需打开文件解决冲突后 再进行add和commit操作

# 方式二：rebase（线性历史，更整洁）
git switch feature-login
git rebase main                  #使其他分支移到现在的main分支后面
#如果有冲突，解决冲突后
git add <修改文件>
git rebase --continue

git switch main
git merge feature-login
```

在 `README.md` 里加一句：

### 5.3 合并冲突解决

当两个分支修改了同一文件的同一位置时，合并会产生冲突：

```bash
# 冲突文件中会显示：
<<<<<<< HEAD
console.log("这是 main 分支的代码");
=======
console.log("这是 feature 分支的代码");
>>>>>>> feature-login
```

**解决步骤**：

1. 手动编辑冲突文件，删除标记符号（`<<<<<<<`, `=======`, `>>>>>>>`）
2. 保留正确的代码
3. `git add` 标记冲突已解决
4. `git commit` 完成合并

## 6. 与GitHub的配合

### 6.1 SSH 密钥配置

使用 SSH 方式连接 GitHub 无需每次输入密码，并让git连接到自己的github

``` bash
# 1. 生成 SSH 密钥（替换为你的 GitHub 邮箱）
ssh-keygen -t ed25519 -C "your-email@example.com"
# 一路回车使用默认路径即可

# 2. 复制公钥内容
cat ~/.ssh/id_ed25519.pub
```

然后将复制的内容添加到 GitHub：

- 登录 GitHub → Settings → SSH and GPG keys → New SSH key
- 粘贴公钥，保存即可

``` bash
# 4. 测试连接
ssh -T git@github.com
# 成功输出：Hi username! You have successfully authenticated...
```

### 6.2 关联远程仓库

``` bash
#把本地仓库推上去
git remote add origin https://github.com/<你的用户名>/<项目名>.git                   #使本地项目与远程仓库建立联系
git remote -v
git push -u origin main
```

- `origin` 是远程仓库的默认别名，可以理解成「GitHub 上的那个地址」；
- `-u` 把本地 `main` 和远程 `main` 关联起来，以后直接 `git push` 就行；
- `git remote -v` 用来确认地址有没有写错

- 之后在本地修改文件后进行add与commit操作后再git push上传至仓库即可

``` bash
#下载远程仓库到本地
cd ..                  #打开想要存放的位置
git clone <仓库地址，在github上复制> 

#从远程仓库更新代码到本地
git pull
```

## 7. 团队协作

### 8.1 两种权限模式

| 场景                       | 做法                                 |
| -------------------------- | ------------------------------------ |
| 同一个仓库，对方有写权限   | 建分支 → push → 开 PR                |
| 开源项目，或对方没有写权限 | Fork 到自己账号 → 改 → 向原仓库开 PR |
| 个人小项目                 | 也建议走分支，养成习惯               |

给同事开写权限：仓库 → Settings → Collaborators → Add people → 输入用户名 → 选 Write。

### 8.2 GitHub Flow

团队协作最常用的流程：

- **流程**：邀请 -> 接受 -> `clone` 原仓库 -> 建分支，写代码 -> 直接 `push` 到原仓库 -> 发起 Pull Request评审（可选） -> 合并 ->删除分支，本地更新main

### 8.3 Fork 模式

给没有写权限的开源项目贡献代码：

1. 打开项目页，点 **Fork**，复制到你自己的账号；
2. clone 你 fork 出来的仓库；
3. 添加上游仓库，方便同步：

```bash
git remote add upstream https://github.com/原作者/原仓库.git
git fetch upstream    #从upstream的远程仓库，把最新的代码下载到本地（但不合并）
```

4. 建分支、提交、push 到你的 fork；
5. 在你的仓库页点 **Contribute → Open pull request**，向原仓库开 PR。

原仓库更新后，可以在 GitHub 点 **Sync fork**，或本地：

```bash
git switch main
git merge upstream/main   #把名为 upstream 的远程仓库里的 main 分支代码，合并到我当前所在的分支里。
git push origin main      #上传至origin的main分支
```

---

## 附录 A：命令速查表

| 命令                     | 用途                   |
| ------------------------ | ---------------------- |
| `git init`               | 初始化仓库             |
| `git clone <url>`        | 克隆仓库               |
| `git status`             | 查看状态               |
| `git add <file>`         | 添加到暂存区           |
| `git commit -m "msg"`    | 提交                   |
| `git push`               | 推送到远程             |
| `git pull`               | 拉取远程更新           |
| `git fetch`              | 获取远程更新（不合并） |
| `git branch`             | 查看分支               |
| `git switch -c <name>`   | 创建并切换分支         |
| `git merge <branch>`     | 合并分支               |
| `git rebase <branch>`    | 变基                   |
| `git stash`              | 暂存工作区             |
| `git log`                | 查看历史               |
| `git diff`               | 查看差异               |
| `git reset`              | 撤销                   |
| `git revert`             | 安全撤销（创建新提交） |
| `git cherry-pick <hash>` | 摘取提交               |
| `git tag`                | 管理标签               |
| `git remote -v`          | 查看远程仓库           |

## 附录 B：推荐学习资源

- b站视频 
  - [【一个视频学会 Git + GitHub：AI 编程必不可少的两个工具】https://www.bilibili.com/video/BV1LwHv6LEYz?vd_source=b3f6f92ede809a6fe0e7cf9ef513f266]
  - [【Git+Github核心概念大串讲，从零到一全攻略，详细实战教程-哔哩哔哩】 https://b23.tv/P8jfYPt]

​	
