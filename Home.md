### Git原理及实践

[Git原理及实践（Fork模式）](https://juejin.cn/post/6863316985187565582?searchId=202511030917461383224149FF837F7310)

1.HEAD（分支管理）

理解：当前活跃分支的游标

- 在master分支上是（HEAD指向master，master指向最新的提交）

<img width="1512" height="594" alt="image" src="https://github.com/user-attachments/assets/7bfa322f-3a1d-463d-96b7-fe1a3947bb05" />

- 执行git checkout dev（切换到当前指向的分支dev）

<img width="1512" height="994" alt="image" src="https://github.com/user-attachments/assets/fe86900e-72f7-41c9-9c91-f2b897a024ab" />

- 在dev分支上进行开发（dev跟随着commit移动，HEAD随之移动）

- 切换到master分支（HEAD随之切换，指向master），执行git merge dev（master指向了dev最新的提交）

<img width="1512" height="711" alt="image" src="https://github.com/user-attachments/assets/3389317f-ed00-44e3-8672-2869780a8f42" />
