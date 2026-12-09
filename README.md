<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Supscale/homebrew-tap/main/.github/assets/banner-light.png">
	<img alt="Supscale Homebrew tap: Supscale tools, one command away" src="https://raw.githubusercontent.com/Supscale/homebrew-tap/main/.github/assets/banner-dark.png">
</picture>

# Supscale Homebrew tap

The [Homebrew](https://brew.sh) formulae of the tools of [Supscale](https://supscale.com).

```bash
brew install supscale/tap/<formula>
```

One command adds this tap and installs the formula; `brew upgrade` then keeps it up to date.

## Formulae

| Formula | Tool | Install |
|---|---|---|
| `sculdoc` | [Sculdoc CLI](https://github.com/Supscale/sculdoc-cli): templates as code, PDF renders and signatures from a terminal, and an MCP server for AI agents | `brew install supscale/tap/sculdoc` |

## Sculdoc

```bash
brew install supscale/tap/sculdoc
sculdoc login
sculdoc template init letter && sculdoc template preview letter
```

The formula installs the single executable of each [release of the CLI](https://github.com/Supscale/sculdoc-cli/releases),
checked against its SHA-256. Other ways to install it (npm, npx, binaries for Linux and Windows) are in the
[README of the CLI](https://github.com/Supscale/sculdoc-cli#installation), and its documentation at
[sculdoc.com/en/docs/cli](https://sculdoc.com/en/docs/cli).

## About this repository

The formulae are generated and pushed by the release workflow of each tool: a pull request here would be overwritten
by the next release. Report a problem in the [issues](https://github.com/Supscale/homebrew-tap/issues), or write to
[contact@supscale.com](mailto:contact@supscale.com); see [SECURITY.md](SECURITY.md) for a vulnerability.
