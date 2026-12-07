<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"  srcset="design/github/readme-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="design/github/readme-banner-light.svg">
    <img alt="Claude Code Tokens" src="design/github/readme-banner-dark.svg" width="680">
  </picture>
</p>

<h1 align="center">claude-tokens</h1>

<p align="center"><b>An Übersicht widget showing daily Claude Code token usage as a desktop tile on macOS.</b></p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-macOS-2D647F?style=flat-square">
  <img alt="Status" src="https://img.shields.io/badge/status-maintained-2D647F?style=flat-square">
  <img alt="No API keys" src="https://img.shields.io/badge/API%20keys-none-2D647F?style=flat-square">
  <img alt="Stack" src="https://img.shields.io/badge/built%20with-CoffeeScript-1A1917?style=flat-square">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-1A1917?style=flat-square"></a>
</p>

## What it does

- Shows today's Claude Code token total on the desktop, formatted with k and M suffixes. Claude Code only: ccusage also detects other coding agents (Codex CLI and friends), and those are deliberately left out of this tile.
- Counts every Claude Code CLI session run under your macOS user, whichever Claude account it used: it reads `~/.claude`, `~/.config/claude`, and every `~/.claude-*` folder that has a `projects` folder (an account started with `CLAUDE_CONFIG_DIR` pointing at such a folder logs there). Set `CLAUDE_CONFIG_DIR` yourself to count only specific folders. The Claude desktop app and claude.ai are not part of the number.
- Breaks the total into input, output, cache create, and cache read.
- Shows the API-pricing equivalent of that usage, and optionally what share of one day of your subscription that is (see the plan ROI row below).
- Refreshes every 30 seconds. No network call: ccusage runs in offline mode and prices from its bundled table.

## Features

- **Desktop tile.** Renders through Übersicht, always visible, never in the way.
- **Full token breakdown.** Input, output, cache create, cache read, and total.
- **Cost equivalent.** ccusage's API-pricing figure for the same usage.
- **Last update time** shown under the total.
- **Plan ROI row (optional).** One number in a config file turns on a row showing today's cost as a share of one day of your plan.
- **Shared data source.** The extractor script behind the tile can feed a menu bar app or any other script, and consumers share one cached ccusage call.
- **Configurable display.** Pin to a specific monitor by replacing `display: 'main'` with the function form.
- **Configurable position.** Edit `top:` and `left:` in the `style:` block.
- **Configurable refresh.** 30 seconds by default.
- **No credentials, no network.** ccusage reads Claude Code's local JSONL logs and runs with `--offline`, so nothing leaves the machine and the tick never waits on a fetch. The cost line uses the pricing table bundled with your ccusage version; upgrade ccusage to pick up new models.

## Stack

- Widget: CoffeeScript, rendered by [Übersicht](http://tracesof.net/uebersicht/)
- Usage data: [ccusage](https://github.com/ccusage/ccusage)
- JSON handling: jq

## Install

Requires: Übersicht, ccusage (a version with the `ccusage claude` subcommand; tested with 20.1.0), jq.

```bash
brew install --cask ubersicht
brew install ccusage jq
git clone https://github.com/ShashankKarpal/claude-tokens.git
cp -r claude-tokens/claude-tokens.widget ~/Library/Application\ Support/Übersicht/widgets/
```

Click the Übersicht menu bar icon and choose Refresh all. Upgrading from an earlier copy: replace the folder the same way; there is nothing else to migrate.

If the tile says ccusage is missing a command, your ccusage predates `ccusage claude`. Check with `ccusage --version` and upgrade ccusage.

## Usage

![Widget](design/github/screenshot.png)

Every screenshot here is marked SAMPLE VIEW; its numbers are the selftest's made-up set, not real usage.

The tile appears on the desktop and updates itself. No interaction needed. If ccusage is missing the tile says so instead of showing a number; a day with no Claude Code use reads 0.

## Project structure

```
claude-tokens.widget/     the widget (index.coffee)
claude-tokens.widget.zip  packaged widget for the Übersicht gallery
screenshot.png            gallery screenshot (the gallery reads it at the master URL)
bin/ccusage-today.sh      the extractor, one JSON line; the widget embeds the same body
tests/selftest.sh         parity, output states, cache (bash tests/selftest.sh)
widget.json               gallery manifest
design/                   brand assets, tokens, BRAND.md
docs/                     screenshots
CHANGELOG.md              dated changes
CLAUDE.md                 decision log, public
LICENSE, TRADEMARKS.md    MIT for the code; brand assets reserved
```

## Using the same number elsewhere

`bin/ccusage-today.sh` prints today's figures as one JSON object (`status` is `ok`, `empty`, or `error`). A menu bar tile or any other script can call it instead of running ccusage again: consumers polling every 30 seconds share one ccusage call through a small per-user cache file (20 seconds of freshness, keyed by day, owner-only, never caches an error). The widget stays a single self-contained file, so it carries a verbatim copy of the script body; CI and the selftest diff the two and fail on drift. Set `CLAUDE_TOKENS_CACHE_DIR` to move the cache.

![The extractor's JSON, one field per line through jq](docs/screenshots/extractor-json.png)

## Optional: plan ROI line

Put the monthly price of your Claude subscription, as one number, in `~/.config/claude-tokens/plan-usd-month` (for example `200`). The tile then adds a row such as `Plan ROI  18.5% of $6.67/day`: today's API-equivalent cost as a share of what one day of the plan costs (30-day month). No file, a zero, or anything that is not a number means the row is simply absent. The file lives outside the repo and is read on every refresh, so a change shows within about 20 seconds.

## Note on cost

The cost figure is ccusage's API-pricing equivalent of your usage. It is not a bill. Claude Code subscriptions cover this usage; the number is for awareness.

## Development

The widget's `command:` block is a verbatim copy of `bin/ccusage-today.sh` from its marker line down. To change how the number is computed: edit the script, paste the same lines into `claude-tokens.widget/index.coffee`, run `bash tests/selftest.sh` (fake ccusage, isolated cache, no real data touched), rebuild the gallery zip with `COPYFILE_DISABLE=1 zip -r -X claude-tokens.widget.zip claude-tokens.widget`, and copy `index.coffee` over your installed widget. CI repeats the zip check, the parity diff and the selftest on every push, and only then updates the `master` publish pointer. Two things the selftest guards that are easy to miss: the command block must not contain a backslash (CoffeeScript consumes it before the shell sees it), and it must parse under plain `sh`.

![bash tests/selftest.sh, every check ok](docs/screenshots/selftest.png)

## Note on branches

`main` is the development branch. `master` is a publish pointer that CI force-updates to `main` after the zip check passes, because the Übersicht gallery links this widget's screenshot and zip at `master` URLs. Nothing is ever committed to `master` directly; do not delete it.

## Compatibility

Any Mac that runs Übersicht. Developed and tested on an Apple Silicon Mac.

## License

MIT for the source code; see [LICENSE](LICENSE). The name, logos, icons and other brand assets are not covered; see [TRADEMARKS.md](TRADEMARKS.md).

## Author

Built by Shashank Karpal.

> Designed and built with Claude (Anthropic).
