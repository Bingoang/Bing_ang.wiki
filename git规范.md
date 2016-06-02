1. `clone`项目（首次）

2. `git checkout master`到主分支，`git pull`更新主分支为最新代码

2. 建立自己的分支 `git checkout -b branchName`

3. 在分支上修改代码，balbla~

4. 用`git add`命令将修改加入缓存区，可以用`git add . `添加所有，可以在`.git/info/exclude`文件下加入文件来停止追踪文件。如`vendor/*`意思为停止追踪`verdor`下所有代码。

5. `git commit -m "commit mesg"`来添加`commit`，（注意：有功能修改就提`commit`）。

6. `git push origin branchName`将修改内容`push`到远端代码库中

7. 提个`pull request`，@一下code review你的人

8. review 后就可以 `merge`了

9. 添加新功能时，重复2~9

##Git推荐参考资料

> [常用 Git 命令清单 ](http://mp.weixin.qq.com/s?__biz=MzAxODI5ODMwOA==&mid=409525257&idx=1&sn=54b046e372fcde787c0e2e89e0da1def&scene=21#wechat_redirect)  

> [推荐！手把手教你用 Git ](http://mp.weixin.qq.com/s?__biz=MzAxODI5ODMwOA==&mid=410169219&idx=1&sn=d437db624c0e980f5bb4ae4546880ba7&scene=21#wechat_redirect)
