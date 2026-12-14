# Git 与 GitHub 上手教程及常用命令

适用环境为 Windows PowerShell，示例主分支名为 `main`。前两节可以按顺序跟做，后面的每个小节都是独立场景。命令中的 `YOUR-NAME` 需换成你的 GitHub 账号名，文件名和分支名需与实际项目一致。

## 1. 把第一个程序上传到 GitHub

Git 在电脑上记录项目每一次提交的内容。GitHub 托管远程仓库，让你在其他电脑上取回已推送的版本，也能邀请别人审查代码。

### 检查环境

在文件资源管理器中进入想存放项目的文件夹，在地址栏输入 `powershell`，按回车。下面的命令分行执行。如果某一步报错，先查看第 8 节。

```powershell
git --version
git config --get user.name
git config --get user.email
```

后两项都有输出就可以继续。如果新电脑上没有 Git，先[安装 Git for Windows](https://git-scm.com/download/win)。如果缺少提交信息，把以下示例换成自己的信息再执行。

```powershell
git config --global user.name "你的显示名称"
git config --global user.email "你的提交邮箱"
```

这两项记录在提交历史里。希望隐藏个人邮箱时，可以使用 [GitHub 邮箱设置](https://github.com/settings/emails)中提供的 noreply 地址。`--global` 会影响当前用户的所有仓库，只为某个项目配置时在仓库里去掉它。[GitHub 提交邮箱说明](https://docs.github.com/zh/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address)

### 准备一个独立的练习目录

请使用尚未存在的 `git-demo` 文件夹名。若已存在，换个新名字，避免覆盖旧文件。示例只涉及文本内容，电脑上没有 Python 也能完成。

```powershell
New-Item -ItemType Directory -Name git-demo
Set-Location .\git-demo
git init -b main
Set-Content -Path hello.py -Value 'print(1)' -Encoding utf8
git status --short
```

看到 `?? hello.py` 表示 Git 发现了一个新文件，尚未跟踪它。`git init` 只需执行一次，以后继续使用这个目录即可。

### 保存第一个本地版本

```powershell
git add hello.py
git diff --staged
git commit -m "添加第一个 Python 示例"
git log --oneline -1
```

`add` 选中当前的文件内容。`diff --staged` 检查已经选中的改动。`commit` 把它保存到本地历史。最后一条应显示一串短编号和你写的提交说明。如果查看日志时屏幕停在 `(END)`，按 `q` 退出。

### 创建 GitHub 远程仓库并推送

1. 登录 GitHub，打开[新建仓库](https://github.com/new)，仓库名填 `git-demo`。练习建议选择 **Private**。
2. 保持仓库为空，README、.gitignore 和 License 都先不添加。点击 **Create repository**。
3. 从新仓库页面复制 HTTPS 地址，用它替换下一段第一行中的示例地址。

```powershell
git remote add origin https://github.com/YOUR-NAME/git-demo.git
git remote -v
git push -u origin main
git status -sb
```

`origin` 是你给这个远程仓库起的简称。`main` 是分支名。`-u` 建立本地分支和远程分支的跟踪关系，以后在此分支上执行 `git push` 就行。

首次推送时，如 Git Credential Manager 打开浏览器，请核对账号并完成登录授权。刷新 GitHub 仓库页面，应能看到 `hello.py`，内容是 `print(1)`。参考 [GitHub 本地项目上传指南](https://docs.github.com/zh/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github?platform=windows)和 [Windows 登录说明](https://docs.github.com/zh/get-started/git-basics/caching-your-github-credentials-in-git)。

## 2. 再改一次，熟悉每天的流程

开始工作时先确认所在分支和工作区状态。工作区干净、分支已设置上游时，拉取更新。

```powershell
git status -sb
git pull --ff-only
```

在编辑器中把 `hello.py` 的 `print(1)` 改成 `print(2)`，保存文件。然后逐行执行。

```powershell
git diff
git add hello.py
git diff --staged
git commit -m "把输出从 1 改成 2"
git push
git log --oneline -2
```

你会在差异里看到 `-print(1)` 和 `+print(2)`。最后应看到两条提交。刷新 GitHub，确认文件内容也变成了 `print(2)`。

**一次只提交一件事。** 比如“修复空列表导致的除零错误”比“修改代码”更便于事后查找。离线时也能多次提交，联网后一次推送。

**小实验**　把数字改成 3 后执行 `git add hello.py`，再把数字改成 4 并保存。此时 `git diff --staged` 显示 2 → 3，`git diff` 显示 3 → 4。想把 4 纳入本次提交，就再执行一次 `git add hello.py`。练习结束后提交并推送，保持工作区干净。[Git 暂存说明](https://git-scm.com/docs/git-add)

## 3. 把自己的项目纳入管理

### 情况 A · 本地已有代码，GitHub 还没有仓库

进入项目根目录，运行 `git status`。如果命令正常显示状态，说明这里已属于某个仓库，可以用 `git rev-parse --show-toplevel` 确认仓库根目录，用 `git remote -v` 确认远程地址。先看清楚这两项，再决定是否需要关联新的远程仓库。

如果提示 `not a git repository`，在确认目录无误后运行 `git init -b main`。先在根目录用编辑器创建 `.gitignore`，按项目实际情况选用以下规则。

```gitignore
.env
.env.*
!.env.example
.venv/
__pycache__/
*.pyc
node_modules/
*.log
```

`.env.example` 只能放示例值。密码、令牌、私钥、敏感数据和不应共享的文件都应留在仓库外。虚拟环境、依赖目录通常可重新生成，建议提交依赖清单和适用的锁文件。

```powershell
git status --short --untracked-files=all
git add .gitignore
git add main.py
git diff --staged
git commit -m "导入项目源代码"
```

把 `main.py` 换成实际的源文件或目录，可重复执行 `git add`。逐项核对以后，也可以在根目录用 `git add .` 选中目录下全部未忽略的新文件、修改和删除。再按第 1 节创建同项目对应的空仓库，关联并推送。

`.gitignore` 对已经跟踪的文件没有追溯效果。如需保留本地文件并从下次提交中移除已跟踪的 `debug.log`，在添加忽略规则后运行 `git rm --cached -- debug.log`，检查并提交。旧版本仍包含该文件。若真实密钥已泄露，立即吊销或轮换，并检查历史记录。[Git 忽略规则](https://git-scm.com/docs/gitignore)

### 情况 B · GitHub 上已经有代码，或换了一台电脑

在准备存放项目的父目录中执行以下命令。目标文件夹应当不存在或为空。

```powershell
git clone https://github.com/YOUR-NAME/git-demo.git
Set-Location .\git-demo
git status -sb
```

`clone` 会取回仓库历史并配置 `origin`。以后在这个目录里用 `git pull --ff-only` 更新。若本地也有一套尚未提交的代码，可以克隆到全新的目录，仔细比较并复制需要的源文件，保留原目录作为备份。不要把旧的 `.git` 目录复制进去。

## 4. 查看改动和历史

| 你想知道什么 | 执行命令 |
| --- | --- |
| 当前分支和文件状态 | `git status` |
| 哪些已跟踪的修改尚未暂存 | `git diff` |
| 下一次会提交什么 | `git diff --staged` |
| 哪些提交还没推送到上游 | `git log --oneline '@{u}..HEAD'` |
| 最近十次提交是什么 | `git log --oneline -10` |
| 某个文件经历过哪些修改 | `git log -p -- hello.py` |
| 上一版的完整文件内容 | `git show HEAD~1:hello.py` |
| 最近一次提交的详细改动 | `git show HEAD` |
| 本地和远程各有哪些分支 | `git branch -a` |
| 分支从哪里分开、又在哪里合并 | `git log --graph --oneline --decorate --all -20` |

`HEAD` 通常指当前所在的提交。`HEAD~1` 表示沿第一个父提交往前一步。查看上游对比前可以先执行 `git fetch origin`，更新本地保存的远程分支信息，工作文件不会因此改变。查看未跟踪的新文件请用 `git status`，普通 `git diff` 不显示它的内容。

## 5. 用分支开发新功能

在工作区干净时，从主分支开始。

```powershell
git switch main
git pull --ff-only
git switch -c feature/greeting
```

现在把 `hello.py` 改为 `print("Hello")` 并保存。

```powershell
git add hello.py
git commit -m "改为输出问候语"
git diff main...HEAD
```

`switch -c` 创建并切换到新分支。已有这个分支时直接用 `git switch feature/greeting`。完成后选择下面一种方式合并。

### 自己开发，在本地合并

```powershell
git switch main
git pull --ff-only
git merge feature/greeting
git push
```

确认结果正确后，可以执行 `git branch -d feature/greeting` 删除已经合并的本地功能分支。

### 需要审查，通过 GitHub 合并

在功能分支上运行 `git push -u origin feature/greeting`。打开 GitHub 仓库，选择 **Pull requests → New pull request**，目标分支 base 选 `main`，来源分支 compare 选 `feature/greeting`。核对改动，写明功能和验证方法，再创建 PR。审查期间在同一分支上继续提交、推送，PR 会跟着更新。

网页上完成合并后，在电脑上运行 `git switch main` 和 `git pull --ff-only`。[GitHub 分支与拉取请求教程](https://docs.github.com/zh/get-started/using-github/hello-world)

## 6. 改错了，怎样恢复

先用 `git status` 判断进度。下表各行是独立选择，**不要从上到下依次执行**。

| 情况 | 操作 | 结果 |
| --- | --- | --- |
| 选错了文件，还没提交 | `git restore --staged hello.py` | 取消暂存，保留工作区修改，适用于已有提交的仓库 |
| 确认不要未暂存的修改 | `git restore -- hello.py` | **丢弃该文件未暂存的修改**，从暂存区恢复 |
| 最近一次提交说明写错，还没推送 | `git commit --amend -m "更准确的说明"` | 重写最近的提交，也会纳入已暂存内容，先检查 `git diff --staged` |
| 已推送的普通提交有错误 | `git revert --no-edit a1b2c3d` | 用实际提交编号替换示例，生成一条抵消改动的新提交，检查后执行 `git push` |

想取回旧版的一个文件时，先确保该文件没有需要保留的未提交修改。用 `git log --oneline -- hello.py` 找到编号，再用 `git show a1b2c3d:hello.py` 预览。确认后运行 `git restore --source=a1b2c3d -- hello.py`，检查差异并按正常流程提交。

参考 [git restore](https://git-scm.com/docs/git-restore) 和 [git revert](https://git-scm.com/docs/git-revert)。工作区有重要改动时，先备份。不要用强制推送或硬重置试错。

## 7. 工作到一半要切换任务

```powershell
git stash push -u -m "问候语功能写了一半"
git stash list
```

这会临时收起已跟踪的修改和未跟踪的新文件，忽略的文件不在其中。切换分支完成其他工作，再切回原分支后执行以下命令。

```powershell
git stash pop
git status
```

`pop` 恢复最近一份暂存的工作，成功时会移除那份 stash。遇到冲突时先解决冲突，避免重复执行。stash 只在本地，换电脑前把需要的改动提交并推送到合适的分支。[git stash](https://git-scm.com/docs/git-stash)

## 8. 常见报错与处理

- **`not a git repository`**　运行 `Get-Location` 确认路径。已克隆的项目先进入仓库目录，只有新项目才需要初始化。
- **`remote origin already exists`**　用 `git remote -v` 核对。地址正确就跳过添加步骤。确认地址错误才执行 `git remote set-url origin 新的仓库地址`。
- **`src refspec main does not match any`**　运行 `git branch --show-current` 和 `git log -1`，确认分支名且至少已有一次提交。
- **`nothing to commit`**　检查是否保存了文件、执行了 `git add`。怀疑文件被忽略时用 `git check-ignore -v hello.py`。
- **`Repository not found`**　检查网页是否能访问仓库、地址是否正确、登录账号是否有权限。
- **`non-fast-forward` 或 `fetch first`**　远程可能已有新提交。先保存本地工作，执行 `git fetch origin`，再执行 `git log --graph --oneline --all -12` 查看分支关系。当前分支可直接快进时运行 `git pull --ff-only`。如果本地和远程都新增了提交，确认两边来自同一项目历史，且当前分支为 `main` 时，可以运行 `git merge origin/main`，检查结果后推送。
- **`CONFLICT`**　在普通合并时运行 `git status`，打开冲突文件，整理 `<<<<<<<`、`=======` 和 `>>>>>>>` 标记之间的内容，留下正确结果并移除标记。保存、测试后对每个解决好的文件执行 `git add 文件名`，再运行 `git commit -m "解决合并冲突"` 和 `git push`。想放弃正在进行的这次合并可用 `git merge --abort`。合并前保持工作区干净，有助于恢复原状。

更多说明见 [Git 拉取更新](https://git-scm.com/docs/git-pull)、[Git 合并](https://git-scm.com/docs/git-merge)和 [GitHub 远程地址管理](https://docs.github.com/zh/get-started/git-basics/managing-remote-repositories)。
