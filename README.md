# econ-paper-reader

`econ-paper-reader` is a Codex skill for reading economics, management, finance, and econometrics papers. It turns a PDF, article text, DOI, URL, or notes into a rigorous Chinese Markdown reading note with emphasis on identification strategy, equations, tables, mechanisms, robustness checks, and publication metadata.

## What It Does

- Writes professional Chinese academic commentary for econ and business research papers.
- Reconstructs the paper's research question, data, empirical design, core equations, and key results.
- Explains econometric identification and economic significance.
- Reproduces important tables in Markdown when useful.
- Saves the final reading note as a Markdown file.

## Installation

Copy this folder into your Codex skills directory:

```bash
cp -R econ-paper-reader ~/.codex/skills/
```

Then invoke it in Codex with:

```text
Use $econ-paper-reader to turn this economics paper into a rigorous Chinese Markdown reading note.
```

## License

MIT License.
