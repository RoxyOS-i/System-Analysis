# 我的 Git 学习笔记

## 第一次 Git 实验总结

1. `git add` 的作用是：把工作区的修改放入暂存区，准备下一次提交。
2. `git commit` 的作用是：把暂存区中的内容保存成一次本地提交记录。
3. 本次实验中 `git restore notes.md` 的作用是：放弃工作区里 notes.md 尚未暂存的临时修改，恢复到上一次提交/暂存的状态。
4. `commit` 与 `push` 的区别是：commit 只写本地仓库，push 把本地提交同步到远程仓库。

## 实验记录

- 建立 `notes.md` 和 `plan.md` 并完成首次提交。
- 对 `notes.md` 追加临时内容后用 `git restore` 放弃修改。
- 删除 `plan.md` 后用 `git restore` 恢复文件。
- 通过个人分支 `homework/RoxyMax1173` 提交本文件并创建 PR。