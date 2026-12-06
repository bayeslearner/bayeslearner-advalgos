# Project notes

Operating facts moved out of the entry file: the TikZ toolchain setup and known build/tooling issues.

## TikZ setup (already solved in the NLP sibling project)

- **Engine:** Each `.qmd` file with TikZ diagrams needs `engine: knitr` in its YAML front matter.
- **Dependencies:** R + knitr + rmarkdown + magick + pdftools + TinyTeX. Install with:
  ```bash
  sudo apt install r-base-core
  Rscript -e 'install.packages(c("knitr","rmarkdown","magick","pdftools"), lib=Sys.getenv("R_LIBS_USER"), repos="https://cloud.r-project.org")'
  quarto install tinytex
  ```
- **TikZ block syntax** — use knitr chunk headers, NOT `%%|` comments:
  ```
  ```{tikz, label="fig-name", fig.cap="Caption text", echo=FALSE, out.width="90%"}
  \usetikzlibrary{arrows.meta, positioning}
  \begin{tikzpicture}[...]
  ...
  \end{tikzpicture}
  ```
  ```
- **Gotchas:**
  - Do NOT put `\usepackage` inside tikz blocks — knitr handles the preamble.
  - Only `\usetikzlibrary` is allowed inside the block.
  - `\mathbb` does NOT work — use `\mathbf{R}` for real number sets.
  - `echo: false` in YAML front matter hides TikZ source from readers.
  - If a chapter has both `{tikz}` and `{python}` blocks, knitr handles Python via the `reticulate` R package.

## Known build / tooling issues

- **Dropbox file-locks** on `.quarto/_freeze` and `site_libs/` produce "process cannot access the file" errors *after* a successful render. The HTML output is fine; ignore the trailing error or copy `_book/` to `/tmp/` for preview.
- **YouTube rate-limiting:** Both `youtube-transcript-api` and `yt-dlp` get HTTP 429 from this machine's home IP. Use a Tailscale exit node (`sudo tailscale set --exit-node=<node>`) to route through a different IP. Remember to disable it after (`sudo tailscale set --exit-node=`).

