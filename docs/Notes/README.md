这里存放原始笔记文件（Markdown 等），只保存在仓库里，不会生成网页。

MkDocs 的 `exclude_docs` 已排除整个 `Notes/` 目录：这些文件不会出现在网站导航、搜索和构建产物中，但仍随 git 同步到 GitHub。

想正式发布某篇笔记时，把它移出 `Notes/` 到对应学科目录，加进 `mkdocs.yml` 的 `nav` 即可。
