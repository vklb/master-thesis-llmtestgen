# Evaluating the Effectiveness of LLM-Generated Unit Tests in the Context of Industrial DBMS

Master's thesis (M.Eng. Automation and IT) by **Vekil Bekmyradov**, submitted to the
Faculty of Computer Science and Engineering Science, TH Köln — University of Applied Sciences.

> **Note:** SAP HANA is proprietary. Some SAP HANA baseline values are missing in the thesis due to confidentiality.

## Building the PDF

The thesis is written in LaTeX and built with `latexmk` (biblatex/biber backend). A full TeX Live
installation is recommended.

```bash
# Build the PDF (runs the required LaTeX + biber passes automatically)
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex

# Continuous build (rebuild on save)
latexmk -pdf -pvc main.tex

# Remove auxiliary files / full clean
latexmk -c
latexmk -C
```

The output is written to `main.pdf` (git-ignored).

## Repository structure

```
main.tex           Thesis entry point (document class, includes, front matter)
packages.tex       Package loading
definitions.tex    Macros, colors, PDF metadata, listing/plot styles
references.bib      Bibliography (biblatex/biber)
content/           Chapters, title page (cover.tex), appendix, declaration
figures/           Figures: static graphics (.pdf) and TikZ/pgfplots sources (.tex)
```

## Citation

If you refer to this work, please cite it as:

```bibtex
@techreport{bekmyradov2026,
  author       = {Bekmyradov, Vekil},
  title        = {Evaluating the Effectiveness of LLM-Generated Unit Tests in the Context of Industrial DBMS},
  doi          = {10.57684/COS-1441},
  institution  = {Fakult{\"a}t 10 / Institut f{\"u}r Data Science, Engineering, and Analytics},
  series       = {CIplus},
  number       = {1/2026},
  pages        = {69},
  year         = {2026},
  subject      = {K{\"u}nstliche Intelligenz},
  language     = {en}
}
```

## License

TBD
