# doc2md-lite

🌐 [English](README.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md)

**免费，无需 API 密钥，在你自己的电脑上运行，文件不会上传到任何地方。**

把文字型 PDF 或保存下来的网页（.html）转换成干净的 Markdown 的工具。表格会保留为真正的 Markdown 表格。

不想安装、想在云端使用？按用量付费的版本在 Apify 上: [Apify](https://apify.com/tidybytetools/doc-to-markdown?ref=readme_zh-cn)

## 安装

```
pip install doc2md-lite
```

```
pipx install doc2md-lite
```

## 用法

```
doc2md-lite report.pdf                 # -> report.md
doc2md-lite page.html -o page.md
doc2md-lite report.pdf -o -            # stdout
doc2md-lite report.pdf --tables text
```

需要 Word 文件、RAG 分块、整个文件夹或页码范围？请用付费版: **[Gumroad](https://tidybyte.gumroad.com/l/frlkv?utm_source=github&utm_medium=readme_zh-cn&utm_campaign=doc2md-lite)**

Python 3.10 及以上 / Windows、Mac、Linux / MIT 许可证

## 链接

- [网站](https://tidybytetools.com/zh/)
- [Apify](https://apify.com/tidybytetools/doc-to-markdown?ref=readme_zh-cn)
- [PyPI](https://pypi.org/project/doc2md-lite/)
- 完整说明、选项和限制请看英文 README: [README.md](README.md)

> 本翻译是英文版的摘要。如有不一致，以英文版为准。
