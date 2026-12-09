<p>
  <a href="https://github.com/tidybytetools">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tidybytetools/doc2md-lite/main/assets/tidybytetools-lockup-dark.png">
      <img alt="Tidy Byte Tools" src="https://raw.githubusercontent.com/tidybytetools/doc2md-lite/main/assets/tidybytetools-lockup-light.png" height="44">
    </picture>
  </a>
</p>

# doc2md-lite

<!-- tbt-top-cta -->
[![Run it hosted, no install](https://img.shields.io/badge/Run%20it%20hosted-no%20install-0b7285?style=for-the-badge)](https://apify.com/tidybytetools/doc-to-markdown?ref=readme_top_button)

**One-line install:** `pipx install doc2md-lite` (or `pip install doc2md-lite`). Hosted runs are pay per use on Apify. Apify's free plan includes monthly credit, enough to try it.

**Install in Claude Code:** `claude mcp add doc2md-lite -- uvx doc2md-lite mcp`  
**Use it when you ask:** "Turn this PDF or saved web page into Markdown."

[![Tests](https://github.com/tidybytetools/doc2md-lite/actions/workflows/tests.yml/badge.svg)](https://github.com/tidybytetools/doc2md-lite/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/tidybytetools/doc2md-lite/blob/main/LICENSE)
[![Version](https://img.shields.io/github/v/release/tidybytetools/doc2md-lite?label=version)](https://github.com/tidybytetools/doc2md-lite/releases)
[![Apify](https://apify.com/actor-badge?actor=tidybytetools/doc-to-markdown)](https://apify.com/tidybytetools/doc-to-markdown?ref=readme)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/tidybytetools/doc2md-lite)
[![PyPI](https://img.shields.io/pypi/v/doc2md-lite)](https://pypi.org/project/doc2md-lite/)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/tidybytetools/doc2md-lite/badge)](https://scorecard.dev/viewer/?uri=github.com/tidybytetools/doc2md-lite)
[![Glama](https://glama.ai/mcp/servers/tidybytetools/doc2md-lite/badges/score.svg)](https://glama.ai/mcp/servers/tidybytetools/doc2md-lite)

🌐 [English](README.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md)

**Free. No API key. Runs on your own computer, so your files stay with you.**

A tool that turns a text PDF or a saved web page (.html) into clean Markdown. Tables stay real Markdown tables.

Need it in the cloud with no install? The pay-per-use version is on [Apify](https://apify.com/tidybytetools/doc-to-markdown?ref=readme).

## Example

From a saved help page (`returns-help.html` in the tests folder), an actual run wrote this Markdown:

````markdown
# How returns work

You can send back most items within **30 days**. See the [full policy](https://example.com/policy).

## Steps

1. Open your order.
2. Pick *Return item*.
    - Print the label.
3. Drop it off.

## Refund times

| Paid with | Refund time |
| --- | --- |
| Card | 3-5 days |
| Gift card | 1 day |

### Code for developers

```bash
curl https://example.com/api/returns
```
````

Scanned pages are skipped. This free tool does not read Word files and does not download web pages — save the page first.

![A terminal run of doc2md-lite turning a saved help page into Markdown](docs/demo.gif)

Need Word files, chunks for AI search (RAG), whole folders or page ranges? The paid version does that: **[doc2md on Gumroad](https://tidybyte.gumroad.com/l/frlkv?utm_source=github&utm_medium=readme&utm_campaign=doc2md-lite)**

Runs on your own computer, so your files are never uploaded anywhere. MIT license. Python 3.10 or newer, on Windows, Mac and Linux.

Also searched as: ES: convertir PDF a Markdown / PT: converter PDF para Markdown / DE: PDF in Markdown umwandeln / FR: convertir un PDF en Markdown / JA: PDFをMarkdownに変換

## Links

- **[Website](https://tidybytetools.com/tools/doc2md/?utm_source=github&utm_medium=readme&utm_campaign=doc2md-lite)** — product page with prices and options
- **[Apify (no-install cloud version)](https://apify.com/tidybytetools/doc-to-markdown?ref=readme)** — pay only for what you use
- **[Pro version on Gumroad](https://tidybyte.gumroad.com/l/frlkv?utm_source=github&utm_medium=readme&utm_campaign=doc2md-lite)** — Word files, folders, RAG chunks, page ranges

<!-- mcp-name: io.github.tidybytetools/doc2md-lite -->
<!-- mcp-name: com.tidybytetools/doc2md-lite -->

## Install

```
pip install doc2md-lite
```

Or use pipx, which keeps it in its own space:

```
pipx install doc2md-lite
```

Want the newest code from GitHub instead?

```
pip install git+https://github.com/tidybytetools/doc2md-lite
```

## Use it

```
doc2md-lite report.pdf                 # writes report.md
doc2md-lite page.html -o page.md
doc2md-lite report.pdf -o -            # print the Markdown on screen
doc2md-lite report.pdf --tables text   # also find tables with no border lines
```

Example run:

```
Saved: report.md  (4 headings, 1 tables)
```

What you get from a PDF:

```
# Spring Store Report

Our team checked every store in March. Most stores met the new goal...

## Sales by region

| Region | Stores | Sales |
| --- | --- | --- |
| North | 12 | $48,200 |
| South | 9 | $39,950 |
```

What it keeps: headings (found by font size and bold in PDFs), paragraphs, bullet and numbered lists, tables, and in HTML also bold, italic, links and code blocks. From web pages it drops scripts, styles, menus and footers.

When you run it in a terminal it ends with one short line about the paid version. `--quiet` turns it off, and it never shows when output is piped or redirected.

## Known limits

- **Scanned PDFs.** Pages that are just an image (no text layer) are skipped, and the tool tells you which ones.
- **Headings in PDFs are a best guess** from font size and bold. Odd layouts may need a quick fix.
- **Two-column PDFs** (like science papers) may mix the columns.
- **One file at a time.** No folders, no page ranges, no Word files, no RAG chunks. The paid version has those.
- **Files only.** It does not download web pages. Save the page first.

## Lite vs paid

| | lite (free) | [doc2md](https://tidybyte.gumroad.com/l/frlkv?utm_source=github&utm_medium=readme&utm_campaign=doc2md-lite) |
|---|---|---|
| Text PDF and HTML to Markdown | yes | yes |
| Tables kept as Markdown tables | yes | yes |
| Word (.docx), with bold, italic, links and lists | no | yes |
| RAG chunks (JSONL with page, heading path, size and overlap) | no | yes |
| Whole folders, sub-folders too | no | yes |
| Page ranges and password-protected PDFs | no | yes |

## Other good free tools

Pick what fits you. [MarkItDown](https://github.com/microsoft/markitdown) reads many more file types. [pandoc](https://pandoc.org/) is great for Word and HTML but does not read PDFs. [pymupdf4llm](https://github.com/pymupdf/RAG) is fast on PDFs but uses the AGPL license. doc2md-lite is small, MIT, keeps PDF tables as tables, and has an MCP server built in.

## Use it with your AI app (MCP)

There is a small free MCP server built in. It gives your AI app one tool, `convert_to_markdown`. No API key or account is needed. It needs [uv](https://docs.astral.sh/uv/), which gives you the `uvx` command.

Run it by hand to check it starts (it waits quietly for an app to talk to it):

```
uvx --from doc2md-lite doc2md-lite-mcp
```

Shorter way to start the same server: `uvx doc2md-lite mcp`.

Pick your app below and copy the block. Restart the app after you save.

### Claude Desktop

Open **Settings > Developer > Edit Config**. That opens `claude_desktop_config.json`. Add this:

```json
{
  "mcpServers": {
    "doc2md-lite": {
      "command": "uvx",
      "args": ["--from", "doc2md-lite", "doc2md-lite-mcp"]
    }
  }
}
```

If Claude says it can't find `uvx`, run `which uvx` (Mac/Linux) or `where uvx` (Windows) and put that full path in `"command"`.

### Cursor

Put the same block in `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "doc2md-lite": {
      "command": "uvx",
      "args": ["--from", "doc2md-lite", "doc2md-lite-mcp"]
    }
  }
}
```

### VS Code

VS Code uses `servers`, not `mcpServers`. Put this in `.vscode/mcp.json` in your project, or run **MCP: Open User Configuration** to use it everywhere:

```json
{
  "servers": {
    "doc2md-lite": {
      "type": "stdio",
      "command": "uvx",
      "args": ["--from", "doc2md-lite", "doc2md-lite-mcp"]
    }
  }
}
```

Or add it with one command:

```
code --add-mcp '{"name":"doc2md-lite","type":"stdio","command":"uvx","args":["--from","doc2md-lite","doc2md-lite-mcp"]}'
```

### Cline

In the Cline panel, click the **MCP Servers** icon, open **Configure**, then click **Configure MCP Servers**. Add this inside `mcpServers`:

```json
{
  "mcpServers": {
    "doc2md-lite": {
      "command": "uvx",
      "args": ["--from", "doc2md-lite", "doc2md-lite-mcp"],
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

### Codex

One command:

```
codex mcp add doc2md-lite -- uvx --from doc2md-lite doc2md-lite-mcp
```

Or add this to `~/.codex/config.toml`:

```toml
[mcp_servers.doc2md-lite]
command = "uvx"
args = ["--from", "doc2md-lite", "doc2md-lite-mcp"]
```

### Gemini CLI

This repo is also a Gemini CLI extension. Install it with:

```
gemini extensions install https://github.com/tidybytetools/doc2md-lite
```

Tool: `convert_to_markdown(path, tables="lines", output_path="")`. It returns the Markdown text. If you set `output_path`, it saves the file there and returns the path instead.

## Use it in GitHub Actions

Turn the PDFs and web pages in your repo into Markdown on every push. Markdown is easy to search, easy to read in a pull request, and easy for AI tools to use.

```yaml
name: Docs to Markdown
on: [push, pull_request]
permissions:
  contents: read
jobs:
  markdown:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: tidybytetools/doc2md-lite@v1
        with:
          files: docs/**/*.pdf
          output-dir: markdown
          artifact-name: docs-markdown   # download the .md files from the run page
```

**Keep Markdown copies in sync.** Do you commit a `.md` copy next to each PDF? Use check mode. The step fails, on the right file, when a copy is missing or out of date. It never writes anything in check mode.

```yaml
      - uses: tidybytetools/doc2md-lite@v1
        with:
          files: docs/**/*.pdf
          check: "true"
```

To make the copies, run `doc2md-lite your.pdf` on your computer, or run the action without `check` and commit what it wrote. Use the same doc2md-lite version in both places so the output matches. The action installs fixed versions of pdfplumber and Beautiful Soup, so the same file always gives the same Markdown.

It runs the code in the same tag you pick. No API key, no account, and your files are not sent anywhere outside GitHub. It works on Linux, Windows and Mac runners. Scanned PDF pages (just a picture, no text) are skipped with a warning. Set `fail-on-scanned: "true"` to fail on them instead.

### Inputs

| Input | Default | What it does |
|---|---|---|
| `files` | `**/*.pdf` | Which files to convert (.pdf, .html, .htm). Glob patterns, one per line or split by commas. |
| `exclude` | `node_modules/**`, `**/node_modules/**`, `vendor/**` | Patterns to skip. |
| `output-dir` | (empty) | Folder for the Markdown. It copies the folder layout. Empty saves each `.md` next to its file. |
| `tables` | `lines` | PDF tables: `lines` (with borders), `text` (also lined up by spaces), or `off`. |
| `check` | `false` | Only check. Fail if a Markdown copy is missing or out of date. |
| `fail-on-scanned` | `false` | Fail when a PDF has scanned pages with no text. |
| `fail-if-no-files` | `true` | Fail when no files match. |
| `artifact-name` | (empty) | If set, upload the Markdown as an artifact with this name. Needs `output-dir`. Hidden folders like `.github/` are included. |
| `python-version` | (empty) | Python to set up. Empty uses the runner's Python (3.10 or newer). |

### Outputs

| Output | What it is |
|---|---|
| `files` | How many PDF and HTML files matched. |
| `converted` | How many were converted (or checked) with no errors. |
| `changed` | How many Markdown files are new or changed. In check mode, how many are missing or out of date. |
| `scanned-files` | How many PDFs have scanned pages. |
| `output-dir` | The output folder. |

The run page also gets a short report with one row per file: where the Markdown went, and how many headings and tables it found.

## For AI agents

- **Use when:** you have a local PDF with real text (you can select the words) or a saved HTML file, and you want Markdown to read or store.
- **Don't use when:** the PDF is a scan, the file is .docx, or you need many files or chunks with page numbers. Use the paid version for those.
- **Input:** a file path, plus optional `tables` (`lines`, `text`, `off`).
- **Output:** Markdown text. Tables are Markdown tables with the first row as the header.
- CLI exit code is 0 on success and 1 on error (message on stderr, or `{"ok": false, "error": ...}` with `--json`). See also [`llms.txt`](https://github.com/tidybytetools/doc2md-lite/blob/main/llms.txt).

## Python

```python
from doc2md_lite import convert
md, info = convert("report.pdf")   # info: type, tables, headings, scanned_pages
```

## Tests

```
pip install pdfplumber beautifulsoup4 reportlab "mcp<2"
python3 -m unittest discover tests
```

## FAQ

**What files does the free version read?**
Text PDFs and saved HTML pages. It skips scanned (picture-only) PDF pages and does not read Word files.

**Do my files leave my computer?**
No. The tool runs on your computer. Nothing is uploaded.

**How is this different from the Pro version?**
Pro adds Word (.docx), whole folders, page ranges, password-protected PDFs, and RAG chunks. See the comparison table above.

**Does it work with AI apps?**
Yes. It includes a free MCP server for Cursor, Claude Desktop, and other MCP apps. No API key.
## License

MIT. See `LICENSE`.
