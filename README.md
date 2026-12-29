# Warden Documentation

This repository contains the source for the Warden documentation published at
[docs.warden.dev](https://docs.warden.dev/). Warden itself is developed in the
[wardenenv/warden](https://github.com/wardenenv/warden) repository.

## Built with

The documentation is built with [Sphinx](https://www.sphinx-doc.org/). The
pages are written in Markdown and parsed with
[MyST Parser](https://myst-parser.readthedocs.io/), and rendered with the
`sphinx-rtd-theme` theme. Other extensions used are `sphinx-copybutton`,
`sphinx-markdown-tables`, and `sphinxcontrib-mermaid`. All dependencies are
pinned in `requirements.txt`, and the Sphinx configuration lives in `conf.py`.

## Building locally

You need Python 3.10 or newer and `make`. From the repository root on macOS
or Linux:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
make html
python -m http.server 8000 --bind 127.0.0.1 --directory _build/html
```

Then open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in a browser.
`make html` writes the built site to `_build/html/`, so serve that directory
(not `_build` itself). Rerun `make html` after editing a page and refresh the
browser to see changes.

## Repository layout

Documentation pages are Markdown files in the repository root and in the
`configuration/` and `environments/` subdirectories. `index.md` is the master
document and lists the other pages in its toctrees. This `README.md` is for
contributors only and is excluded from the published documentation in
`conf.py`.

Pull requests are built with Sphinx in CI. Merging to `main` deploys the
built documentation to GitHub Pages, which serves it at docs.warden.dev.
