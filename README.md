# filecheck — LaTeX File Load Checker

`filecheck` is a LaTeX package built with `expl3` that tracks which files have been loaded using its custom input command. It provides a simple mechanism to check if a specific file has already been included in the document.

## Features

- Track file loads via a dedicated `\InputFile` command.
- Conditional branching based on whether a file was loaded.
- Error handling for missing files.

## Commands

### `\InputFile{<filename>}`
Inputs the specified file and records it in the internal tracking sequence. If the file does not exist, an error is raised.

### `\IfFileLoaded{<filename>}{<true code>}{<false code>}`
Checks if `<filename>` was previously loaded using `\InputFile`. If it was, `<true code>` is executed; otherwise, `<false code>` is executed.

## usage Example

```latex
\documentclass{article}
\usepackage{filecheck}

\begin{document}

% Check before loading
\IfFileLoaded{content.tex}{Already loaded}{Not loaded yet}

\InputFile{content.tex}

% Check after loading
\IfFileLoaded{content.tex}{Already loaded}{Not loaded yet}

\end{document}
```

## Installation

1. Download `filecheck.sty`.
2. Place it in your project directory or your local TeX tree (e.g., `~/texmf/tex/latex/filecheck/`).
3. Refresh your filename database if necessary (e.g., `texhash`).

## License

Copyright (c) 2026 Sergio Martinez-Losa

This work may be distributed and/or modified under the conditions of the [LaTeX Project Public License (LPPL)](http://www.latex-project.org/lppl.txt), either version 1.3c of this license or (at your option) any later version.
