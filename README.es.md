# doc2md-lite

🌐 [English](README.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md)

**Gratis. Sin clave de API. Funciona en tu propia computadora, así que tus archivos no salen de ella.**

Una herramienta que convierte un PDF con texto o una página web guardada (.html) en Markdown limpio. Las tablas quedan como tablas Markdown reales.

¿La quieres en la nube sin instalar nada? La versión de pago por uso está en Apify: [Apify](https://apify.com/tidybytetools/doc-to-markdown?ref=readme_es)

## Instalar

```
pip install doc2md-lite
```

```
pipx install doc2md-lite
```

## Cómo usarla

```
doc2md-lite report.pdf                 # -> report.md
doc2md-lite page.html -o page.md
doc2md-lite report.pdf -o -            # stdout
doc2md-lite report.pdf --tables text
```

¿Necesitas archivos Word, fragmentos para RAG, carpetas enteras o rangos de páginas? La versión de pago lo hace: **[Gumroad](https://tidybyte.gumroad.com/l/frlkv?utm_source=github&utm_medium=readme_es&utm_campaign=doc2md-lite)**

Python 3.10 o más nuevo / Windows, Mac y Linux / licencia MIT

## Enlaces

- [Sitio web](https://tidybytetools.com/es/)
- [Apify](https://apify.com/tidybytetools/doc-to-markdown?ref=readme_es)
- [PyPI](https://pypi.org/project/doc2md-lite/)
- Las instrucciones completas, opciones y límites están en el README en inglés: [README.md](README.md)

> Esta traducción es un resumen del README en inglés. Si algo no coincide, vale la versión en inglés.
