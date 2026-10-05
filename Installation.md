# Installation

## Requirements

- Python **3.11+**
- [uv](https://docs.astral.sh/uv/) (recommended) or pip/pipx
- Docker (only to run the bundled [[The Fixture|fixture]])

## From PyPI

    pip install aphasia-agentry
    # or run without installing:
    uvx aphasia-agentry --help
    # or:
    pipx install aphasia-agentry

This installs the `aphasia` CLI. The scenario catalogue and seed-payload library ship
inside the package, so `aphasia list` / `aphasia payloads` / `aphasia run --mode seed`
work from a plain install (the bundled fixture target needs a repo checkout — see below).

## From source

    git clone https://github.com/mddanish/Aphasia-Agentry
    cd Aphasia-Agentry/engine
    uv run aphasia --help

The repo checkout also gives you the Docker [[The Fixture|fixture]] (`fixture/`) used as the
default target.

## Verify

    aphasia --version
    aphasia list            # the 11 OWASP LLM Top 10 scenarios

Next: [[Quickstart]].
