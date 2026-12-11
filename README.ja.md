# doc2md-lite

🌐 [English](README.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md)

**無料・APIキー不要・自分のパソコンで動くので、ファイルは外に送られません。**

テキストのPDFや保存したWebページ(.html)を、きれいなMarkdownに変換するツールです。表はMarkdownの表のまま残ります。

インストールせずクラウドで使いたい場合は、従量課金版が Apify にあります: [Apify](https://apify.com/tidybytetools/doc-to-markdown?ref=readme_ja)

## インストール

```
pip install doc2md-lite
```

```
pipx install doc2md-lite
```

## 使い方

```
doc2md-lite report.pdf                 # -> report.md
doc2md-lite page.html -o page.md
doc2md-lite report.pdf -o -            # stdout
doc2md-lite report.pdf --tables text
```

Wordファイル、RAG用チャンク、フォルダ一括、ページ範囲指定が必要なら有料版へ: **[Gumroad](https://tidybyte.gumroad.com/l/frlkv?utm_source=github&utm_medium=readme_ja&utm_campaign=doc2md-lite)**

Python 3.10 以上 / Windows・Mac・Linux / MITライセンス

## リンク

- [Webサイト](https://tidybytetools.com/ja/)
- [Apify](https://apify.com/tidybytetools/doc-to-markdown?ref=readme_ja)
- [PyPI](https://pypi.org/project/doc2md-lite/)
- 詳しい説明・オプション・制限事項は英語の README をご覧ください: [README.md](README.md)

> この翻訳は英語版の要約です。内容が違う場合は英語版が正しいです。
