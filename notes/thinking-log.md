### 2026-12-9 git status 显示 modified,我以为出错了
- 现象: Changes not staged for commit:modified:notes/log.md 
- 我的第一反应: 以为哪里弄坏了
- 真实原因: 文件在提交后又被修改, 属于**三种正常状态**之一 (未跟踪/已暂存/已修改未暂存)
- 处理: git diff 看清改动，git add notes/log.md 然后 git commit
- 可复用的判断: 先读报错让我做什么, 不要靠猜
