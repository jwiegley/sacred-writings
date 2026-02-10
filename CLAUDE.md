# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

LaTeX project for typesetting sacred Bahá'í texts as bilingual editions (Persian/Arabic with English translations). Main outputs: Hidden Words, Seven Valleys, and other sacred writings.

## Build Commands

```bash
make                    # Build all PDFs (hidden-words.pdf, memorize.pdf, rashh-i-ama.pdf, seven-valleys.pdf)
make hidden-words.pdf   # Build individual PDF
make clean              # Remove build artifacts
nix build -f .          # Build with Nix (output: ./result/share/doc/pdf/)
```

Requires XeLaTeX with full TeX distribution.

## Custom LaTeX Macros and Environments

The bilingual documents use `arabxetex` package with these key constructs:

### Environments
- `\begin{orig}...\end{orig}` - Persian/Arabic original text (wraps `farsi[voc]`)
- `\begin{trans}...\end{trans}` - English translation with spacing
- `\begin{word}...\end{word}` - Two-column table for parallel text layout
- `\begin{hafez}{CITE_KEY}{PAGE}...\end{hafez}` - Quotation block with citation (from `quotes.tex`)

### Commands
- `\ayat{persian_text}{english_text}` - Single verse with parallel translation
- `\define{persian}{transliteration}{definition}` - Glossary entry (inline)
- `\fulldefine{persian}{transliteration}{definition}` - Glossary entry (block quote)
- `\heading{title}{number}` - Section heading

### Bahá'í Term Macros (from `quotes.tex`)
`\Bahaullah`, `\AbdulBaha`, `\Bab`, `\ShoghiEffendi`, `\KitabAqdas`, `\KitabIqan`, `\Ridvan`, etc.

## Font Configuration

Documents require specific fonts with hardcoded paths:
- **English**: GaramondPremrPro (user fonts directory)
- **Arabic/Persian**: ScheherazadeNew (Nix fonts path in `/Library/Fonts/Nix Fonts/`)

## Document Structure Pattern

Bilingual documents follow this pattern:
```latex
\begin{word}
\ayat{Persian text line 1}{English translation 1} \\
\ayat{Persian text line 2}{English translation 2}
\end{word}
```

The `[voc]` option in `farsi` environments enables vocalization marks (diacritics).

## Task Master AI Instructions
**Import Task Master's development workflow commands and guidelines, treat as if import is in the main CLAUDE.md file.**
@./.taskmaster/CLAUDE.md
