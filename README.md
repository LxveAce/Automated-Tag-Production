<div align="center">

# Automated Tag Creator V5

Each CSV row becomes one print-ready PDF label.

Set the label size in inches and check the live preview. Set the font, size and color for each line and add rivet holes if needed.

[![License: MIT](https://img.shields.io/github/license/LxveAce/Automated-Tag-Production)](LICENSE)
![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12-blue)
![Platform](https://img.shields.io/badge/platform-Windows-lightgrey)

[Features](#features) · [Install](#install-and-run-from-source) · [CSV format](#csv-format) · [Build an EXE](#build-a-standalone-exe) · [Changelog](CHANGELOG.md)

</div>

---

I built this because I was placing text by hand for every batch of equipment tags. Now I set the label size to match the stock, adjust the text placement and export the whole CSV in one click. Each PDF page holds one tag.

This Windows app is part of [ExpertTags](https://experttags.com). Thanks to the people behind CustomTkinter for the desktop controls, ReportLab for the PDFs, pandas for reading CSV files and Pillow for the preview.

---

## Features

- Enter the width and height in inches. The PDF page matches those dimensions.
- Switch between inches and points at any time. The app converts each line’s values automatically.
- Helvetica, Times-Roman and Courier need no extra files.
- Choose a `.ttf` file to use it in the live preview and PDF.
- Set the font size, vertical offset and hex color for up to 10 lines. A color picker is included.
- Draw 2 or 4 rivet hole outlines on the PDF at the diameter and edge margin you choose.
- Pick hex colors for the border, background and hole outlines.
- Use the dropdown to map any CSV column to a line. Leave it on `<auto>` to try `Line1`, `Line 1` and then the column position.
- The reader detects commas, semicolons, tabs and pipes, strips a UTF-8 BOM and reads every cell as text. Identifiers such as `007` and `1.50` print as written, without conversion to `7` or `1.5`.
- The 150 DPI preview updates as you type. Turn on "Preview from CSV" to see the first row.
- Save geometry, fonts, colors and column mappings in a JSON template and load it for the next job.
- When you generate labels, the app saves your settings to `%APPDATA%\AutomatedTagCreator\settings.json`.
- The included bootstrapper packages the Python source as a standalone Windows executable in one click using PyInstaller.

---

## Requirements

- For Python 3.11 or 3.12, use the [python.org](https://python.org) installer, not the Windows Store build.
- Windows (built and tested on Windows 10/11).

---

## Install and run from source

```powershell
# 1. Open PowerShell in the project folder

# 2. Create and activate a virtual environment
python -m venv .venv
.\.venv\Scripts\activate

# 3. Install dependencies
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

# 4. Run
python "Automated Tag Creator V5 by LxveAce -Source Code.py"
```

---

## Print your first batch

1. Set **Label width (in)** and **Label height (in)** to non-zero values (e.g. `6` and `3`).
2. Browse to your **Input CSV** and pick an **Output PDF** path.
3. Set per-line font sizes, vertical heights, and colors as needed.
4. Optionally enable **Rivet holes** and set the hole size and edge margin.
5. Use **Header Mapping** to assign CSV columns to lines, or leave it on `<auto>`.
6. Flip on **Preview from CSV** to check that the first row renders the way you want.
7. Click **Generate PDF**.

---

## CSV format

Use commas, semicolons, tabs or pipes, with or without a UTF-8 BOM. The app looks up the text for each line in this order.

| Priority | How the column is chosen |
|----------|--------------------------|
| 1 | Header Mapping dropdown uses the exact column name you picked |
| 2 | A column named `Line1`, `Line 1`, `line1`, `line_1`, `LINE1`, or `LINE 1` |
| 3 | Positional fallback uses the column at index *i* for line *i* |

Include at least one data row. An empty file or a header alone triggers an error because a zero-page PDF won't open.

---

## Build a standalone EXE

Run `Bootstrapper 1.1.1.bat` to create the virtual environment and install dependencies. It builds a single windowed EXE outside OneDrive and prints the local output path.

To build it yourself, activate the virtual environment and run this command.

```powershell
pyinstaller --noconfirm --onefile --windowed `
    --name "Automated Tag Creator V5 by LxveAce" `
    "Automated Tag Creator V5 by LxveAce -Source Code.py"
```

The executable lands in `dist\`. Useful flags: `--icon path\to\icon.ico` to embed an icon, `--clean` to clear the PyInstaller cache first.

> PyInstaller builds for the OS it runs on. Build the Windows EXE on Windows.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Blank PDF | Label width/height must be > 0. Any line left at size 0 falls back to 12 pt, so text still shows but may not match your layout. Set explicit sizes. |
| CSV not read | Check the file path. The parser auto-detects the delimiter and strips a BOM; use Header Mapping if your columns aren't named `Line1`, `Line2`, … |
| Wrong interpreter in VS Code | `Ctrl+Shift+P` → **Python: Select Interpreter** → pick the `.venv` entry, then reload the window. |
| PyInstaller not found | Run `python -m pip install pyinstaller` inside the activated venv. |

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md). The app reads its version from `__version__` in the Python file.

---

## License

The MIT license is in [LICENSE](LICENSE).

## Disclaimer

Provided **as-is** under the MIT license, with no warranty. Always check generated tags against your stock, printer, and scanner before any production run.

---

## Connect

**Discord:** [discord.gg/lxvelabs](https://discord.gg/lxvelabs) · **GitHub:** [@LxveAce](https://github.com/LxveAce) · **Email:** LxveLabs@proton.me (business) · lxveace@proton.me (direct) · **Site:** [experttags.com](https://experttags.com)

Built by LxveAce · part of the ExpertTags label toolset
