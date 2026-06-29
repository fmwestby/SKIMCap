# skimcap – Bionic Reading for LaTeX

The `skimcap` package implements "bionic reading" or "speed reading" formatting in LaTeX documents by automatically bolding the first portion of each word. This technique helps readers process text more quickly by guiding the eye through the text with visual anchors.

## Features

- **Automatic word processing**: Bolds a specified percentage of each word's initial characters
- **Math mode preservation**: Mathematical expressions (`$...$`) are automatically detected and left unchanged
- **Command filtering**: LaTeX commands (starting with `\`) are ignored and won't be formatted
- **File reading support**: Process entire external files with the `\skimcapfile` command
- **Customizable boldness**: Adjust the percentage of each word that gets bolded (0-100%)

## Installation

### From CTAN
```bash
tlmgr install skimcap
```

### Manual Installation
1. Download `skimcap.sty`
2. Place it in your LaTeX project directory, or
3. Place it in your local `texmf` tree: `~/texmf/tex/latex/skimcap/`

## Usage

### Basic Usage

Load the package in your preamble:
```latex
\usepackage{skimcap}
```

Use the `\skimcap` command to format text:
```latex
\skimcap{Your text here will be formatted for speed reading.}
```

By default, 50% of each word is bolded. You can adjust this percentage:
```latex
\skimcap[30]{This text has 30% of each word bolded.}
\skimcap[75]{This text has 75% of each word bolded.}
```

### Reading from Files

To apply bionic reading formatting to an entire file:
```latex
\skimcapfile[50]{filename}
```

This reads `filename.tex` and applies the formatting. This is useful for processing large blocks of text stored in separate files.

### Math Mode Support

Mathematical expressions are automatically preserved and won't be formatted:
```latex
\skimcap{The formula $E = mc^2$ is Einstein's famous equation.}
```

Output: **T**he **form**ula $E = mc^2$ **i**s **Einstei**n's **fam**ous **equat**ion.

### Command Filtering

LaTeX commands are automatically filtered out and won't appear in the output:
```latex
\skimcap{This text contains \input{file} which will be ignored.}
```

The `\input{file}` command text will be filtered out (not executed or displayed).

## Examples

### Example 1: Basic Text
```latex
\documentclass{article}
\usepackage{skimcap}
\begin{document}

\skimcap{Lorem ipsum dolor sit amet, consectetur adipiscing elit.}

\end{document}
```

Output: **Lor**em **ips**um **dol**or **s**it **am**et, **consectetur** **adipisc**ing **el**it.

### Example 2: Different Percentages
```latex
\documentclass{article}
\usepackage{skimcap}
\begin{document}

\skimcap[25]{internationalization}

\skimcap[50]{internationalization}

\skimcap[75]{internationalization}

\end{document}
```

Output:
- **inte**rnationalization (25%)
- **internation**alization (50%)
- **internationaliz**ation (75%)

### Example 3: With Math
```latex
\documentclass{article}
\usepackage{skimcap}
\begin{document}

\skimcap[30]{The Pythagorean theorem states that $a^2 + b^2 = c^2$ for right triangles.}

\end{document}
```

Output: **T**he **Pythag**orean **the**orem **sta**tes **th**at $a^2 + b^2 = c^2$ **f**or **ri**ght **triang**les.

### Example 4: Reading from File
```latex
\documentclass{article}
\usepackage{skimcap}
\begin{document}

\skimcapfile[50]{chapter1}

\end{document}
```

This processes the contents of `chapter1.tex` with 50% bionic reading formatting.

## How It Works

The package analyzes text word by word and:
1. Calculates the midpoint as `floor(length × percentage / 100)`
2. Ensures at least one character is bolded for non-empty words (when percentage > 0)
3. Bolds the first N characters and leaves the rest normal
4. Preserves spacing between words
5. Skips mathematical expressions and LaTeX commands

## Requirements

- LaTeX2e
- `expl3` package (part of LaTeX3)
- `xparse` package (part of LaTeX3)

## Limitations

- The package processes text at the token level, so complex formatting may not work as expected
- Mathematical expressions must be enclosed in `$...$` (inline math delimiters)
- Display math environments (`\[...\]`, `equation`, etc.) are not automatically detected within `\skimcap`
- Commands inside `\skimcap` are filtered out rather than executed

## Version History

### Version 1.0 (2026-01-21)
- Initial release
- Basic word processing with customizable boldness percentage
- Math mode preservation
- Command filtering
- File reading support
- Known issues with single character using escape

## License

This work may be distributed and/or modified under the conditions of the LaTeX Project Public License, either version 1.3c of this license or (at your option) any later version.

The latest version of this license is in http://www.latex-project.org/lppl.txt and version 1.3c or later is part of all distributions of LaTeX version 2008 or later.

## Author

Created for bionic/speed reading applications in LaTeX documents.

## Contributing

Bug reports and feature requests can be submitted through the package repository. Contributions are welcome!

## See Also

- Bionic Reading: https://bionic-reading.com/
- LaTeX3 documentation: https://www.latex-project.org/latex3/