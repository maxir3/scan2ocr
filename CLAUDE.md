# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A CLI toolset for scanning documents, converting them to black-and-white PDFs, and running OCR to produce searchable PDFs. There are two main scripts:

- **`scan2file`** — Python 3 script. Drives a physical scanner via SANE (`scanimage`), optimizes images (via ImageMagick `magick`), and OCRs via `pdfsandwich` (which wraps tesseract). Supports single-page and multi-page mode.
- **`ocrscript`** — Bash script for file manager context menus: a thin wrapper around `scan2file -m ocr --no-review -t 60 --deskew`, writing `<first input>.bw.ocr.pdf` and moving the originals to `done/` on success. It used to rebuild the chain itself (merge2pdfbw + pdfsandwich) and missed fixes made in scan2file. Not tracked in git (`.gitignore`); only the local copy exists, and its tests in `tests/run` are skipped where it is absent.
- **`merge2pdfbw`** — Bash script. Merges images/PDFs into one Group4 B/W PDF, `<first-input>.bw.pdf`. Inputs are copied to fixed names in a temp directory before magick sees them (brackets in a filename are subimage syntax to magick), and images are converted with `-units PixelsPerInch -density <dpi>` so the page keeps its real size — PNG stores pixels per *centimetre*. `-o out.pdf` names the output, `-f` allows replacing an existing one (without it: error). Before the threshold, alpha is removed and the page is levelled with `-level black,paper` (range at least `MIN_RANGE`=0.4) — not `-auto-level`, which counted the rasterized page's alpha channel into the range and blackened grey pages, and turned an empty sheet's noise into speckles.

## External dependencies

- `sane` / `scanimage` — scanner access (scan2file only)
- `imagemagick` / `magick` — image format conversion, B/W threshold optimization, and rotation; requires IMv7
- `feh`, `display`, `eog`, or `xdg-open` — image preview during scanning (first found is used)
- `pdfsandwich` — OCR orchestrator (wraps tesseract); used by all scripts
- `merge2pdfbw` — merges images/PDFs into a single B/W PDF (standalone); lives in this repo, needs poppler (`pdfseparate`, `pdfunite`)
- `poppler` / `pdftoppm` — renders PDF inputs of `-m ocr` (ImageMagick 7.1.2 reads only the first page of a PDF)
- `tesseract` — OCR engine (invoked by pdfsandwich)
- `python-prompt_toolkit` — live autocomplete in filename prompt (optional; falls back to readline)
- `chafa` — inline image page overview (optional; falls back to a character grid). Only produces a real image when the terminal speaks the kitty graphics protocol (ghostty) or sixel (foot); Alacritty supports neither.
- `poppler` / `pdftotext` — text extraction for LLM filename suggestion (optional, `--llm` only)
- `ollama` — local LLM for filename suggestion (optional, `--llm` only); default model: `mistral`. Reached over HTTP at `localhost:11434`, not as a binary. `llm_rename()` checks `ollama_running()` first and skips the step silently when the server is down — it is a convenience, never a reason to fail or nag. The date prefix of the suggestion is the document's own date (`document_date()`: first date in the text that is not in the future), today only as a fallback — taken by regex, not from the LLM, which invents dates

## Configuration (scan2file)

Defaults live in the header of `scan2file`; `load_config()` reads `~/.config/scan2file.conf` (`$XDG_CONFIG_HOME`, or `$SCAN2FILE_CONFIG`) over them at import time, before argparse takes `Threshold` and `OverviewMode` as its defaults. Precedence: header < config file < command line. Format is `key = value`, keys are the variable names in any case, each value takes the type of its default (wrong type → exit with file:line, unknown key → warning).

