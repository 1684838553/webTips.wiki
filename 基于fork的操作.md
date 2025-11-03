[基于 fork 的 git 常规操作及解析](https://juejin.cn/post/6933552407242604551?searchId=202511030917461383224149FF837F7310)


1. 添加上游仓库
```bash
git remote add upstream 上游git地址
```

2. 拉取上游仓库的
```bash
git fetch upstream
```

3. 合并
```bash
git rebase upstream/master
```

4. 更新自己远端仓库分支
```bash
git push origin master
```