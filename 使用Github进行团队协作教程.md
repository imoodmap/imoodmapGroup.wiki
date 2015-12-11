# 使用Github进行团队协作教程 to all

## 使用Github进行团队协作

[教程1](http://xiaocong.github.io/blog/2013/03/20/team-collaboration-with-github/)
[Git分支管理策略](http://www.ruanyifeng.com/blog/2012/07/git.html)

### 使用git branch 
```
git branch -b develop master
# create a new test file first 
git add  testfilename
git commit -m "add a test file"
git push origin develop 
```
请尝试以上代码~

原来github也有“ flow”！！这个要好好学习~

[github flow](http://book.haoduoshipin.com/gitbeijing/github_flow.html)

### 删除远程分支：
```
git push origin --delete <branchName>
```

eg： 
```
git push origin --delete wws # 删除名为wws的分支
```