```ini
# ~/.config/scan2file.conf  (or the file named by $SCAN2FILE_CONFIG)
device = dsseries                 # SANE device name; run `scanimage -L` to find yours
AdditionalScanOptions = --mode Gray   # Gray | Lineart | Color
Threshold = 65                    # default B/W threshold in percent; override with -t
BlankInkPercent = 0.1             # pages below this ink coverage are flagged as blank
OverviewMode = auto               # default for --overview: auto|graphics|window|text|off
OcrThreads = 0                    # pages OCRed in parallel; 0 = one per CPU
ColorJpegQuality = 85             # JPEG quality of colour PDFs from -m scan -c
OllamaModel = mistral             # ollama model for --llm; empty to disable
OllamaURL = http://localhost:11434
SaveFormatScanOnly = pdf
SaveFormatOCR = pdf
TempFormat = pnm                  # intermediate image format
```

The test harness always sets `SCAN2FILE_CONFIG` to a file in the scenario's work directory, so a real config on the machine cannot change what the tests see.

## Usage

```bash
# Single page scan + OCR — filename prompted interactively before scanning
./scan2file

# With explicit output name (skips filename prompt)
./scan2file -o OutputName

# Multi-page scan + OCR
./scan2file -mu
./scan2file -o OutputName -mu

# Scan only (no OCR)
./scan2file -m scan

# OCR existing images/PDFs (reviewed like a multi-page scan, no [n] rescan)
./scan2file -m ocr -o OutputName photo.jpg letter.pdf
./scan2file -m ocr --no-review -o OutputName photo.jpg   # batch, no prompts

# With LLM filename suggestion after OCR (requires ollama)
./scan2file --llm

# Custom B/W threshold, straighten skewed pages, crop borders
./scan2file -t 55
./scan2file --deskew          # ~4s extra per page
./scan2file --trim            # aggressive: removes all white margin

# Keep intermediate files for debugging
./scan2file --keep-temp

# Page overview rendering (default: OverviewMode, shipped as auto)
./scan2file -mu --overview window    # contact sheet in the image viewer
./scan2file -mu --overview text      # force the character grid
./scan2file -mu --overview off       # no overview at all
```

## Interactive scan flow

When no `-o` is given, an interactive filename prompt appears before scanning. It offers live autocomplete (substring match) from existing PDFs in the current directory and live validation (existing filenames and invalid names are rejected). Requires `python-prompt_toolkit`; falls back to readline otherwise.

After each page is scanned and optimized, the page is drawn **in the terminal** — in single- and multi-page mode alike — and a **single keypress** (no Enter needed) is read. The image viewer is not opened automatically; `v` opens it when a closer look is needed. The prompt shows ink coverage, current threshold and rotation:

```
  ┌──────────────────────────────┐
  │            Page 3/5          │
  ├──────────────────────────────┤
  │        (page thumbnail)      │
  └──────────────────────────────┘
Page 3/5 [12.4% ink, thr 65%, rot 90]
[Enter] keep  [v] view  [n] rescan  [r] rotate  [t] threshold  [d] drop  [b] back  [q] done:
```

- **Enter** — keep page (in multi-page mode: move to next page / scan a new one)
- **v** — open the full-size page in the image viewer; it stays open, so rotating while looking at it works
- **r** — rotate 90° clockwise; repeat as needed
- **t** — change the B/W threshold for this page and re-render
- **n** — rescan this page into the same slot
- **d** — drop this page (multi-page only)
- **b** — go back to the previous page to fix it (multi-page only, from page 2 on)
- **q** — abort (single-page) or keep this page and proceed to OCR (multi-page)

Thumbnails are **fitted and letterboxed, never stretched** (`-resize` + `-extent`, not `-resize …!`). That is the whole point of the preview: a rotated page shows up as a landscape band, and distortion is visible instead of being normalised away. A half-block cell holds 1×2 pixels and displays roughly square, so the pixel grid is `cols × rows*2` — which is why the overview tile is 26×18 for A4 (26/36 ≈ 0.72 ≈ 210/297) rather than 26×14.

With `--overview off` there is no terminal preview, so the viewer opens automatically as it did before.

In a terminal that answers the capability probe (sixel in foot, the kitty protocol in ghostty), the per-page preview is drawn as a **real image** too, not just the overview — `page_preview_graphics()`. chafa has no PNM loader, so the page goes through `magick … png:-` first.

