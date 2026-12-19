# 梦夜の小窝（Hexo 静态站点产物）

本仓库保存旧 Hexo 博客使用 NexT.Gemini 主题生成的静态站点文件，由 GitHub Pages 发布。这里只有构建产物，不包含 Hexo 源码、主题配置或写作内容；页面保留原样作为存档。

- GitHub Pages：<https://dreamnight16.github.io/>
- 当前个人站：<https://www.dreamnight.net.cn/>
- 当前博客：<https://blog.dreamnight.net.cn/>（源码：[Blog-mizuki](https://github.com/dreamnight16/Blog-mizuki)）

## 目录

| 路径 | 内容 |
| --- | --- |
| `index.html` | 首页 |
| `2026/` | 按年份归档的文章页面 |
| `archives/`、`categories/`、`tags/` | 归档、分类与标签列表 |
| `about/`、`projects/` | 关于与项目页面 |
| `css/`、`js/`、`lib/` | 生成站点使用的样式、脚本与第三方库 |
| `images/`、`resources/` | 站点图片与静态资源 |

## 发布方式

仓库仅包含构建产物。更新时在 Hexo 源目录执行 `hexo generate`，将 `public/` 的内容同步到本仓库 `master` 分支后正常提交并推送；GitHub Pages 会自动发布。不要使用 force push，也不要在本仓库直接修改生成页面，这些改动会在下次生成时被覆盖。

## 状态与限制

这是旧博客的静态存档，不随当前个人站或博客更新。仓库内没有 Hexo 源文件，因此无法在本仓库内重新构建；旧页面中的链接和站点信息可能已经过时，当前信息以个人站和博客为准。

## 许可

[MIT](LICENSE)
