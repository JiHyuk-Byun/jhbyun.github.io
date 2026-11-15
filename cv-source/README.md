# CV source

`cv_jihyuk_byun.tex` is the LaTeX source of the CV PDF linked from the site
(`/assets/pdf/CV_jhbyun*.pdf`). It compiles to the same PDF as `CV_jhbyun260712.pdf`.

Note: this repository is public and served as-is (`.nojekyll`), so this file is
publicly accessible, just like the PDF.

## Build locally

Requirements: XeLaTeX (MacTeX / TeX Live) and the fonts
Latin Modern Roman, Noto Sans CJK KR, FontAwesome (v4 `FontAwesome.otf`).

```bash
cd cv-source
make            # -> build/cv_jihyuk_byun.pdf
make publish    # copies to ../assets/pdf/CV_jhbyun<YYMMDD>.pdf and updates links in index.html, cv/index.html
```

Also update the HTML CV page (`cv/index.html`) when the content changes.

## Overleaf

Upload `cv_jihyuk_byun.tex` to an Overleaf project, set the compiler to XeLaTeX,
and after editing download the `.tex` back into this folder so git stays the source of truth.
