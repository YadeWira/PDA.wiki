# What PDA handles

> **Not yet.** PDA is at the concept stage: there is no code and no release. This page fills in with the first release; until then the plan is in [doc/SCOPE.txt](https://github.com/YadeWira/PDA/blob/main/doc/SCOPE.txt).

## Documents in scope (planned)

| Priority | Group | Formats |
|---|---|---|
| High | PDF and PostScript | .pdf .ps .eps .ai .djvu |
| High | ZIP based | OOXML (.docx .xlsx .pptx .vsdx ...), ODF (.odt .ods .odp ...), .epub, iWork, .xps .oxps, .cbz .cbr .cb7, .hwpx, .ofd |
| Medium | OLE2 | .doc .xls .ppt and templates, .vsd .pub .msg .mpp .one .hwp |
| Medium | Text with embedded binaries | .rtf .mht .eml .fodt .fods |
| Medium | Compiled help and e-books | .chm .mobi .azw .azw3 .fb2 |
| Low | Nearly extinct and old binary formats | .lit .lrf .hlp, StarOffice, Works, .wpd .lwp .qxd .indd ... |

Text-only formats (.txt, .md, .tex, ...) are not PDA's: they belong to a
text compressor such as [tovyCT](https://github.com/YadeWira/tovyCT).

## Who handles each stream

| Stream | Handled by |
|---|---|
| JPEG, JPEG 2000 | PJA |
| PNG | PPA |
| raw images, BMP, TIFF, PICT, PCX | PRA |
| MP1, MP2, MP3 | PMPA |
| GIF, WebP | PAIA |
| Ogg | POA |
| XML, HTML, CSS, JS, PDF content streams | tovyCT |
| fonts, WMF/EMF, PDF structure | PDA's own models (later) |

## Precompression

Every compression that compresses little is undone and redone byte for
byte: store, deflate (shared with PPA), LZW (shared with PAIA), bzip2,
LZ4, LZ5, LZO, Snappy, low-level zstd and Brotli, LZX, old ZIP methods,
LHA, ARJ. The first versions do store and deflate only.

Not undone: LZMA, high-level zstd and Brotli, compressed RAR, anything
encrypted. They pass through as bytes.

The full tables are in [doc/SCOPE.txt](https://github.com/YadeWira/PDA/blob/main/doc/SCOPE.txt).
