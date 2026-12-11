# Jiangzhiyan 的个人博客

这个 GitHub Pages 站点用 Jekyll 生成，保留了早期的 Minecraft 文章。可从 [Minecraft 目录](Minecraft.md) 进入，也可以直接阅读[第一篇](MInecraft-0-1.md)和[第二篇](minecraft-0-2.md)。

## 修改站点

| 要改的内容 | 对应文件 |
| --- | --- |
| 首页文章列表与翻页 | [index.html](index.html) |
| 站点标题、文章链接格式与分页配置 | [_config.yml](_config.yml) |
| 页面框架、导航栏与页脚 | [_layouts](_layouts) 和 [_includes](_includes) |
| 文章配图与站点图标 | [img](img) |
| Pages 自定义域名 | [CNAME](CNAME) |

现有 Minecraft 页面带有 Jekyll front matter。编辑时保留文件开头的 `layout` 和 `title`。首页通过 `paginator.posts` 读取文章，新增希望出现在首页的博文可放在 `_posts/YYYY-MM-DD-title.md`，使用 `post` 布局。

## 致谢与许可

站点基于 [qiubaiying 的博客模板](https://github.com/qiubaiying/qiubaiying.github.io) 和 [Hux Blog](https://github.com/Huxpro/huxpro.github.io)，使用 Jekyll、GitHub Pages 和 Bootstrap。模板采用 [MIT 许可证](LICENSE)。
