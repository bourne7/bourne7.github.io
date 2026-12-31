---
name: blog-generator
description: 使用本仓库的 blog_generator.py 构建或检查 GitHub Pages 首页 index.md 的文章目录。适用于用户要求刷新博客目录，或新增、删除、移动、重命名文章及修改文章标题或日期后需要同步首页的任务。
---

# 更新博客目录

从包含 `index.md` 的仓库根目录执行。脚本位于 [scripts/blog_generator.py](scripts/blog_generator.py)，使用 Python 3 标准库，优先读取 `docs/`，该目录不存在时读取 `目录/`。

1. 若任务涉及文章目录条目，编辑对应的 Markdown 源文件。脚本用文件第一行作为链接标题（惯用格式为 `# 标题`），并在第二行符合 `YYYY-MM-DD` 时把日期附到标题后面。文件路径决定链接地址。
2. 运行 `python .agents/skills/blog-generator/scripts/blog_generator.py`。脚本保留 `index.md` 中 `<!-- 以上内容都是固定编辑的，下面的内容才会被python脚本替换 -->` 及其之前的内容，并重新生成后续目录。缺少标记时，脚本会尝试从首个含 `###` 的行起替换内容。如果标记缺失，先检查首页并确认生成区边界，以免覆盖手写内容。
3. 用 `git diff -- index.md` 检查手写部分和目录条目，确认链接路径及标题符合预期。只改文章正文且目录条目未变时，无需重新生成。若用户仅要求检查目录是否过期，把脚本、`index.md` 和文章目录按仓库原有的相对路径复制到临时目录，在那里运行脚本并比较生成结果。
