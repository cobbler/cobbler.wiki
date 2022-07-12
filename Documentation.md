# Documentation

We are using Sphinx and are publishing the docs to [Readthedocs](https://cobbler.readthedocs.io). The source can be
found in the `docs` folder.

We want to try to use the following rules:

- For first level headings should use `*` over and under the text.
- For second level headings should use `#` under the text.
- For third level headings should use `=` under the text.
- For forth level headings should use `-` under the text.

## Requirements

* Sphinx
* Sphinx-apidoc

## Regenerating the `code-autodoc` folder

```bash
cd docs
rm code-autodoc/*
sphinx-apidoc -o code-autodoc ../cobbler
```

