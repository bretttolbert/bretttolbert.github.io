---
layout: post
title:  "Introducing merge-vscode-cspell-words"
date:   2026-12-05 00:00:00 -0600
categories: dev
---

# Introducing merge-vscode-cspell-words

I've released [merge-vscode-cspell-words](https://github.com/bretttolbert/merge-vscode-cspell-words), a command-line utility for collecting and combining cSpell custom-word lists from VS Code settings files.

The package is also available on PyPI at [pypi.org/project/merge-vscode-cspell-words](https://pypi.org/project/merge-vscode-cspell-words/).

CSpell words often end up spread across several project `.vscode/settings.json` files. Each repository can have its own list, while VS Code also has a user settings file for words that apply across projects. This utility brings those lists together, deduplicates them without regard to case, and sorts the result.

It can print the result, create dictionary files, update workspace settings, or merge project words into user settings.

## Usage

The basic form searches project directories recursively for `.vscode/settings.json` files:

```bash
merge-vscode-cspell-words --input-dir ./projects-a --input-dir ./projects-b
```

By default, the command prints the merged words as JSON. The default input keys are `cSpell.words` and `cSpell.userWords`, and the default output key for JSON and user-settings updates is `cSpell.userWords`.

To print one word per line instead:

```bash
merge-vscode-cspell-words --input-dir ./projects-a --print-txt
```

VS Code settings are JSON with comments and trailing commas, so the utility handles JSONC while reading them. It does not rewrite settings unless an update option is explicitly requested.

## Writing dictionaries

A plaintext dictionary can be written with:

```bash
merge-vscode-cspell-words \
  --input-dir ./projects-a \
  --input-user-settings \
  --output-txt-file ./cspell-words.txt
```

The `--output-txt-file` option writes one word per line. A JSON dictionary can be created with `--output-json-file`; `--output-json-key` controls the top-level JSON key.

Existing output files are not overwritten.

## Updating settings

To replace the target word key in every matching workspace settings file with the merged result:

```bash
merge-vscode-cspell-words \
  --input-dir ./project-a \
  --input-dir ./project-b \
  --update-inputs
```

To merge workspace words into the VS Code user settings file instead:

```bash
merge-vscode-cspell-words \
  --input-dir ./project-a \
  --input-dir ./project-b \
  --update-user-settings
```

The user settings location defaults to `$HOME/.config/Code/User/settings.json` on Linux. It can be overridden with `--user-settings-file`. Custom input keys and the workspace settings filename pattern can be supplied with `--input-json-key` and `--settings-file-pattern`.

## Installation

The utility requires Python 3.10 or newer.

With [uv](https://docs.astral.sh/uv/), it can be installed as a command-line tool:

```bash
uv tool install merge-vscode-cspell-words
```

Or it can be run without a persistent installation:

```bash
uvx merge-vscode-cspell-words --input-dir ./projects-a
```

For a source checkout, install it in a virtual environment:

```bash
uv venv
source .venv/bin/activate
uv pip install -e .
```

This provides the `merge-vscode-cspell-words` command. The package can also be run as a module:

```bash
python -m merge_vscode_cspell_words
```

Run `merge-vscode-cspell-words --help` for all input, output, and settings-update options.

The project is available on [GitHub](https://github.com/bretttolbert/merge-vscode-cspell-words) and [PyPI](https://pypi.org/project/merge-vscode-cspell-words/), and is released under the GNU General Public License, version 3 only.
