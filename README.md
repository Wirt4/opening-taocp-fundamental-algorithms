# Opening *The Art of Computer Programming* — Presentation

A Beamer/LaTeX slide deck presented originally presented on 23 July 2026. The talk is an introduction to Donald Knuth's *The Art of Computer Programming* Vol 1, aimed at developers who might be curious about cracking the book open.

## Building
LaTeX distro with packages:
- biber
- beamer
- biblatex
- tikz
- xcolor

```bash
latexmk -pdf taocp_slides_20260723.tex
```

A pre-built PDF (`taocp_slides_20260723.pdf`) is included in the repo.

## Repository layout

```
taocp_slides_20260723.tex   # main source
taocp_slides_20260723.bib   # bibliography
assets/                     # images and PDF figures used in slides
```

## Notable reference

The closing section references Knuth's 2026 paper "Claude's Cycles". 
