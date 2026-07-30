<div align="center">

# 📈 xlsx-mit

### Excel superpowers for Claude Code — powered by openpyxl

*Open, build, and fix spreadsheets without ever hand-typing a number that a formula should own.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-Claude%20Code-8A63D2)
![Status](https://img.shields.io/badge/status-active-success)

[What is it?](#-what-is-this) ·
[Installation](#-installation) ·
[How it activates](#-how-it-activates) ·
[Features](#-key-features) ·
[Structure](#-repository-structure) ·
[Author](#-author) ·
[License](#-license)

</div>

---

## 📖 What is this?

`xlsx-mit` is a [Claude Code](https://claude.com/claude-code) **Skill** that teaches the agent how
to work with spreadsheets the right way. Instead of improvising ad-hoc scripts every time a `.xlsx`,
`.xlsm`, or `.csv` file shows up in a conversation, Claude follows a battle-tested workflow built on
[**openpyxl**](https://openpyxl.readthedocs.io/), the standard Python library for Excel files.

The skill covers the full lifecycle: reading and analyzing an existing workbook, creating one from
scratch, editing it safely, formatting it to look professional, recalculating formulas, and
proofreading every text cell before handing the file back. It also encodes hard-won lessons about
running Python on Windows — UTF-8 flags, console-safe text handling, and where the skill actually
lives depending on whether you're running opencode or Claude Code.

It's designed to activate automatically whenever a spreadsheet is the primary input or output of a
task — no need to ask for it by name.

## ✨ Key features

| Capability | Description |
|---|---|
| 📂 **Open & analyze** | Reads `.xlsx` files with `extract_text.py`, dumping every sheet as TSV — either raw formulas or cached values. |
| 🏗️ **Create from scratch** | Builds new workbooks with openpyxl: sheets, headers, styled cells, column widths, number formats. |
| ✏️ **Edit existing files** | Inserts/deletes rows and columns, adds sheets, updates cells on existing workbooks without losing formulas. |
| 🧮 **Real formulas, not hardcoded values** | Always writes `=SUM(B2:B9)` instead of pasting a computed number, so the sheet stays dynamic and auditable. |
| 💰 **Financial-model conventions** | Blue = inputs, black = formulas, green = cross-sheet links; currency/percentage number formats; assumptions isolated in their own cells. |
| 🎨 **Formatting** | Fonts, fills, alignment, column widths, and number formats via openpyxl's styling API. |
| 🔁 **Recalculate & catch errors** | `recalc.py` uses LibreOffice (when available) to recompute formulas and flag `#REF!`, `#DIV/0!`, and similar errors. |
| 🔤 **Convert tabular data** | Works across `.xlsx`, `.xlsm`, and `.csv` for cleaning and reshaping messy tabular data. |
| ✅ **Mandatory proofread step** | `spellcheck.py` scans every text cell (ignoring numbers and formulas) and flags likely mistakes before the file is delivered. |
| 🪟 **Windows-first, UTF-8 safe** | Every script runs with `python -X utf8`, and text/CSV content is written through the file tool — never through a console pipe — to avoid cp1252 corruption. |

## 🚀 Installation

### Global install (recommended)

```bash
# Windows
cd C:\Users\<your-user>\.claude\skills
git clone https://github.com/darce07/xlsx-mit-claude-skill.git xlsx-mit

# macOS / Linux
cd ~/.claude/skills
git clone https://github.com/darce07/xlsx-mit-claude-skill.git xlsx-mit
```

### Per-project install

```bash
cd /path/to/your/project
mkdir -p .claude/skills
cd .claude/skills
git clone https://github.com/darce07/xlsx-mit-claude-skill.git xlsx-mit
```

Restart Claude Code and the skill will appear automatically — no extra configuration needed.

> The skill also works under [opencode](https://opencode.ai), where it resolves its own directory
> at runtime instead of hardcoding a path (`.config/opencode/skills/xlsx-mit` or
> `.claude/skills/xlsx-mit`, whichever exists).

## 🎯 How it activates

Claude triggers `xlsx-mit` whenever a spreadsheet is the primary input or output of the task —
you don't need to mention the skill by name. Typical triggers:

- "Open this `.xlsx` and tell me what's in it"
- "Add a column that computes the year-over-year change"
- "Fix the formatting on this spreadsheet"
- "Build a budget tracker from scratch"
- "Clean up this messy `.csv` and convert it to a proper table"
- Any message that references a spreadsheet file, even casually

It does **not** activate when the main deliverable is a Word document, PDF, or PowerPoint file —
those are handled by their own dedicated skills.

## 🏗️ Repository structure

```
xlsx-mit/
├── SKILL.md              # Core instructions Claude follows (English, by design)
├── LICENSE                # MIT
├── README.md               # You are here
└── scripts/
    ├── extract_text.py     # Dumps each sheet as TSV (formulas or cached values)
    ├── spellcheck.py        # Flags likely mistakes in text cells (proofread step)
    └── recalc.py             # Recalculates formulas and scans for errors (needs LibreOffice)
```

All bundled scripts are MIT-licensed and must be run with `python -X utf8` for reliable text
handling on Windows.

### Dependencies

| Library | Status | Used for |
|---|---|---|
| **openpyxl** | ✅ required | Reading, writing, editing, formulas, formatting |
| **pandas** | ⚠️ optional | Extra analysis (`pip install pandas`) |
| **LibreOffice (`soffice`)** | ⚠️ optional | Formula recalculation via `recalc.py` |

## 👤 Author

**darce07**
- GitHub: [@darce07](https://github.com/darce07)

## 📄 License

MIT — see [LICENSE](LICENSE).

This is an independent skill: its own guide and scripts built on top of the **openpyxl** library
(MIT) and the open **OOXML (ECMA-376 / ISO/IEC 29500)** standard. It is not derived from any
proprietary third-party skill.

---

<div align="center">

*Every cell a formula can hold, held by a formula.*

</div>
