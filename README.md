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
   Edit `settings/variables.tex`:
   ```latex
   \newcommand{\TeamName}{YourTeamName}
   \newcommand{\UniversityName}{Your University Name}
   \newcommand{\MemberOne}{Member 1}
   \newcommand{\MemberTwo}{Member 2}
   \newcommand{\MemberThree}{Member 3}
   ```
2. **Add or Reorder Sections:**
   Add new `.tex` files in `sections/` and include them in `GreenEclipse.tex` using `\input{sections/...}`.

---

## 🚀 How to Build

### 🌐 Option 1: Overleaf (Online — Recommended for Team Collaboration)

You can easily edit and compile this template online using [Overleaf](https://www.overleaf.com):

1. **Create or Download ZIP:**
   - On GitHub: click **Code** $\to$ **Download ZIP**.
   - Or locally from your terminal:
     ```bash
     zip -r icpc-template.zip GreenEclipse.tex settings/ sections/ images/
     ```
2. **Upload to Overleaf:**
   - Go to your Overleaf dashboard.
   - Click **New Project** $\to$ **Upload Project**.
   - Select and upload the `.zip` file.
3. **Compile:**
   - Overleaf will automatically detect `GreenEclipse.tex` as the main document.
   - Ensure the compiler is set to **pdfLaTeX** (default in Overleaf Menu $\to$ Compiler).
   - Click **Recompile** (or `Ctrl + Enter`).

---

### 💻 Option 2: Local Compilation

Compile using `latexmk` or `pdflatex`:

```bash
# Using latexmk (recommended — handles multi-pass TOC automatically)
latexmk -pdf GreenEclipse.tex

# Or using pdflatex (run twice to update TOC and references)
pdflatex GreenEclipse.tex
pdflatex GreenEclipse.tex
```
