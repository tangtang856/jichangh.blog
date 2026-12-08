# 机场汇（jichangh.blog）纯 HTML + 原生 CSS 知识库

本项目为域名 **jichangh.blog** 构建的纯静态知识库与百科全书，围绕「**机场推荐梯子推荐**」主题整理内容。全站放弃一切构建器与外部重型 JS 框架，仅使用**纯语义化 HTML5 + 原生 CSS + 本地轻量 SVG**，严格执行标准相对路径规范，确保在本地直接双击 `index.html`（`file://` 协议）以及部署上线后均能秒开加载与无缝跳转。

## 目录结构

```text
jichangh.blog/
├── index.html                  # 首页
├── about.html                  # 关于本站与编辑规范
├── search.html                 # 站内搜索（离线内置索引，file:// 双击直接可用）
├── sitemap.xml                 # 站点地图
├── robots.txt                  # 搜索引擎抓取规则
├── css/
│   └── style.css               # 原生轻量样式表（含纯 CSS 移动端菜单与响应式布局）
├── images/                     # 14 张本地 SVG 标识、栏目图与文章配图
├── tuijian/                    # 机场推荐（index.html + 2 篇指南）
├── zhishiku/                   # 知识库（index.html + 3 篇百科条目）
├── jiaocheng/                  # 使用教程（index.html + 2 篇客户端教程）
├── blog/                       # 博客文章（index.html + 2 篇专题文章）
├── paihang/                    # 机场排行（index.html + 2 篇排行与评分体系）
└── ceping/                     # 机场测评（index.html + 2 篇测评方法与实测样例）
```

## 全部栏目与页面路径

| 栏目 / 页面 | 本地双击相对路径 | 正式域名访问路径 |
| --- | --- | --- |
| 首页 | `index.html` | `https://jichangh.blog/` |
| 机场推荐 | `tuijian/index.html` | `https://jichangh.blog/tuijian/` |
| 知识库 | `zhishiku/index.html` | `https://jichangh.blog/zhishiku/` |
| 使用教程 | `jiaocheng/index.html` | `https://jichangh.blog/jiaocheng/` |
| 博客文章 | `blog/index.html` | `https://jichangh.blog/blog/` |
| 机场排行 | `paihang/index.html` | `https://jichangh.blog/paihang/` |
| 机场测评 | `ceping/index.html` | `https://jichangh.blog/ceping/` |
| 站内搜索 | `search.html` | `https://jichangh.blog/search.html` |
| 关于与编辑规范 | `about.html` | `https://jichangh.blog/about.html` |
| 站点地图 | `sitemap.xml` | `https://jichangh.blog/sitemap.xml` |
| 爬虫规则 | `robots.txt` | `https://jichangh.blog/robots.txt` |

## 本地预览方式

### 方式一：直接双击打开（`file://` 协议，推荐快速核验）

直接双击根目录的 `index.html` 即可在浏览器中打开全站。所有 CSS（`css/style.css`、`../css/style.css`）、SVG 图片、导航链接、面包屑、侧边栏、文章互链及站内搜索均在 `file://` 协议下正常加载与跳转。

### 方式二：本地 HTTP 服务预览（可选）

```bash
python -m http.server 8080
# 或
npx serve .
```

访问 `http://localhost:8080/` 即可预览。

## 日常维护与新增条目

1. 复制对应栏目下的一篇已有 `.html` 文章作为模板，修改文件名（例如 `zhishiku/new-topic.html`）。
2. 更新页面 `<title>`、`meta description`、`canonical`、Open Graph、JSON-LD、正文标题层级、目录锚点、发布/更新日期与来源记录。
3. 在对应栏目的 `index.html` 与 `sitemap.xml` 中追加该条目的相对链接与卡片；如需被站内搜索检索，同步向 `search.html` 中的 `ITEMS` 数组追加一条记录。
4. 编写站内链接与资源路径时，严格保持标准相对路径（根目录用 `css/style.css`、`tuijian/index.html`，子目录用 `../css/style.css`、`../index.html`、`sibling.html`），禁止使用以 `/` 开头的根绝对路径。

## 直接部署到 `jichangh.blog`（零构建步骤）

- **Cloudflare Pages**：直接上传本项目目录或连接 Git 仓库，构建命令留空、输出目录填写 `.`（根目录），绑定自定义域 `jichangh.blog` 即可上线。
- **GitHub Pages**：开启 Pages 并选择主分支根目录 `/`，配置自定义域名 `jichangh.blog`。
- **Nginx / 静态主机**：将整个目录直接上传至网站根目录（如 `/var/www/jichangh.blog`）即可提供服务。
