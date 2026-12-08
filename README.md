# Midterm Presentation — Agentic Testing Factory (BarmeniaGothaer)

Midterm pitch for the GenAI/Agentic AI Challenge (Universität zu Köln), Dec 8, 2026.

- `midterm_presentation.tex` — Beamer slides (LaTeX source).
- `midterm_presentation.pdf` — compiled slides.
- `MIDTERM_PRESENTATION.md` — content outline with speaker notes and timing.

## Build

Requires a LaTeX distribution (e.g. MiKTeX or TeX Live) with `pdflatex`.

```
pdflatex midterm_presentation.tex
pdflatex midterm_presentation.tex   # second pass fills in the total slide count
```

Opening this folder in VS Code with the LaTeX Workshop extension picks up the build recipe in `.vscode/settings.json` automatically (build on save, or `Ctrl+Alt+B`).
