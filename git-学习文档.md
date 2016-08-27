##Git 命令操作

###基本命令###
1. git init                   初始化目录生成。git文件
2. git add filienam           添加一个要提交的文件到暂存区  -f 强制添加
3. git commit -m "提交说明"    提交修改的文件
4. git status                 查看当前git状态 是否有add的文件没有提交
5. git difff fileman          比较文件内容是否修改
6. git log                    查看当前b版本之前的所有版本信息
7. git reset --hard HEAD^     回滚到上一版本
8. git reset --hard HEAD^^    回滚到上上一版本
9. git reflog                 查看操作日志
10. git checkout -- file      丢弃工作区中已经修改的文件内容 （add 前）
11. git reset HEAD file       撤销已经提交到暂存区的修改，重新退回到工作区 （commit 前）
12. git rm                    删除一个文件 删除后需要 git commit
13. git checkout -b dev       创建并切换到分支
14. git branch                查看当前分支
15. git branch 分支名          创建分支
16. git checkout master       切换到master分支
17. git merge  分支名          合并指定分支到当前分支 --no-ff 不采用Fast forword 方式        
18. git branch -d dev         删除dev分支
19. git log --graph           可以查看分支合并情况
20. git stash                 保存工作区
21. git stash list            保存工作区列表
22. git stash apply           恢复保存的工作区
23. git stash drop            删除保存的工作区
24. git stash pop             恢复保存的工作区后将其删除
25. git branch -D 分支名       强行删除分支
26. git remote                查看远程仓库信息 可以接参数 -v 
27. git push origin maste     推送master分支到远端仓库
28. git pull                  从远端拉取最近文件
28. git checkout -b dev origin/dev 创建远程dev分支到本地
29. git branch --set-upstream dev origin/dev 链接本地和远程的分支
31. git rm --cached readme.txt 删除缓存区的修改内容
32. git tag v1.0               设置标签 默认为HEAD，也可以指定一个commit id
33. git tag v0.9 commit id     给历史commit打标签
34. git tag                    查看标签
35. git show tagname           查看标签说明
36. git tag -d tagname         删除标签
37. git push origin <tagname>  推送一个本地标签到远端
38. git push origin --tags     推送全备未推送的本地标签
37. git push origin :refs/tags/v0.9 远端删除标签
36. git tag -s v0.2 -m "signed version 0.2 released" fec145a
37. git check-ignore -v App.class 对ignore 规则进行检查
38. git config --global alias st status 设置命令别名


###推送本地文件到远端仓库###
添加github远端仓库

http方式 需要输入密码

    $ git remote add origin https://github.com/bestkoala/koala-Repo.git

ssh方式 免密登陆

    git remote add origin git@github.com:bestkoala/linux-docs.git

推送本地文件 全部文件同步 并将远程仓库和本地仓库建立联系

    $ git push -u origin master

推送本地更新的文件

    $ git push origin master

要关联一个远程库，使用命令

    git remote add origin git@server-name:path/repo-name.git

关联后第一次推送master分支的所有内容使用命令

    git push -u origin master


此后，每次本地提交后，只要有必要，就可以使用命令推送最新修改；
    
    git push origin master


###分支策略###

**在实际开发中，我们应该按照几个基本原则进行分支管理：**

首先，master分支应该是非常稳定的，也就是仅用来发布新版本，平时不能在上面干活；

那在哪干活呢？干活都在dev分支上，也就是说，dev分支是不稳定的，到某个时候，比如1.0版本发布时，再把dev分支合并到master上，在master分支发布1.0版本；

你和你的小伙伴们每个人都在dev分支上干活，每个人都有自己的分支，时不时地往dev分支上合并就可以了。

所以，团队合作的分支看起来就像这样：

![](http://www.liaoxuefeng.com/files/attachments/001384909239390d355eb07d9d64305b6322aaf4edac1e3000/0)

***

###多人协作同步工作模式###

1. 首先，可以试图用git push origin branch-name推送自己的修改；

2. 如果推送失败，则因为远程分支比你的本地更新，需要先用git pull试图合并；

3. 如果合并有冲突，则解决冲突，并在本地提交；

4. 没有冲突或者解决掉冲突后，再用git push origin branch-name推送就能成功！

**如果git pull提示“no tracking information”，则说明本地分支和远程分支的链接关系没有创建，用命令git branch --set-upstream branch-name origin/branch-name。**

###标签管理###

###使用GitHub参与开源项目###

1. 访问它的项目主页https://github.com/twbs/bootstrap，点“Fork”就在自己的账号下克隆了一个bootstrap仓库
2. 从自己的账号下clone：
 
    git clone git@github.com:michaelliao/bootstrap.git

3. 修改代码后发起pull request




在GitHub上，可以任意Fork开源仓库；

自己拥有Fork后的仓库的读写权限；

可以推送pull request给官方仓库来贡献代码。

###git 自定义###

git config 命令

让Git适当地显示不同的颜色

     git config --global color.ui true

###git 别名###

配置别名

    $ git config --global alias.st status

* 带 --global 参数是全局参数，也就是这些命令在这台电脑的所有Git仓库下都有用。不带--global仅对当前仓库起作用

配置撤销暂存区的的unstage 别名

    $ git config --global alias.unstage 'reset HEAD'

配置一个git last，让其显示最后一次提交信息：

    $ git config --global alias.last 'log -1'

来个牛逼的别名 这个。。。。。

    git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

别名删除

配置Git的时候，加上--global是针对当前用户起作用的，如果不加，那只针对当前的仓库起作用。

* 每个仓库的Git配置文件都放在.git/config文件中，别名就在[alias]后面，要删除别名，直接把对应的行删掉即可。

* 当前用户的Git配置文件放在用户主目录下的一个隐藏文件.gitconfig中。

###搭建本地git服务器###

####本地git服务器搭建####

第一步，安装git：

    yum install git

第二步，创建一个git用户，用来运行git服务：

    useradd git -M -s /sbin/nologin

第三步，创建证书登录：

收集所有需要登录的用户的公钥，就是他们自己的id_rsa.pub文件，把所有公钥导入到/home/git/.ssh/authorized_keys文件里，一行一个。

第四步，初始化Git仓库：

先选定一个目录作为Git仓库，假定是/srv/sample.git，在/srv目录下输入命令：

    git init --bare sample.git

Git就会创建一个裸仓库，裸仓库没有工作区，因为服务器上的Git仓库纯粹是为了共享，所以不让用户直接登录到服务器上去改工作区，并且服务器上的Git仓库通常都以.git结尾。然后，把owner改为git：

    chown -R git:git sample.git

第五步，禁用shell登录

第六步，克隆远程仓库：

现在，可以通过git clone命令克隆远程仓库了，在各自的电脑上运行：
    
    git clone git@server:/srv/sample.git

####管理公钥 

如果团队很小，把每个人的公钥收集起来放到服务器的/home/git/.ssh/authorized_keys文件里就是可行的。如果团队有几百号人，就没法这么玩了，这时，可以用Gitosis来管理公钥。

####管理权限

因为Git是为Linux源代码托管而开发的，所以Git也继承了开源社区的精神，不支持权限控制。不过，因为Git支持钩子（hook），所以，可以在服务器端编写一系列脚本来控制提交等操作，达到权限控制的目的。Gitolite就是这个工具。