<!-- generated from doc/src/README.md.in by satex-doc; do not edit -->

<p align="center"><a href="https://eagleoutice.github.io/satex-analyzer/"><img src="https://raw.githubusercontent.com/EagleoutIce/satex-analyzer/main/doc/wiki/img/satex-wide.svg" alt="SaTeX: Static Analysis for (La)TeX and Friends" width="600"></a></p>

SaTeX is a static analyzer for (La)TeX. It runs the macros of a document as TeX does, without typesetting it. On top of that run it lints, explains macros, slices documents, answers queries and serves your editor.

<p align="center"><b><a href="https://eagleoutice.github.io/satex-analyzer/">Website</a> · <a href="https://eagleoutice.github.io/satex-analyzer/play/">Try it in the browser</a> · <a href="CHANGELOG.md">Changelog</a></b></p>

<p align="center"><img src="https://raw.githubusercontent.com/EagleoutIce/satex-analyzer/main/doc/demo.gif" alt="SaTeX demo: version, summary, lint, explain, slice, query, kernel timings and the Vim language server" width="900"></p>

----

_SaTeX_ is developed by [Florian Sihler](https://eagleoutice.github.io/portfolio/) (<florian.sihler@uni-ulm.de>) under the [MIT License](LICENSE) and is still *work in progress*. Its design is inspired by [flowR](https://flowr-analysis.github.io/flowr/), a static analyzer for R. The development is assisted by Claude Code. Contributions are welcome (see [CONTRIBUTING.md](CONTRIBUTING.md)), but please no AI-only ones: the humans who submit code are responsible for it.

----

## Install

```sh
cargo install satex-analyzer      # installs the `satex` command
satex completions install         # optional: completion for bash, zsh and fish
```

Binaries for Linux, macOS and Windows are attached to every [release](../../releases). With Docker, `ghcr.io/eagleoutice/satex` holds `satex` and TeX Live:

```sh
docker run --rm -v "$PWD:/work" ghcr.io/eagleoutice/satex lint -f main.tex
```

## Usage

```sh
satex lint -f main.tex                         # find problems, --fix repairs them
satex query explain -f main.tex '\usepackage'  # what a macro does
satex slice -f main.tex '\foo'                 # the part of the document behind a name
satex compile -f main.tex                      # build the PDF
satex gui                                      # the playground on your own project
```

The first run is slow because it interprets and caches the LaTeX kernel and the packages. `satex --help` lists every command.

## Editor integration

SaTeX is on the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=eagleoutice.satex) and on [Open VSX](https://open-vsx.org/extension/eagleoutice/satex). `satex lsp` serves [any other editor](Lsp), such as [IntelliJ](Intellij) or Vim. The [GitHub Action](Ci) lints pull requests.

## Documentation

- [Lint rules](Lints), [queries](Queries), [command line](Cli) and [configuration](Configuration)
- [How SaTeX works](How-satex-works) and the [TeX semantics](Semantics) it assumes
- [Comparison with other tools](Other-tools) and [what makes TeX hard to analyze](Challenges)
