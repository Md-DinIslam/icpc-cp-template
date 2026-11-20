# Competitive Programming Reference Sheet (LaTeX Template)

A modular, multi-file LaTeX template for creating an ICPC / Competitive Programming team reference notebook and cheat sheet.

## 📌 Features

- **Multi-File Modular Structure:** Organized into dedicated files under `settings/` and `sections/` for easy maintenance.
- **Compact Multi-Column Layout:** 4-column format to maximize information density.
- **Auto-Generated Table of Contents:** Fast navigation across topics during contests.
- **Comprehensive Topics:**
  - Base template & fast I/O
  - Bitwise operations & tricks
  - C++ STL cheatsheet
  - Strings & String algorithms (KMP, Z, hashing, etc.)
  - Geometry & formulas
  - Sequences, Series & Combinatorics
  - Number Theory & Modular Arithmetic
  - Graph Theory
  - Data Structures (Segment Tree, Fenwick, DSU, etc.)
  - Dynamic Programming
  - Game Theory
  - Testing & Stress Testing scripts

---

## 📁 Project Structure

```text
.
├── GreenEclipse.tex     # Main entry point and document structure (named after your team)
├── images/              # Team / University logos and diagrams
├── settings/            # LaTeX configurations and macros
│   ├── packages.tex     # Imported LaTeX packages
│   ├── page_style.tex   # Page layout, margins, and column setup
│   ├── macros.tex       # Custom macros and code snippet styling
│   └── variables.tex    # Team name, university, and member details
└── sections/            # Individual algorithm and topic notes (.tex)
```

---

## 🛠️ Customization

1. **Update Team Information:**
   Edit [`settings/variables.tex`](file:///media/din/Programming2/Coding/C++/CP_Template_With_Multi_Files/settings/variables.tex):
   ```latex
   \newcommand{\TeamName}{YourTeamName}
   \newcommand{\UniversityName}{Your University Name}
   \newcommand{\MemberOne}{Member 1}
   \newcommand{\MemberTwo}{Member 2}
   \newcommand{\MemberThree}{Member 3}
   ```
2. **Add or Reorder Sections:**
   Add new `.tex` files in `sections/` and include them in [`GreenEclipse.tex`](file:///media/din/Programming2/Coding/C++/CP_Template_With_Multi_Files/GreenEclipse.tex) using `\input{sections/...}`.

---

## 🚀 How to Build

Compile using `latexmk` or `pdflatex`:

```bash
# Using latexmk (recommended)
latexmk -pdf GreenEclipse.tex

# Or using pdflatex (run twice for TOC updates)
pdflatex GreenEclipse.tex
pdflatex GreenEclipse.tex
```
