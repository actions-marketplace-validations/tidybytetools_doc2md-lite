# doc2md-lite

🌐 [English](README.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md)

**Grátis. Sem chave de API. Roda no seu próprio computador, então seus arquivos ficam com você.**

Uma ferramenta que converte um PDF com texto ou uma página web salva (.html) em Markdown limpo. As tabelas continuam como tabelas Markdown de verdade.

Quer usar na nuvem sem instalar? A versão paga por uso está no Apify: [Apify](https://apify.com/tidybytetools/doc-to-markdown?ref=readme_pt-br)

## Instalar

```
pip install doc2md-lite
```

```
pipx install doc2md-lite
```

## Como usar

```
doc2md-lite report.pdf                 # -> report.md
doc2md-lite page.html -o page.md
doc2md-lite report.pdf -o -            # stdout
doc2md-lite report.pdf --tables text
```

Precisa de arquivos Word, chunks para RAG, pastas inteiras ou intervalos de páginas? A versão paga faz isso: **[Gumroad](https://tidybyte.gumroad.com/l/frlkv?utm_source=github&utm_medium=readme_pt-br&utm_campaign=doc2md-lite)**

Python 3.10 ou mais novo / Windows, Mac e Linux / licença MIT

## Links

- [Site](https://tidybytetools.com/pt/)
- [Apify](https://apify.com/tidybytetools/doc-to-markdown?ref=readme_pt-br)
- [PyPI](https://pypi.org/project/doc2md-lite/)
- As instruções completas, opções e limites estão no README em inglês: [README.md](README.md)

> Esta tradução é um resumo do README em inglês. Se algo não bater, vale a versão em inglês.
