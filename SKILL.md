---
name: markitdown-reader
description: Use this skill whenever the user asks to read, parse, summarize, extract, convert, or analyze local documents or files such as PDF, Word, Excel, PowerPoint, images, audio, HTML, CSV, JSON, XML, EPUB, Jupyter notebooks, or ZIP archives. This skill should trigger for prompts like “帮我读这个PDF”, “解析这个Word/Excel”, “把文件转Markdown”, “提取图片里的文字”, or any request where converting files to clean Markdown with Microsoft MarkItDown would help before analysis. Treat uppercase and lowercase file extensions as equivalent, including examples like .pdf/.PDF, .docx/.DOCX, .xlsx/.XLSX, .pptx/.PPTX, .jpg/.JPG, and .png/.PNG. If MarkItDown is missing or broken, use this skill to guide beginner-friendly local setup after explicit user approval, including Python version checks, virtual environment installation, verification, and conversion.
---

# MarkItDown Reader

Use Microsoft MarkItDown to convert supported local files into Markdown, then read and analyze the generated Markdown.

## What This Skill Does

This skill helps with document and file understanding by using MarkItDown as a local conversion layer before reasoning over content.

Good fits include:

- Reading or summarizing PDF, Word, Excel, PowerPoint, EPUB, HTML, CSV, JSON, XML, Jupyter Notebook, or ZIP files.
- Extracting text from images when MarkItDown/OCR support is available.
- Converting supported documents into Markdown for downstream analysis.
- Preserving useful structure such as headings, tables, lists, and sheet-like content where MarkItDown can extract it.

## Safety Defaults

Prefer local-only processing.

- Do not upload user files to third-party services unless the user explicitly asks and understands the risk.
- Do not process external URLs by default; ask before fetching webpages, YouTube links, or other network resources.
- Do not overwrite the original file.
- Write converted Markdown to a new nearby `.md` file or a clearly named temporary output path.
- For sensitive documents, state that conversion is local when using the local `markitdown` CLI.
- Ask before installing dependencies or enabling OCR/audio/network-dependent extras.

## Dependency Check and Beginner-Friendly Setup

Before conversion, check whether MarkItDown is available:

```bash
command -v markitdown
```

If the CLI exists, use it directly. If it is missing, broken, or not on `PATH`, do not silently fall back. Explain briefly that MarkItDown needs a working local installation, then ask the user for explicit approval before installing or repairing dependencies.

Default install package:

```bash
pip install 'markitdown[all]'
```

Use the full `markitdown[all]` package by default. Do not default to partial extras such as `markitdown[pdf,docx,pptx]`, because they may miss Excel, image, audio, or other supported-file dependencies.

After the user approves installation, diagnose the Python environment before installing:

```bash
python3 --version
python3 -m pip --version
```

MarkItDown should be installed with a modern Python environment. Prefer Python 3.10+; Python 3.11 or 3.12 is ideal. If the default `python3` is older than 3.10, or if `pip install 'markitdown[all]'` installs an old package such as `markitdown 0.0.1a1` or prints `does not provide the extra 'all'`, treat the install as failed due to an incompatible Python/package resolution. Do not keep retrying the same command.

For non-technical users, prefer an isolated virtual environment instead of modifying the global Python environment:

```bash
python3.12 -m venv ~/.local/venvs/markitdown
~/.local/venvs/markitdown/bin/python -m pip install --upgrade pip
~/.local/venvs/markitdown/bin/pip install 'markitdown[all]'
~/.local/venvs/markitdown/bin/markitdown --help
```

If `python3.12` is unavailable, check for `python3.11` or `python3.10` and use the newest available supported version. If no supported Python exists, stop and ask before installing Python with a package manager such as Homebrew. Do not install Python, system packages, OCR tools, Poppler, or audio dependencies without explicit user approval.

After installation or repair, verify both CLI and Python module availability:

```bash
~/.local/venvs/markitdown/bin/markitdown --help
~/.local/venvs/markitdown/bin/python -c "from markitdown import MarkItDown; print('ok')"
```

Use the verified venv CLI path for conversion when the global `markitdown` command is unavailable:

```bash
~/.local/venvs/markitdown/bin/markitdown "<input-file>" -o "<output-file>.md"
```

Only proceed to convert and read the user’s file after verification succeeds. If setup still fails, report the exact failing command and error, identify the likely cause, and ask whether the user wants immediate fallback extraction or continued environment repair.

## Core Workflow

1. Identify the input file path and confirm it is a local file.
2. Choose an output Markdown path that does not overwrite existing user content.
3. Run MarkItDown locally with the verified command. Prefer the global CLI when available:

```bash
markitdown "<input-file>" -o "<output-file>.md"
```

If setup used the isolated virtual environment, use:

```bash
~/.local/venvs/markitdown/bin/markitdown "<input-file>" -o "<output-file>.md"
```

4. Read the generated Markdown.
5. Answer the user's actual request based on the Markdown content.
6. Mention the generated Markdown file path when useful.

## Output Path Guidance

Use predictable names:

- `report.pdf` → `report.md`
- `data.xlsx` → `data.md`
- If `report.md` already exists, use `report.markitdown.md` or another non-conflicting name.

For one-off analysis, a temporary output path is acceptable if it avoids clutter and the user does not need the Markdown file afterward.

## Handling File Types

### PDF / Word / PowerPoint

Convert first, then analyze headings, paragraphs, lists, and tables extracted by MarkItDown.

### Excel / CSV

After conversion, pay attention to sheet names, column names, row structure, and table-like Markdown. If the user asks for quantitative analysis and the Markdown output is insufficient, explain that direct spreadsheet processing may be more reliable.

### Images

Use MarkItDown only when OCR support is installed and appropriate. If OCR fails or dependencies are missing, explain the limitation and ask whether to install OCR-related dependencies or use another available image-reading path.

### Audio

Audio transcription may require extra dependencies or model/network configuration. Ask before attempting audio transcription.

### ZIP Archives

MarkItDown may recursively process supported files inside ZIP archives. Tell the user if the archive could contain many files, and avoid expanding or processing unexpectedly large or sensitive archives without confirmation.

### URLs / YouTube / Webpages

Treat URL processing as network access. Ask before processing URLs unless the user explicitly requested URL conversion.

## Answering Style

After conversion, focus on the user's goal, not the tool mechanics.

Examples:

- If the user asks “总结这个 PDF”, provide a structured summary and cite the converted Markdown path if useful.
- If the user asks “提取这个 Excel 的表格内容”, return the extracted table or key fields.
- If the user asks “转成 Markdown”, report the output `.md` path and any conversion limitations.

## Failure Handling

If MarkItDown fails:

1. Report the exact error briefly.
2. Identify whether the likely cause is missing dependency, unsupported format, file path issue, permission issue, incompatible Python version, wrong package version, or corrupted input.
3. If the output shows `markitdown 0.0.1a1`, `does not provide the extra 'all'`, or no CLI after install, explain that the current Python/pip resolved the wrong package and switch to the modern-Python virtual environment setup after user approval.
4. Suggest the smallest safe next step.
5. Do not repeatedly retry the same failing command without new information.
6. Do not hide a broken MarkItDown setup by silently using another extractor. If a fallback is used, say clearly that MarkItDown setup is still unresolved.

## Python Fallback

If the CLI is unavailable but the Python package is installed and verified, this pattern may be used after checking the environment:

```python
from markitdown import MarkItDown

md = MarkItDown()
result = md.convert("<input-file>")
print(result.text_content)
```

Prefer the CLI for normal use because it is simple, auditable, and produces a concrete Markdown file.
