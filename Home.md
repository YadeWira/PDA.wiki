# PDA

**packDocument Algorithm**: lossless recompression of documents (PDF,
Office, OpenDocument, EPUB, CHM, ...), byte for byte, verified before
writing. **Early development**: the base layer works (the `pda` command,
the `.pda` container and its checks), but every file is still stored as it
is, so there are no compression numbers on this wiki yet. A long-term
project.

    pda a report.pdf          # -> report.pdf.pda
    pda x report.pdf.pda      # -> report.pdf, the same file byte for byte

PDA opens the document, undoes every compression that compresses little
so that it can be redone exactly, sends each stream to the family member
that handles it best, and rebuilds the original identically.

| Project | Formats | Successor of |
|---|---|---|
| [PJA](https://github.com/YadeWira/PJA) | JPEG, JPEG-LS and JPEG 2000 | [packJPG](https://github.com/YadeWira/packJPG) |
| [PMPA](https://github.com/YadeWira/PMPA) | MPEG audio (MP1, MP2, MP3) | [packMP3](https://github.com/YadeWira/packMP3), [packMP2](https://github.com/YadeWira/packMP2) |
| [PRA](https://github.com/YadeWira/PRA) | raster images (PNM, BMP, TIFF, PSD, HDR, ...) | [packPNM](https://github.com/packjpg/packPNM) |
| [PPA](https://github.com/YadeWira/PPA) | the PNG family (PNG, APNG, MNG, JNG) | [packPNG](https://github.com/YadeWira/packPNG) |
| [PAIA](https://github.com/YadeWira/PAIA) | animated images (GIF, WebP, FLI/FLC, ANI, ...) | (new) |
| [POA](https://github.com/YadeWira/POA) | Ogg (Vorbis, Opus, FLAC, Speex, Theora) | (new) |
| **PDA** | documents (PDF, Office, OpenDocument, EPUB, CHM, ...) | (new) |

## Pages

- [[Installing]]: release archives (none yet).
- [[Using pda|Using-pda]]: the commands.
- [[What PDA handles|What-PDA-handles]]: the formats in scope and who handles each stream.
- [[Benchmarks]]: measurements (none yet).
- [[Safety and robustness|Safety-and-robustness]]: the family's guarantees, as they will apply.
- [[Reporting bugs|Reporting-bugs]]: `pda report` (planned).
- [[The zpaq-std plugin|The-zpaq-std-plugin]]: planned.
- [[Library and 7-Zip|Library-and-7-Zip]]: libpda and its method IDs (planned).
- [[Platforms]]: the family's six targets.
- [[Building]]: FreePascal 3.2.2, `./build.sh`.
- [[Source layout|Source-layout]]: what each file does.
- [[FreePascal pitfalls|FreePascal-pitfalls]]: none met yet.
- [[How it works|How-it-works]]: the planned design.
- [[Releases]]: none yet.
- [[FAQ]]

The scope and the stages are in [doc/SCOPE.txt](https://github.com/YadeWira/PDA/blob/main/doc/SCOPE.txt).
