# Tests

Runs the whole scan flow without a scanner. `scanimage`, `feh` and
`pdfsandwich` are replaced by the stubs in `fakebin/`, which are put in front
of `PATH`; test pages are rendered with `magick` and cached in
`$TMPDIR/scan2file-testpages`.

```bash
./tests/run          # everything
./tests/run -v       # print the transcript of failing scenarios
```

Exits non-zero if anything fails. Needs `magick` and poppler (`pdfinfo`,
`pdftoppm`, `pdfunite`, `pdfseparate`); nothing else, and no scanner.

Besides the scan flow it covers `-m ocr`, `merge2pdfbw`, the config file,
the document date for `--llm`, and `ocrscript` — the last only where the
untracked script exists; otherwise it prints `skip`.

Every scenario gets `SCAN2FILE_CONFIG` pointing into its own work directory,
so a real `~/.config/scan2file.conf` cannot change what the tests see.

## Why two ways of driving the script

**Pipe scenarios** feed keystrokes through stdin. Fast, and enough for flow,
filenames and page bookkeeping.

**Pty scenarios** run the script inside a real pseudo terminal and answer its
device-attributes query the way a terminal would. This is not redundant: with
a pipe, `sys.stdin.isatty()` is false, so raw-mode single-key reading, the
automatic terminal preview and the graphics protocol probe never execute. Two
bugs have already hidden in exactly those paths — pipe tests could not have
found either.

`harness.DA1_NO_GRAPHICS` answers like Alacritty (no sixel);
`harness.DA1_SIXEL` claims sixel support, which pushes the overview onto the
graphics path.

## What the scenarios protect

Beyond the obvious flow coverage, several scenarios exist because the bug they
describe actually happened:

- **spaces, dots and percent in the output name** — commands used to be built
  as strings and split again, and magick expands format specifiers in output
  *filenames*, turning `Rabatt 50%.pdf` into `Rabatt 50%-0.pdf`.
- **12 pages, back to page 1, rescan** — page files used to be found by
  globbing `prefix_1*`, which also matches `_10`.
- **thumbnail geometry** — the preview exists to show orientation and
  distortion, so it must letterbox instead of stretch. Measured on solid black
  pages, where the inked area is exactly the page. Reintroducing
  `-resize WxH!` makes the portrait and landscape cases fail, as it should.
- **viewer opened only on demand** — the image viewer must stay closed unless
  `v` is pressed (or `--overview off` is given).

## Adding a scenario

Append a `go(...)` call in `pipe_scenarios` or `pty_scenarios`. `expect` and
`reject` take regular expressions matched against the combined output;
`exit_code` checks the status. Keep the name a sentence describing the
guarantee, since that is what a failure prints.

## Type-ahead

Two scenarios, because they hit different code. `preload=True` writes keys
before the script draws anything — those are still in the buffer when the
capability probe runs, so they end up in the script's own pending-input
buffer. `burst_after=N` sends N keys normally, waits, then dumps the rest
while the scanner stub is deliberately slow (`FAKE_SCAN_DELAY`), so they
arrive when nothing is reading them. Only the second one fails if
`read_key()` goes back to `tty.setraw()`'s default `TCSAFLUSH`; the first
passes either way, because the probe already collected the keys.
