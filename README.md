# sirforce/homebrew-tap

Homebrew packages for [sirforce](https://github.com/sirforce) tools: two command-line tools and one Mac app.

```sh
brew install sirforce/tap/amr-cli
brew install sirforce/tap/calcx-cli
brew install --cask sirforce/tap/open-companion
```

Recent versions of Homebrew ask you to trust a third-party tap before installing from it. If you see "Refusing to load ... from untrusted tap", run `brew trust sirforce/tap` and try again.

## Command-line tools

| Formula | Description |
|---|---|
| [`amr-cli`](Formula/amr-cli.rb) | [amr](https://github.com/sirforce/amr-cli), a command-line client for Azure Managed Redis and any Redis server. Signed and notarized on macOS. |
| [`calcx-cli`](Formula/calcx-cli.rb) | [calcx](https://github.com/sirforce/calcx-cli), a calculator for the command line, scripts and pipelines: exact integers, statistics, units and calculus. Builds for macOS and Linux. |

## Mac apps

| Cask | Description |
|---|---|
| [`open-companion`](Casks/open-companion.rb) | [Open Companion](https://github.com/sirforce/opencalendarcompanion), your Microsoft 365 calendar, meetings, people and mail in the menu bar. Requires macOS 26 or later. Signed, notarized, and updates itself. Not a Microsoft product. |

To remove Open Companion together with its data: `brew uninstall --zap --cask open-companion`.

Each package is updated by its project's release script. Please report problems to the project, not this tap.
