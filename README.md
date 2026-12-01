# Jiayu Fang — Academic Homepage

基于 [Academic Pages](https://academicpages.github.io/) 的学术个人主页，部署在 GitHub Pages：<https://ziyeann.github.io>。

## 目录说明

| 路径 | 用途 |
| --- | --- |
| `_config.yml` | 站点信息、作者资料、社交链接、集合与插件配置 |
| `_pages/about.md` | 首页（`permalink: /`） |
| `_pages/cv.md` | 简历页 `/cv/` |
| `_publications/` | 论文，每篇一个 Markdown 文件 |
| `_talks/` | 学术报告（当前为空，待补充） |
| `_teaching/` | 教学经历（当前为空，待补充） |
| `_data/navigation.yml` | 顶部导航 |
| `images/` | 头像、favicon、社交分享图 |
| `files/` | PDF 等附件 |

新增论文：在 `_publications/` 下新建 `YYYY-MM-短标题.md`，按现有文件填写 `title` / `category` / `date` / `venue` / `paperurl` / `citation`。`category` 需与 `_config.yml` 的 `publication_category` 对应。

## 本地运行

需要 Ruby 3.x 与 Bundler：

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

浏览器打开 <http://localhost:4000>。

也可以用 Docker（需已安装 Docker）：

```bash
docker compose up --build
```

## 部署

推送到 `master` 分支后，`.github/workflows/jekyll.yml` 会自动构建并发布到 GitHub Pages。仓库设置中 Pages 的 Source 需选 **GitHub Actions**。

## 本次修复记录

- `_pages/publications.html` 开头多余的空行导致 front matter 失效、论文页 404 —— 已删除。
- 站点缺少 jQuery，而 `_main.js` 与导航脚本都依赖 `$()` —— 已加入本地 `assets/js/jquery.min.js` 并在 `scripts.html` 中优先加载。
- `assets/js/main.min.js` 未生成（被 `.gitignore` 忽略，仅由 CI 生成）—— 已在本地生成，保证本地预览可用。
- LinkedIn 链接重复拼接域名 —— 配置为纯用户名，由模板补 `https://www.linkedin.com/in/`。
- 清除了模板自带的示例论文、报告、教学条目、CV 占位内容、`_data/authors.yml` 假作者与占位 PDF；CV 已按 `about.md` 的真实信息重写。
- `docker-compose.yaml` 的 `command: sleep infinity` 覆盖了镜像的启动命令，导致容器跑起来但没有网站 —— 已移除。