`--probe-terminal` reports what was detected and which backend that selects, then exits. Use it instead of guessing why a terminal shows character art.

Three terminal-handling rules that were learned the hard way:

- **`tty.setraw(fd)` defaults to `TCSAFLUSH`, which discards type-ahead.** Both raw-mode switches pass `TCSANOW` instead, or a key pressed while a page is still being scanned is silently lost.
- **Child processes get `stdin=DEVNULL`.** `magick`, `scanimage`, `pdfsandwich` and the image viewer would otherwise inherit the terminal and could eat keystrokes meant for the prompt.
- **Raw keys are read with `os.read(fd, …)`, never `sys.stdin.read(1)`.** The buffered reader pulls a whole `ESC [ A` into Python's own buffer, where `select()` on the fd no longer sees it, so the rest came back as two more keys. For the same reason the capability probe collects bytes and decodes them once as UTF-8: a key typed during the probe may be multi-byte (`ä` decoded as latin-1 became `Ã` and `¤`).

Arrow and function keys arrive as an ESC sequence; `read_key()` drains and ignores the whole sequence instead of treating ESC, `[` and `A` as three separate keys that each redraw the prompt.

Keys that arrive during the capability probe are not thrown away either: whatever is not part of the two expected replies is kept in `_pending_input` and served by the next `read_key()`.

Pages whose ink coverage falls below `BlankInkPercent` are flagged with a blank-page warning before the prompt.

## Page overview

In multi-page mode, **o** shows all pages scanned so far, and the same overview appears automatically before the OCR run (the last chance to fix something before the expensive step):

```
[Enter] continue  [e] edit pages  [q] abort
```

`e` re-enters the page review starting at page 1. After **o**, the single-page viewer stays closed until the user dismisses the overview — otherwise it would pop straight back over it (`want_viewer` in `review_page`).

Three rendering paths, chosen by `--overview`, whose default is the `OverviewMode` config variable:

- **graphics** — `magick montage` builds a labelled contact sheet, piped to `chafa`. Used when `chafa` is installed *and* the terminal answers the capability probe. Real thumbnails inside the terminal.
- **window** — the same contact sheet, opened in the image viewer (`feh` etc.). Real thumbnails in *any* terminal, at the cost of a window. This is the option for Alacritty, which supports no graphics protocol.
- **text** — a box grid drawn with `magick`-downscaled character thumbnails. Labels stay real text, which is why this is preferred over rasterizing the contact sheet into character art.

`auto` walks these in order: **graphics** (terminal can show pixels) → **window** (an image viewer exists) → **text**. Opening a viewer in `auto` is deliberate: the script already opens one for every page, and character art is the weakest of the three. `--overview text` insists on staying inside the terminal.

Protocol detection sends a kitty graphics query followed by a DA1 request in one round trip (`detect_graphics_protocol`); terminals that ignore the first still answer the second. `sixel` is recognised via DA1 attribute `4`. The result is cached for the process.

Two traps worth remembering here:

- **chafa cannot read PNM.** Its loaders are AVIF, GIF, HEIF, JPEG, JXL, PNG, QOI, SVG, TIFF, WebP, XWD — the page previews are PNM, so everything goes through `magick montage … png:-` first.
- **Never hand magick a user-controlled output path.** It expands format specifiers in output *filenames*: `-o "Rabatt 50%"` produced `Rabatt 50%-0.pdf`. All magick writes go through `magick_write()`, which takes `<format>:-`, captures stdout and writes the file from Python.

The raw scan is never modified. Every preview is re-rendered from it with the pipeline `deskew → threshold → trim → rotate`, so rotation and threshold can be changed in any order without loss.

On scanner error (e.g. feeder empty), temp files are cleaned up and the user is prompted to insert a document and retry. All intermediate files live in a private directory from `tempfile.mkdtemp(prefix='scanner_')`, removed on exit via `atexit` regardless of how the script terminates, unless `--keep-temp` is given. It is a directory rather than a filename prefix on purpose: the prefix carries the output name, and a glob over it treated `[2026]` as a character class. Output filename and size are printed on completion.

