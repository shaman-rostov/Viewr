# Compatibility

## macOS

Viewr requires **macOS 12.0 Monterey or newer**:

- macOS 12 Monterey
- macOS 13 Ventura
- macOS 14 Sonoma
- macOS 15 Sequoia
- macOS 26 Tahoe and newer

---

## Hardware

Viewr is a Universal app: it runs natively on Macs with **Apple silicon** (`arm64`) and with **Intel** processors (`x86_64`).

---

## File Formats

| Kind | Formats |
| --- | --- |
| Pictures | JPEG, PNG, HEIC/HEIF, TIFF, BMP, GIF (animated GIFs play) |
| Documents | PDF |
| Text and code | TXT, LOG, RTF, Markdown, JSON, XML, CSV, TSV, YAML, INI and config files, HTML, CSS, JavaScript (JS, JSX, TSX), Swift, Python, Java, C/C++, shell scripts (SH, ZSH), SQL |
| Video | MP4, MOV, M4V, AVI, MKV, WebM, 3GP, MPEG, MTS/M2TS |
| Audio | MP3, M4A, AAC, WAV, AIFF, CAF, FLAC |

Viewr plays video and audio with macOS's own decoders. MP4, MOV and M4V play everywhere; AVI, MKV, WebM, MPEG and MTS files are listed, but play only if macOS supports the codecs inside them — otherwise Viewr says the file can't be played.

---

## Reporting Compatibility Problems

If a file does not open or show correctly, open a [GitHub Issue](https://github.com/shaman-rostov/Viewr/issues) with the macOS version, Mac model, Viewr version and the file's type — and a sample file if you can share it.
