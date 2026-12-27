# pdf2md

Convert documents to Markdown on an Apple Silicon Mac. It started as PDF → Markdown and
now bundles three converters in one uv environment:

| Tool | Best for | Notes |
|---|---|---|
| **marker** | PDFs with text and tables, scanned PDFs | Four modes from quick to most accurate (see below); optional LLM clean-up with OpenAI, Claude or Gemini. |
| **docling** | Office files, EPUB, PDFs whose figures you need, RAG chunks | Reads DOCX/PPTX/XLSX/EPUB directly (keeps titles and lists; exports DOCX/PPTX images), exports PDF figures, many input and output formats. |
| **markitdown** | Quick text-only extraction from almost anything | Fastest; no OCR, so scanned PDFs come out empty. |

What you can do with it:

- PDF → Markdown, including scanned PDFs (OCR) and tables
- DOCX, PPTX, XLSX, EPUB, HTML → Markdown; docling also reads DOC, RTF, ODT/ODS/ODP,
  CSV, LaTeX, e-mail, images and Apple Pages/Keynote/Numbers
- Export figures as image files next to the Markdown (docling; marker in balanced/vllm mode)
- Output JSON, HTML or text instead of Markdown, or **chunks** for RAG pipelines
- Let an LLM fix headings, tables and equations (`marker --use_llm`)
- Convert whole folders in one command
- Run local vision models on the Mac (marker's Surya model via llama.cpp, docling `--pipeline vlm` via MLX)

## Setup

Requirements: macOS on Apple Silicon, [uv](https://docs.astral.sh/uv/), and from Homebrew
`pango` (for marker on non-PDF files) and `llama.cpp` (for marker's balanced/vllm modes):

```bash
brew install pango llama.cpp
cd pdf2md
uv sync            # Python 3.12 (see .python-version) and all packages
```

### The `.env` file

`.env` (ignored by git) holds keys and one library setting:

```
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
HF_TOKEN=...                      # optional: faster, rate-limit-free model downloads
DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib:/usr/local/lib:/usr/lib
```

None of the tools read `.env` by themselves, so **start commands with
`uv run --env-file .env`**. That passes the keys and the token to the command, and the
`DYLD_FALLBACK_LIBRARY_PATH` line lets WeasyPrint find Homebrew's Pango libraries.
marker needs WeasyPrint for DOCX/PPTX/XLSX/EPUB/HTML: it renders them to a temporary PDF
first. Without that line marker still converts PDFs, and docling/markitdown handle every
format; only marker's non-PDF inputs fail with "WeasyPrint could not import some external
libraries".

**First runs download models** into `~/.cache/huggingface`: marker's fast-mode OCR models
(about 110 MB), docling's layout/table models (about 500 MB) and, for marker's
balanced/vllm modes, the Surya model (1.4 GB).

## Usage

Run every command from the `pdf2md` folder. The examples write to `downloads/<tool>/`
(also ignored by git).

### marker

```bash
uv run --env-file .env marker_single input.pdf --output_dir downloads/marker_single
uv run --env-file .env marker_single report.docx --output_dir downloads/marker_single
uv run --env-file .env marker input_folder --output_dir downloads/marker_single   # whole folder
```

#### marker modes

Pick one with `--mode`; without it marker uses `fast` on this Mac. Times are from this
Mac (13-page text PDF, 3-page scan):

| Mode | How it works | 13-page PDF | 3-page scan | Use it for |
|---|---|---|---|---|
| `no_ocr` | Reads only the PDF's text layer | 5 s | gives nothing | Clean digital PDFs, quickest |
| `fast` (default) | Small ONNX models in Python for layout and OCR | 7 s | 4 s | Everyday use, Japanese digital files |
| `balanced` | Like `fast`, but sends tables, math, CJK text, scanned pages and figures to the Surya vision model | 79 s | 33 s | Scans, PDFs with figures, best tables |
| `vllm` (= `surya`, `accurate`) | Surya vision model on every page | 32 s for 3 pages | 32 s | Hardest layouts |

What the slower modes buy (tested): figures and charts saved as images (`fast` drops
them), document titles kept, formulas as LaTeX, cleaner tables, and no OCR typos on
English scans (`fast` made 5 in 3 pages, e.g. "reseryation").

**Caution for Japanese/Chinese files that already contain text** (digital PDFs, EPUB,
Office): `balanced`/`vllm` re-read CJK pages with OCR instead of using the file's text and
introduce errors (ニアミス → 二アミス, コロンビア → コロンピア, full-width ＨＢＲ → HBR).
Use `fast`, `no_ocr` or docling for those; use `balanced` only for *scanned* Japanese.

`balanced` and `vllm` start a local `llama-server` (llama.cpp) for each command, which
adds about 10–15 s, and stop it at the end. For many single files, add `--keep_server` so
later commands reuse it (a 1-page file then took 6 s instead of 14 s); stop it afterwards
with `pkill llama-server`. The `marker` folder command starts one server for the whole
folder and stops it at the end.

Other useful options:

| Option | Effect |
|---|---|
| `--page_range "0,3-5"` | Convert only these pages (0-based) |
| `--force_ocr` | OCR every page, even with a text layer (fixes garbled text layers) |
| `--keep_headers_footers` | Keep running headers/footers; in `fast` mode this also keeps a title marker would drop as a page header |
| `--output_format json\|html\|chunks` | Other outputs than Markdown |
| `--disable_image_extraction` | Skip images |

#### LLM clean-up (`--use_llm`, default service Gemini)

```bash
# OpenAI (default model gpt-5-mini)
uv run --env-file .env marker_single input.pdf --use_llm \
  --llm_service marker.services.openai.OpenAIService --openai_api_key "$OPENAI_API_KEY" \
  --output_dir downloads/marker_single
# Claude (default model claude-opus-4-8; pick a cheaper one with --claude_model_name)
uv run --env-file .env marker_single input.pdf --use_llm \
  --llm_service marker.services.claude.ClaudeService --claude_api_key "$ANTHROPIC_API_KEY" \
  --output_dir downloads/marker_single
```

The `$OPENAI_API_KEY` in the command line comes from your shell, not from `--env-file`,
so load the keys into the shell first: `set -a; source .env; set +a`. For Gemini use
`--use_llm --gemini_api_key "$GEMINI_API_KEY"` after adding that key to `.env`.
Each LLM call costs money; try a `--page_range` first.

### docling

```bash
uv run --env-file .env docling convert input.pdf --image-export-mode referenced --output downloads/docling
uv run --env-file .env docling convert slides.pptx --image-export-mode referenced --output downloads/docling
uv run --env-file .env docling convert input_folder --output downloads/docling      # whole folder
```

In a folder, a file that fails (for example a scan without the right `--ocr-lang`) is
reported and skipped; the others are still converted, but the command exits with code 1.

`--image-export-mode referenced` saves figures as PNG files in `<name>_artifacts/`
(`embedded` puts them inside the Markdown, `placeholder` leaves them out).

Useful options:

| Option | Effect |
|---|---|
| `--to md\|json\|html\|text\|chunks` | Output format; `chunks` gives RAG-ready chunks |
| `--ocr-mode full_page` | OCR every page (replaces the PDF's text) |
| `--ocr-engine ocrmac` | Use Apple's Vision OCR |
| `--ocr-lang iso:ja` | OCR language: an `iso:` code, or the engine's own code such as `ja-JP` for ocrmac. Plain `ja` is rejected. Needed for scanned non-English pages: docling's default OCR returns nothing for a Japanese scan. For mixed folders list several: `--ocr-lang iso:ja,iso:en` |
| `--no-ocr` | Skip OCR (faster for clean text PDFs) |
| `--pipeline vlm` | Convert with a vision-language model on MLX (default `granite_docling`; downloads the model; not tested here) |
| `--pipeline asr` | Transcribe audio/video. Not tested here: the default Whisper backends (`openai-whisper`, `mlx-whisper`) are not installed, so pick a model that runs on mlx-audio or transformers |

`uv run docling models` lists the VLM and speech models and which backend each uses on
this Mac. Note: docling 2.x needs the `convert` subcommand (`docling convert file.pdf`).

### markitdown

```bash
uv run markitdown input.pdf -o downloads/markitdown/input.md
uv run markitdown book.epub -o downloads/markitdown/book.md
```

### Which tool for which file

| Input | First choice | Why |
|---|---|---|
| Text PDF with tables | marker `fast`; `balanced` for the best tables | Clean tables, drops running headers/footers |
| Scanned PDF (English) | marker `balanced` | No OCR typos in tests; `fast` is 8× quicker with a few typos |
| Scanned PDF (Japanese) | marker `balanced`; also marker `fast`, or docling with `--ocr-engine ocrmac --ocr-lang iso:ja` | 100% / 99% / 99.7% of characters right in a test scan |
| Japanese digital PDF / EPUB / Office | marker `fast`, docling | Keep the file's exact text (see the caution above) |
| PDF with charts/photos you need | docling, or marker `balanced` | Both save figures as images |
| DOCX / PPTX | docling | Keeps the title, bullet lists and images |
| XLSX | marker or docling | marker keeps sheet names as headings |
| EPUB | docling or markitdown | Native readers |
| Anything, text only, fastest | markitdown | No models |

## Updating

```bash
uv lock --upgrade && uv sync
```

`pyproject.toml` has `[tool.uv] override-dependencies` that lift upper bounds set by
marker, surya, pdftext, docling-core, google-genai and sympy, so every package can be on
its latest release; the comment there says which package set each cap. They were checked
on 2026-11-30 by converting PDFs, a scan, DOCX/PPTX/XLSX/EPUB with all three tools (same
output as with the caps), by running marker's balanced and vllm modes, and by calling
marker's OpenAI, Claude and Gemini services. The 2026-12-27 upgrade was re-checked the
same way, except that the LLM services ran against a local mock server, not the real APIs.
**WeasyPrint stays below 64** on purpose: WeasyPrint 64+ changed an API and marker's
DOCX/PPTX/EPUB conversion fails with it. Remove an override once the package that set
the cap allows the newer version, and re-test after big upgrades.

## Troubleshooting

| Message | Fix |
|---|---|
| `WeasyPrint could not import some external libraries` | Use `uv run --env-file .env …` with the `DYLD_FALLBACK_LIBRARY_PATH` line in `.env`, and `brew install pango`. |
| `llama-server binary not found` | `brew install llama.cpp` (needed for `--mode balanced`/`vllm`). |
| `You are sending unauthenticated requests to the HF Hub` | Harmless; add `HF_TOKEN` to `.env` and use `--env-file .env` to silence it. |
| Japanese text has wrong look-alike characters | You used `balanced`/`vllm` on a file with a text layer; use `fast` or docling. |
| A scanned PDF comes out empty | markitdown and marker `no_ocr` have no OCR; use marker `fast`/`balanced` or docling. |
| A `llama-server` keeps running | You used `--keep_server`; stop it with `pkill llama-server`. |
| `Error: The input file … does not exist` from docling | Use `docling convert <file>`, not `docling <file>`. |
| docling: `Markdown export produced empty output` on a scanned non-English PDF | Set the OCR language, e.g. `--ocr-engine ocrmac --ocr-lang iso:ja`. |
| docling: `OcrMac has no model for the OCR language 'ja'` | Write the language as `iso:ja` (or `ja-JP`). |
