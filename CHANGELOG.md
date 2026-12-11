# Changelog

All notable changes to the claude-tokens widget. Dates are the day the change
landed on `main`; `master` follows automatically (publish pointer, see README).

## 2026-11-02

- README: position knobs are `top:` and `left:`; the folder list matches the extractor; compatibility no longer contradicts itself; install adds Übersicht; status badge no longer names a version this repo never tagged; project structure complete. Audit readme-truth-2026-11.

## 2026-10-31

- Licence: the source code stays MIT (LICENSE unchanged). The name, logos, icons and other brand assets are reserved in the new TRADEMARKS.md, and the README licence line points to both.

## 2026-10-05

- BUG FIXED: the tile showed 0 for a day of heavy use. Claude Code writes
  one log folder per config dir, and an account started with
  `CLAUDE_CONFIG_DIR` pointing at another folder (for example
  `~/.claude-work`) logs there, not in `~/.claude`. The extractor read only
  the default. It now counts `~/.claude`, `~/.config/claude` and every
  `~/.claude-*` folder that has a `projects` dir, passed to ccusage as one
  comma-separated `CLAUDE_CONFIG_DIR` (ccusage skips duplicate entries). A
  `CLAUDE_CONFIG_DIR` set by the caller still wins. Widget command updated
  in step; selftest gains four checks (27 total), and reverting the change
  makes two of them fail.

## 2026-09-17

- Widget look: SF Pro font stack with equal-width digits; brighter title,
  subtitle, rows and cost lines; small lines raised to 12px. The default
  position is now top 900, left 728, and the card is 304 px wide. The
  gallery zip was rebuilt to match on 2026-09-18.

## 2026-09-13

- Optional plan ROI row: `~/.config/claude-tokens/plan-usd-month` (one
  number, outside the repo) adds "Plan ROI: N% of $X/day" to the tile; absent,
  zero or malformed means no row. Computed in the shared extractor, so any
  consumer of it gets the same fields.
- Shared extractor `bin/ccusage-today.sh`: one JSON line (`status` ok, empty
  or error) that other tiles can render instead of running ccusage again;
  consumers polling every 30 s share one ccusage call through a per-user cache
  (20 s, keyed by day, owner-only, atomic, errors never cached). The widget
  embeds the same body; CI and `tests/selftest.sh` (18 checks) fail on drift.
- Offline pricing: `--offline` on the ccusage call. The bare call fetched a
  pricing table over the network on every tick (2 to 9 s of wait for 0.13 s of
  CPU); figures are byte-identical from the bundled table and the tick takes
  0.1 s. README's "no network" sentence is true again.
- Fix: Claude-only scope. ccusage 20.x `daily` sums every coding agent it
  detects (`agent: "all"`), so on days Codex CLI ran the tile over-reported
  by up to three orders of magnitude (2026-09-03: 28.97M shown, 42.4k
  actual). The widget now reads `ccusage claude daily`.
- README: scope (Claude Code only, all accounts under one macOS user, no
  desktop app or claude.ai), network, branch, development and plan notes;
  widget.json description matches; this changelog created.

## 2026-09-02

- One bounded ccusage call (`--since` yesterday) and one jq pass that builds
  the payload, so a null field cannot break it; day key accepts `.date` or
  `.period`.
- CI diffs the gallery zip payload against the source byte for byte and
  fails on AppleDouble entries; the zip had shipped stale icon colours for two
  weeks.

## 2026-08-24

- Ink and Bone brand refresh: icon colours, README banners, provenance files.

## 2026-08-18

- Repository renamed from uebersicht-claude-tokens to claude-tokens.

## 2026-08-05

- CI `sync-master` job force-updates `master` to `main` after the zip check,
  because the Übersicht gallery links this widget at `master` URLs.

## 2026-08-01

- v1.0 accepted into the Übersicht widget gallery (issue #710). Zip layout
  fixed to wrap the `.widget` folder; CI check added.
