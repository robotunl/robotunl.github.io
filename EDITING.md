# 以后怎么自己改这个网站

这是一个**纯静态网站**：没有数据库，不需要 Jekyll/Node 构建，也不需要安装依赖。
所有文字都在 `index.html` 里，改完保存，刷新浏览器就能看到。

## 1. 怎么打开和预览

最简单的办法：

1. 在 Finder 里进入 `YuyangWang-Website` 文件夹。
2. 双击 `index.html`，会用浏览器打开。
3. 改完文件后，回到浏览器按 `⌘ + R` 刷新。

如果双击打开后样式或图标不对，可以在终端里进入这个文件夹，运行：

```bash
python3 -m http.server 8000
```

然后打开 `http://localhost:8000`。

## 2. 用什么编辑器

推荐 **VS Code**：

1. 打开 VS Code。
2. 选择 `File → Open Folder`，打开 `YuyangWang-Website`。
3. 在左侧点击 `index.html`。
4. 搜索（`⌘ + F`）想改的文字，直接修改，`⌘ + S` 保存。

如果没有 VS Code，macOS 自带的 TextEdit 也可以，但必须先把格式切成纯文本：
`Format → Make Plain Text`，再编辑。不要用 Word 打开 HTML 文件。

## 3. 最常见的修改位置

打开 `index.html`，用 `⌘ + F` 搜索这些标题或 ID：

| 想改什么 | 搜索/位置 |
| --- | --- |
| 头像下面的简介 | `author__bio` |
| 邮箱、GitHub、知乎、网易云链接 | `author__urls` |
| About Me 三段介绍 | `id="about-me"` 下面 |
| Internships | `id="internships"` |
| Research | `id="research"` |
| Competition | `id="competition"` |
| 页脚版权 | `site-footer` |

### 改实习 / Research / Competition 的一条内容

这三个部分的结构是一样的，每条内容都在一个 `<li>` 里。例如：

```html
<li>
  <div class="entry-head">
    <span class="entry-date">2026.11 - Present</span>
    <span class="entry-award entry-award--quiet">Current</span>
  </div>
  <h3 class="entry-title">China Electronics Cloud</h3>
  <p class="entry-meta"><strong>Product Manager (R&amp;D)</strong> · Beijing, China</p>
  <ul class="entry-points">
    <li>第一条描述。</li>
    <li>第二条描述。</li>
  </ul>
</li>
```

- 改时间：改 `entry-date` 里的文字。
- 改公司/项目/比赛名：改 `entry-title` 里的文字。
- 改职位/角色：改 `entry-meta`。
- 改描述：改 `entry-points` 里的 `<li>`。
- 增加一条：复制整个 `<li>...</li>`，粘贴到同级的 `<ul class="entry-list">` 里。
- 删除一条：删除整个 `<li>...</li>`。
- 调整先后顺序：剪切整个 `<li>...</li>`，粘贴到合适位置。

注意：`&amp;` 是 `&` 在 HTML 里的写法，直接保留即可。

### 改左侧简介

找到：

```html
<p class="author__bio">Incoming MSc Student @HKU</p>
```

直接替换中间的文字。

### 改社交链接

找到 `author__urls social-icons` 下面的 `<li>`：

```html
<li><a href="mailto:wang_hku@163.com">... Email</a></li>
<li><a href="https://github.com/robotunl">... GitHub</a></li>
```

把 `href="..."` 里的地址换成新的即可。
知乎和网易云使用 `assets/icons/` 里的 SVG 图标，图标颜色在 SVG 文件里的 `fill` 属性中修改。

## 4. 换头像

主头像文件是：

```text
images/avatar.jpg
```

用一张新的正方形照片替换它即可，文件名保持不变。页面上的圆形效果是 CSS 裁出来的，不需要自己裁圆。

⚠️ 浏览器标签页的小图标（favicon）是另外几份文件，换 `avatar.jpg` 不会自动更新它们。如果要一起换，需要重新生成：

```text
images/favicon-16x16.png
images/favicon-32x32.png
images/favicon.ico
images/apple-touch-icon.png
images/android-chrome-192x192.png
images/android-chrome-512x512.png
```

可以用在线 favicon 生成器生成同尺寸文件，文件名保持一致。当前这些小图标都是圆形照片版本。

## 5. 改颜色和样式

一般只需要改：

```text
assets/css/custom.css
```

比如标题颜色、条目间距、分隔线、字体大小等。
`assets/css/main.css` 是原始主题样式，文件很大；除非明确知道自己在改什么，否则建议不动。

## 6. 怎么上线

你的仓库是 `robotunl/robotunl.github.io`，已经存在，默认分支是 `gh-pages`。
具体部署和备份步骤见 [DEPLOY.md](DEPLOY.md)。
