# Changelog

I use [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) to record notable changes. The version comes from `__version__` in `Automated Tag Creator V5 by LxveAce -Source Code.py`.

## [Unreleased]

## [5.1.0] - 2026-07-22

### Added
- `.gitignore` covering Python caches, virtual environments, and PyInstaller
  build artifacts (`build/`, `dist/`, `*.spec`, `version.txt`).
- The window title and header use `APP_TITLE`. The app name and version now live in `APP_TITLE` and `__version__`.
- The pytest suite in `tests/` checks hex colors, float parsing, CSV input and line mapping. It also checks the page count and empty files in `generate_labels`. Install test dependencies from `requirements-dev.txt`.

### Changed
- **Your old settings won't carry over.** The settings folder now uses the app name, as does the bootstrapper build. On Windows, settings live in `%APPDATA%\AutomatedTagCreator`. Other systems use `~/.automated_tag_creator`. The first run opens with the defaults and saves your settings when you generate labels.
- `generate_labels` now calls `showPage()` once per row. The old tile calculations made no difference because the page and the label are the same size.

### Fixed
- `parse_hex_color` and the preview use the documented black fallback for invalid colors such as `#GGGGGG`. These used to raise `ValueError`.
- `generate_labels` reports an error for empty CSVs and files with just a header. The app used to report success even though the zero-page PDF wouldn't open.
- The bootstrapper's `APP_PY` now includes `-Source Code` so PyInstaller can find the file.
- `robust_read_csv` reads every column as text with `dtype=str`. Values such as `007` and `1.50` used to print as `7` and `1.5`. Blank cells still print as empty lines.
- `csv.Sniffer` could split a single-column header like `Name` into `['Na', 'e']`. Now `robust_read_csv` checks the header for a comma, semicolon, tab or pipe and defaults to a comma.

### Removed
- `README.md` now covers installation, CSV format and the one-click EXE build, replacing `This is what i do.txt`.

## [5.0.0] - 2025-12-23

This was the first public release of the V5 tag and label PDF generator.

### Added
- The CustomTkinter app takes a CSV and creates a PDF with one page per label at the size you specify.
- Choose the label dimensions and a built-in or TTF font. Set the size, vertical offset and hex color for each line. Switch between inches and points and add an optional 2- or 4-hole rivet pattern.
- The CSV reader detects delimiters and strips the UTF-8 BOM. You can map headers, save and load JSON templates, keep your settings and preview changes at 150 DPI.

### Security
- Scrubbed the author's legal name and personal email from the source code,
  in-app branding, and documentation; attributed to the alias **LxveAce**
  (`lxveace@proton.me`).
