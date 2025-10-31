### 撤销commit

1. 版本回退

```bash
git reset --(soft | mixed | hard ) < HEAD ~(num) > 
```

<img width="492" height="242" alt="image" src="https://github.com/user-attachments/assets/5afe1a05-1067-4be7-a7b0-0b33887f4700" />

2. 暂存区文件撤销 (不覆盖工作区)

```bash
git reset HEAD
```

3. 撤销工作区修改

```bash
// 如果工作区的某个文件被改乱了，但还没有提交，可以用git checkout命令找回本次修改之前的文件。
git checkout --
```

### commit的信息

1. 修改commit信息

```bash
git commit --amend -m "Fixes bug"
```