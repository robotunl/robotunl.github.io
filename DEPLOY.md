# 部署到 robotunl.github.io

GitHub 上的 `robotunl/robotunl.github.io` 仓库已经存在，默认分支是 `gh-pages`。
它目前线上跑的是一个旧的 Hexo 博客。以下操作会把旧博客替换成这个新主页。

## 先备份旧博客

不建议直接用 `git init` 后强推，那样会丢掉旧仓库的历史和内容。
先从 GitHub 克隆一份现有仓库，并创建一个远程备份分支：

```bash
cd ~/Desktop

git clone https://github.com/robotunl/robotunl.github.io.git robotunl.github.io-deploy
cd robotunl.github.io-deploy
git checkout gh-pages

# 给旧博客留一个远程备份分支
git branch backup/old-blog-2026-12-30
git push -u origin backup/old-blog-2026-12-30
```

如果这台电脑还没有 GitHub 登录信息，`git push` 会要求认证。按 GitHub 提示完成即可；如果提示密码认证不可用，需要用 GitHub Personal Access Token。

## 替换成新主页

确认终端当前目录是 `robotunl.github.io-deploy`，再执行：

```bash
# 删除旧站文件，只保留 .git，然后把新站内容复制过来
rsync -a --delete --exclude='.git' ../YuyangWang-Website/ ./

git add -A
git commit -m "Replace site with new personal homepage"
git push origin gh-pages
```

推送完成后，GitHub Pages 会自动发布。等待 1-2 分钟，打开：

<https://robotunl.github.io/>

强制刷新（`⌘ + Shift + R`）查看。

## 如果以后要恢复旧博客

旧博客保存在 GitHub 的 `backup/old-blog-2026-12-30` 分支里。
恢复时需要把该分支强制推回 `gh-pages`，这属于破坏性操作，执行前请再次确认。
