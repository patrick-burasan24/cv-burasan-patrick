# CV – Cristian-Patrick Burasan

LaTeX source of my CV. Live version: <https://patrick-burasan24.github.io/cv-burasan-patrick/>

## Build the PDF locally

You need a LaTeX distribution (TeX Live or MacTeX). Then run:

```sh
latexmk -pdf cv_en.tex
```

This creates `cv_en.pdf`. To remove the build files afterwards:

```sh
latexmk -c
```

## Publish

Every push to `main` builds the PDF with GitHub Actions (`.github/workflows/cv.yml`)
and publishes it to GitHub Pages as `cv.pdf`.
