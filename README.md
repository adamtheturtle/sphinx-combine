[![Build Status](https://github.com/adamtheturtle/sphinx-combine/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/adamtheturtle/sphinx-combine/actions) [![PyPI](https://badge.fury.io/py/sphinx-combine.svg)](https://badge.fury.io/py/sphinx-combine)

# Sphinx Combine

Extension for Sphinx which enables combining code blocks.

- [Installation](#installation)
- [Setup](#setup)
- [Using `combined-code-block`](#using-combined-code-block)
- [Inspecting the doctree](#inspecting-the-doctree)
- [MyST Markdown](#myst-markdown)
- [Contributing](#contributing)

## Installation

`sphinx-combine` is compatible with Sphinx 7.2.0+ using Python 3.11+.

```console
$ pip install sphinx-combine
```

## Setup

Add the following to `conf.py` to enable the extension:

```python
"""Configuration for Sphinx."""

extensions = ["sphinxcontrib.spelling"]  # Example existing extensions

extensions += ["sphinx_combine"]
```

## Using `combined-code-block`

The extension provides a new directive, `combined-code-block`, which combines multiple code blocks into one block.

The directive takes a language argument which is used to determine the syntax, as well as all options that the [code-block directive](https://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html#directive-code-block) supports.

Languages and options of code blocks within the directive are ignored.

```restructuredtext
.. combined-code-block:: python

   .. literalinclude:: my_code.js
      :language: javascript

   .. code-block:: python

      """First code block."""

   .. code-block:: cpp

      // Second code block.
```

By default, there are no blank lines between the code blocks.
To add a blank line, use `|`.

Only nested code blocks (and `literalinclude`) are merged.
Other nested content is skipped, and Sphinx emits a warning for each skipped node.
Use `-W` to treat those warnings as errors.

## Inspecting the doctree

The generated `docutils.nodes.literal_block` has a `sphinx_combine_language` attribute.
Sphinx extensions can check for this attribute to identify combined blocks.
Its value is the directive's language argument, or `None` when the argument is omitted.

## MyST Markdown

With [MyST Parser](https://myst-parser.readthedocs.io/), nest directives using a longer outer fence so inner fenced blocks are not truncated:

`````markdown
````{combined-code-block} python
```{code-block} python
x = 1
```

```{code-block} python
y = 2
```
````
`````

## Contributing

See [CONTRIBUTING.rst](https://github.com/adamtheturtle/sphinx-combine/blob/main/CONTRIBUTING.rst).
