# Machine Learning for Computer Vision Notes

Personal lecture notes, written in LaTeX, for the Machine Learning for Computer
Vision course at the University of Bologna.

## Contents

1. Optimizers
2. Architectures
3. Object detection
4. Segmentation
5. Depth estimation
6. Metric learning
7. Generative models

## Repository layout

| Path           | Description                    |
| -------------- | ------------------------------ |
| `cv.tex`       | The notes                      |
| `settings.tex` | Preamble: packages and styling |
| `images/`      | Figures used in the notes      |
| `labs/`        | Lab notebooks, without outputs |

## Build

Run `pdflatex` twice so that the table of contents and references are resolved:

```sh
pdflatex cv.tex && pdflatex cv.tex
```

The compiled `cv.pdf` is not tracked. On a minimal TeX Live installation, the
extra packages can be installed with:

```sh
tlmgr install soul simplebnf ebproof algorithms algorithmicx wrapfig mdframed \
  zref needspace tabularray ninecolors parskip titlesec
```

## Disclaimer

These are study notes and may contain mistakes. Most figures come from the
course slides and from the cited papers, and belong to their respective authors.
