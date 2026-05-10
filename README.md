# MarkItDown Reader

A Claude Code skill for reading local documents by converting them to Markdown with Microsoft MarkItDown, then summarizing, extracting, or analyzing the content.

## What It Does

- Converts local files such as PDF, Word, Excel, PowerPoint, HTML, CSV, JSON, XML, EPUB, images, audio, Jupyter notebooks, and ZIP archives into Markdown.
- Preserves useful document structure such as headings, paragraphs, tables, lists, and sheet-like content when MarkItDown can extract it.
- Uses local processing by default and avoids uploading user files to third-party services.
- Guides users through a beginner-friendly MarkItDown setup when the CLI is missing or broken.
- Prefers an isolated Python virtual environment for dependency installation.

## When To Use

Use this skill when a user asks Claude Code to:

- Read or summarize a local document.
- Parse PDF, Word, Excel, PowerPoint, image, audio, HTML, CSV, JSON, XML, EPUB, notebook, or ZIP files.
- Convert a local file into Markdown.
- Extract text, tables, or structured content from a document.

Example prompts:

```text
阅读这个 PDF 并总结
解析这个 Excel 表格
把这个 Word 转成 Markdown
提取图片里的文字
```

## Installation

Copy this directory into your Claude Code skills folder:

```bash
~/.claude/skills/markitdown-reader
```

The skill file should be located at:

```bash
~/.claude/skills/markitdown-reader/SKILL.md
```

## Dependency

This skill uses Microsoft MarkItDown locally.

Recommended package:

```bash
pip install 'markitdown[all]'
```

For a cleaner setup, use a virtual environment with Python 3.10+:

```bash
python3.12 -m venv ~/.local/venvs/markitdown
~/.local/venvs/markitdown/bin/python -m pip install --upgrade pip
~/.local/venvs/markitdown/bin/pip install 'markitdown[all]'
~/.local/venvs/markitdown/bin/markitdown --help
```

## Safety Notes

- Do not overwrite the original document.
- Do not upload sensitive files to third-party services unless the user explicitly asks.
- Ask before installing dependencies or enabling OCR, audio, or network-dependent extras.
- If MarkItDown is missing or broken, explain the issue before installing anything.

## License

MIT
