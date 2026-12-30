# 📖 PDF Reader

*[Versão em português](README.md)*

A PDF reader for guided reading: a marker moves word by word, and **focus mode** dims the surrounding text, leaving
only the current line lit. It also reads aloud, with neural voices that run on your own computer, offline.
Windows. **Free and open source** (GPL-3.0). This repository only holds the downloads: the source code is at
[ggekkos/pdf_reader](https://github.com/ggekkos/pdf_reader).

**⬇️ [Download the latest version](https://github.com/ggekkos/pdf-reader-releases/releases/latest)**: `PDFReader.exe`.
No installation and no Python needed: just download and open it. Verify the file with `SHA256SUMS.txt` (see below).

## How to use
1. Download `PDFReader.exe` from the [Releases](https://github.com/ggekkos/pdf-reader-releases/releases/latest) page
   and open it. If you like, move it to a permanent folder and create a shortcut.
2. On the home screen, click to open a PDF or drag the file onto the window. Recent files and "continue reading"
   are there.
3. **Space** starts/pauses reading. The **Aa** button changes theme (dark, light, sepia, black), font, size, line
   spacing, column width, speed and voice.

Features:
- Word marker and focus mode, each can be turned on or off.
- **PDF** (or the P key): shows the original PDF page alongside, with the current word marked, to check for
  extraction errors. **Ctrl + mouse wheel** zooms.
- Skips repeated headers, footers and page numbers (can be turned off in **Aa**). Words hyphenated across a page
  turn are joined.
- The PDF's table of contents (**☰** or S) and search that ignores accents and case (**Ctrl+F**).
- Estimated time to the end of the chapter, at the chosen speed.
- Progress is keyed by the PDF's content: moving or renaming the file loses nothing.
- **Read aloud** (**🔊 Listen** or the V key): the sentence being spoken is highlighted and pages turn on their own.

## Voices
There are voices in Brazilian Portuguese, American English and British English ([Piper](https://github.com/OHF-Voice/piper1-gpl)
and [Kokoro](https://github.com/thewh1teagle/kokoro-onnx) engines). Pick one in the same language as the PDF. The
voices don't ship with the app: the first time you use one, the app asks and downloads it (63 to 116 MB) to
`%APPDATA%\PDFReader\voices`. After that it works offline. The full list, with each voice's license, is in the
[source README](https://github.com/ggekkos/pdf_reader#voices). Some (Dii, Miro) are for personal, non-commercial use
only.

## Shortcuts

| Key | Action |
|---|---|
| Space | read / pause (or stop the voice) |
| V | read aloud / stop |
| ↑ ↓ | previous / next line |
| ← → | previous / next word |
| PgUp PgDn | previous / next page |
| P | show / hide the original PDF |
| Ctrl + wheel, Ctrl+= / Ctrl+- / Ctrl+0 | zoom the original PDF |
| S | table of contents |
| Ctrl+F, F3 / Shift+F3 | search, next / previous |
| Ctrl+O | open PDF |
| Esc | back to home |
| Click | jump to the word |

## Windows: SmartScreen warning
The `.exe` isn't digitally signed, so Windows may show the SmartScreen warning ("Windows protected your PC").
Verify the file with `SHA256SUMS.txt` and click **More info → Run anyway**.

**Verify the download:** in PowerShell, in the download folder, run `Get-FileHash .\PDFReader.exe` and compare with
the line in `SHA256SUMS.txt`. Only download from the official
[Releases](https://github.com/ggekkos/pdf-reader-releases/releases/latest) page: another copy may have been altered.

Each `.exe` is built by this repository's GitHub Actions, straight from the public source code; each version's
notes say which commit it came from.

## Where the data lives
Preferences and progress in `%APPDATA%\PDFReader\data.json`, voices in `%APPDATA%\PDFReader\voices`. To remove
everything, delete `PDFReader.exe` and that folder.

## Problems and suggestions
Open an [issue](https://github.com/ggekkos/pdf-reader-releases/issues).

## License
Free software under the [GPL-3.0](LICENSE) (or later), provided "as is", without warranty. The complete source code
is at [ggekkos/pdf_reader](https://github.com/ggekkos/pdf_reader).
