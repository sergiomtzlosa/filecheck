# filecheck

A LaTeX package to track if files have been loaded.

## Description

The `filecheck` package provides macros to input files while recording their loading status. This allows for checking later if a specific file has already been included.

## Commands

- `\InputFile{filename}`: Inputs the file and marks it as loaded.
- `\IfFileLoaded{filename}{true}{false}`: Executes different code depending on whether the file was loaded via `\InputFile`.

## Installation

To extract the package file (`filecheck.sty`), run:
```bash
latex filecheck.ins
```

To generate the documentation, run:
```bash
pdflatex filecheck.dtx
```

## License

Copyright (c) 2026 Sergio Martinez-Losa

This package is released under the LaTeX Project Public License (LPPL).
