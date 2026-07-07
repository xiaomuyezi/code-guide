# AGENTS.md

## Cursor Cloud specific instructions

This repository is **documentation-only**. It is a Chinese frontend coding style
guide (`前端编码指南`) whose entire content lives in `README.md` (plus `LICENSE`).

- There is **no application, no dependency manifest, no build step, no test suite,
  and no lint configuration** in the repo. Do not expect `package.json`,
  `requirements.txt`, CI configs, etc. — the "product" is the `README.md` guide.
- Because there are no dependencies, the startup update script is effectively a
  no-op. Do not add build/test/lint commands to it.
- To preview the guide the way it is consumed (rendered Markdown), render
  `README.md` to HTML and open it in a browser. Any Markdown renderer works;
  for example `pip install markdown` then convert `README.md` and serve the
  output with `python3 -m http.server`. Node 22 and Python 3.12 are available.
- Keep any generated preview files **out of the repo** (render to a temp dir such
  as `/tmp`) so the repository stays limited to `README.md` and `LICENSE`.
