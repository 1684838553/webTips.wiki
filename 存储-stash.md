### 查看Stash列表

```bash
git stash list
```

### 创建Stash

```bash
// 默认不暂存未跟踪文件
git stash 

// 创建带有描述的stash
git stash save "message"

// 包含未跟踪的文件
git stash --include-untracked(-u)
```

### 应用

```bash
git stash apply

//  n是要恢复的stash的编号
git stash apply stash@{n}
```

### 删除

1.删除Stash项

```bash
git stash drop stash@{n}
```

2.恢复Stash并删除Stash项

```bash
git stash pop
```

3.清空所有Stash项

```bash
git stash clear
```