## Pipeline overview

**scan2file (scanocr mode):**
1. `scanimage` → `<prefix>_NNN.pnm` (raw, never modified)
2. `magick` with optional `-deskew`, `-threshold 65%`, optional `-trim`, optional `-rotate` → `<prefix>_NNN.prep.pnm`
3. `magick -density <resolution> -units PixelsPerInch [-compress Group4] <all prep files>` → `<prefix>.merged.pdf` (PNM carries no DPI; without `-density` the page comes out at 72 dpi, and pdfsandwich clamps the oversized page to A3). Colour (`-c`) gets `-compress JPEG` only in `-m scan`, where this PDF is the output (uncompressed: 26 MB per A4 page); before OCR it stays lossless, because pdfsandwich re-encodes the page as JPEG anyway
4. `pdfsandwich -nopreproc -layout none -lang deu -resolution <resolution> [-nthreads N] [-rgb]` → `Output.pdf` (without `-resolution` pdfsandwich rasterizes at 300 dpi regardless of the scan; without `-rgb` it rasterizes every page as 1-bit black and white, so `-c` passes `-rgb`). Pages are OCRed in parallel, one tesseract per page: `-nthreads` is only passed when `OcrThreads` is non-zero, otherwise pdfsandwich uses one thread per CPU. `OMP_THREAD_LIMIT=1` caps tesseract's own OpenMP threads, which would otherwise oversubscribe the cores. The progress bar counts pages *started* (the `Processing page N.` lines arrive in any order) and shows `done` only when pdfsandwich exits. An earlier `-nthreads 1` existed solely so the bar could assume page N-1 was finished when page N began.

Each page gets a unique, never-reused numeric id; page order lives in the page list, not in the filenames. Commands are built as argv lists, so paths with spaces work.

**scan2file -m ocr FILE...:** instead of step 1, `load_input_pages()` turns every input into raw pages: copied to a fixed name in `input_NNN/` and converted there with `cwd` (brackets and `%` in names never reach magick; same basenames from two folders cannot collide). PDFs go through `pdftoppm -r <resolution> [-gray]` — ImageMagick 7.1.2 read only the first page of a PDF. Images are resampled from the dpi they claim to `-r` (claims below 150 dpi, typical for phone photos, count as `-r`), with `+adjoin` so a multi-page TIFF stays several pages. Greyscale pages are levelled (`level_arg()`, same rule as merge2pdfbw) so grey paper becomes white. From there the normal pipeline runs: review (`args.multi` forced on, `can_rescan=False`), overview, merge, OCR. `--no-review` skips review, overview and the terminal probe.

**ocrscript:**
1. Check inputs; output name `<first>.bw.ocr`, with a timestamp if that exists
2. `scan2file -m ocr --no-review -t 60 --deskew -o <name> -- <inputs>` (threshold 60 and deskew keep the results of the old chain, whose pdfsandwich ran unpaper; override with `THRESHOLD=` / `DESKEW=0`)
3. Move originals to `done/`, only after success

## Language codes

`scan2file` accepts `-l ger` (mapped internally to `deu` for tesseract/pdfsandwich). `ocrscript` uses scan2file's default.

## Tests

`./tests/run` exercises the whole scan flow without a scanner — `scanimage`,
`feh` and `pdfsandwich` are stubbed in `tests/fakebin/` — plus `-m ocr`,
`merge2pdfbw` and (if present) `ocrscript`. Run it after touching any of them;
it exits non-zero on failure.

Scenarios run twice over, through pipes **and** through a real pseudo terminal.
The pty half is not redundant: with a pipe `sys.stdin.isatty()` is false, so
raw-mode key reading, the automatic terminal preview and the graphics protocol
probe never execute. See `tests/README.md`.

## Known limitations / TODO

See `TODO` for the full list and deferred ideas.

- ADF (automatic document feeder) multi-page not supported
