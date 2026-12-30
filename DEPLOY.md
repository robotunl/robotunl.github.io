# 更新 robotunl.github.io

新主页已经部署到 `robotunl/robotunl.github.io` 仓库的 `gh-pages` 分支。
原来的 Hexo 博客已被替换，但它仍然保留在 Git 历史里。

## 以后更新网站

第一次使用时先克隆仓库；之后的更新只需要同步文件、提交并推送：

```bash
cd ~/Desktop

# 如果还没有部署文件夹，先克隆一次
if [ ! -d robotunl.github.io-deploy ]; then
  git clone https://github.com/robotunl/robotunl.github.io.git robotunl.github.io-deploy
fi

cd robotunl.github.io-deploy

# 避免把私人邮箱写进 Git 提交记录
git config user.email "81059303+robotunl@users.noreply.github.com"

# 把桌面项目的新内容同步进来，同时保留 .git
rsync -a --delete --exclude='.git' ../YuyangWang-Website/ ./

git add -A
git commit -m "Update homepage"
git push origin gh-pages
```

推送后等待 1-2 分钟，打开 `https://robotunl.github.io/` 并强制刷新
（`⌘ + Shift + R`）。

如果提示认证失败，按 GitHub 提示完成登录；如果提示密码认证不可用，需要使用
GitHub Personal Access Token。
