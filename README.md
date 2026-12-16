# vectorshop CLI

**English** · [中文](README.zh-CN.md)

Let **Claude Code**, **Codex**, or **OpenClaw** do vector design for you — posters, menus, business cards, banners. Install once, then just say "make me a poster for a coffee shop". The agent calls this tool to write DSL, render it, **look at the rendered image**, and iterate until it's right, producing a `.vsp` you can drag into [VectorShop](https://vectorshop.app/) for further work.

### Get VectorShop

**Free PNG exports and editable source files.** With plugin 1.8.0 (CLI 0.8.0) or later, export a PNG at 1×, 2× or 3× and open the accompanying `.vsp` in [VectorShop](https://vectorshop.app/) to edit it without Pro. Request `scale:2` or `scale:3` for higher resolution. The default is 1×.

Update the plugin and start a new session. If the first session still uses the previous CLI, restart once the download finishes. The change applies to new exports. Updating leaves existing files untouched. Your AI provider’s usage charges and the app’s built-in AI features are separate.

> For people who already have [Claude Code](https://claude.com/claude-code), [Codex](https://developers.openai.com/codex), or [OpenClaw](https://openclaw.ai/) installed and configured. If you don't write code at all, skip this repo entirely and use the AI chat built into [the VectorShop app](https://vectorshop.app/).

## Multilingual design and editable lists

On supporting servers, `emit(category:"auto")` recognizes media such as packaging labels, transit maps, exhibition labels, magazine spreads and fixture lists. It keeps the output locale independent and leaves template selection to the user.

- Use `get_skill(name:"dsl.rows",preview:true)` for a stacked list or `detail:"full"` for a complete example with its master. Edit individual rows via `setValues`. On older servers use `dsl.instance` directly.
- If `emit` returns a `checkText` token, pass it to `render` to compare quoted passages with rendered text layers. Review unmatched quote numbers (starting at 1) visually, especially for split or combined layers. Tokens are local to the process. Call `emit` again after expiry.

## Reviewing the composition

When the server offers them, use `emit(quick:true)` for a short original-design guide and `render(scan:true)` for one preview with a thumbnail, simplified tones and detail. Check which item reads first and whether the next step is easy to find. These views leave the exported PNG and editable layers unchanged.

See `get_skill(name:"dsl.marks",detail:"full")` for shorter path, rectangle, ellipse and text inputs. Use native layers and the ordinary preview on older servers. When the schema accepts an array for `checkText`, you can also check a short list of literal lines. With a failed draft ID, correct a stale text check via `render(retry,checkText)`. If a preview reports `textBoxOverflow`, check the last line in each named box and adjust its wrap dimension.

## MCP client migration

Keep the latest `designId` and `revision` from each preview. Use `render(designId, revision, patch)` to edit and `export(designId, revision, outPath)` to deliver. If a version is missing or stale, review `render(designId)` first. For obsolete fields in older drafts, consult `tools.render.strict` when available.

For original artwork on supporting servers, ask for a preview of `dsl.draw`. Use `dsl.draw.trace` for tapered contours, `dsl.draw.along` to space marks along a curve and `dsl.draw.field` for patterns. Request one study such as `dsl.draw.trace.2` with `detail:"full"` for the editable example.

If a first draft fails and the server returns a `retry` token, send `render(retry,patch)` to fix it. A successful preview supplies a new design ID. For a small script edit, `set` accepts `props:{"js":[["n:80","n:32"]]}` when the fragment occurs exactly once.

CLI builds with legacy client support can run a dedicated process with `VECTORSHOP_MCP_LEGACY=1 vectorshop --mcp`. Use the newly returned ID after every change. Exports without a version require the latest full preview. A raw DSL export must match its inputs. Remove the setting after upgrading the client.

## VectorShop 2.4 compatibility

Plugin 1.7.0 / CLI 0.7.0 and later can read and render version 7 `.vsp` documents
with mixed text styles, diamond gradients, and editable Pencil brush strokes.

## Native icons (.vsm)

CLI 0.6.0 and plugin 1.6.0 add `symbol_emit` → `symbol_render` → `symbol_export` for
editable monochrome icons, with `symbol_get_design` to resume existing `.vsm` files.
The agent inspects three weights and actual 16/24/32px previews, then delivers native
`.vsm` plus transparent PNGs and optional ordinary SVG or SF Symbols templates.
The shared skill routes icon and poster requests to their respective tools.

Update the plugin and start a new session to get the matching binary. Open the
delivered icons in VectorShop Mac 2.3 or later. Editing `.vsm` files is free.

New archives also contain `vectorshop-symbol`; the standalone installer links it
when present while remaining compatible with older, primary-binary-only archives.

## Install for Claude Code (plugin, recommended)

Run these two commands inside Claude Code:

```
/plugin marketplace add chenyunguiMilook/vectorshop-cli
/plugin install vectorshop-design@vectorshop-cli
```

(Or non-interactively from a terminal:
`claude plugin marketplace add chenyunguiMilook/vectorshop-cli && claude plugin install vectorshop-design@vectorshop-cli`)

Start a new session afterwards. The first run downloads a signed, notarized binary (~78 MB) to `~/.vectorshop/current` — a one-time wait of a few seconds. After that, say "make me a poster" and the agent goes straight to the MCP tools: write DSL, **look at the inline render**, iterate, and only write files when you're happy. **No permission prompts anywhere in the design loop.**

> How the no-prompt part works: the plugin ships a `PreToolUse` hook that auto-approves its own design and `symbol_*` tools. It widens no other permission and never edits your `settings.json`; uninstalling the plugin removes it. Rendering keeps each design in memory under a `designId` and `revision`, so later rounds send a small patch instead of the whole DSL. `export` writes `.vsp` and PNG; `symbol_export` writes `.vsm` and transparent PNGs, with optional SVG. Both refuse to overwrite an existing target by default.

- **Upgrade**: `/plugin update vectorshop-design@vectorshop-cli` (or turn on auto-update for this marketplace under `/plugin` → Marketplaces). The binary aligns itself on your next session.
- **Uninstall**: `/plugin uninstall vectorshop-design@vectorshop-cli`, then optionally `rm -rf ~/.vectorshop` and remove the `/usr/local/bin/vectorshop` symlink if you ever created one.
- Coming from an older version (v0.1 skill / v0.2 `claude mcp add`)? Nothing to clean up by hand — the plugin migrates on first run: it moves the old skill aside and removes the old user-scope MCP registration.

## Install for Codex (plugin)

```bash
codex plugin marketplace add chenyunguiMilook/vectorshop-cli
codex plugin add vectorshop-design@vectorshop-cli
```

Same first-run download (~78 MB to `~/.vectorshop/current`), and the same design loop. Codex auto-approves MCP tool calls by default, so this side ships no hooks at all — nothing to review, nothing to trust, no prompts.

- **Upgrade**: `codex plugin marketplace upgrade vectorshop-cli`. If `codex plugin list` still shows the old version afterwards, run `codex plugin add vectorshop-design@vectorshop-cli` again to pick up the refreshed marketplace snapshot. Either way the pinned binary aligns on your next session — the session you're in keeps running the version it started with, so an upgrade never interrupts you.
- **Uninstall**: `codex plugin remove vectorshop-design`, then `codex plugin marketplace remove vectorshop-cli`.

## Install for OpenClaw (plugin)

The first command below is an optional read-only preview of the marketplace; it does not register persistent marketplace state. The install command consumes the repository directly through `--marketplace`.

```bash
openclaw plugins marketplace list chenyunguiMilook/vectorshop-cli
openclaw plugins install vectorshop-design --marketplace chenyunguiMilook/vectorshop-cli
openclaw plugins enable vectorshop-design
openclaw gateway restart
```

VectorShop is installed as an OpenClaw-compatible plugin bundle with a stdio MCP server and a shared design skill. The first design request downloads the same signed binary to `~/.vectorshop/current`. If a slow connection exceeds OpenClaw's first connection window, restart the Gateway once after the download finishes; subsequent starts are immediate.

Verify the install with `openclaw plugins inspect vectorshop-design`. In a coding or messaging agent, ask for a poster and OpenClaw will use the `vectorshop__*` MCP tools, inspect the inline render, and deliver the PNG plus `.vsp` source.

- **Upgrade**: `openclaw plugins update vectorshop-design`, then restart the Gateway when prompted.
- **Uninstall**: `openclaw plugins uninstall vectorshop-design`.
- **Tools missing in a sandboxed agent?** Allow `bundle-mcp`, `group:plugins`, or `vectorshop__*` in that agent's sandbox tool policy, then restart the Gateway.

> **The Claude Code, Codex, and OpenClaw plugins can live on the same machine.** They share one binary under `~/.vectorshop/`, so there is no reason to pick one. (This is a different question from the script-vs-plugin choice below, which really is either/or.)
>
> That sharing has one consequence worth knowing: `rm -rf ~/.vectorshop` during uninstall removes the binary **all three** plugins use. Any plugin you kept will simply re-download it (~78 MB) on its next run.

## Install via script (fallback, Claude Code only)

```bash
curl -fsSL https://raw.githubusercontent.com/chenyunguiMilook/vectorshop-cli/main/install.sh | bash
```

It downloads and verifies the latest release → installs to `~/.vectorshop/current` → symlinks into `/usr/local/bin` (falling back to a PATH hint if it can't) → and, **only with your consent**, registers itself as a Claude Code MCP server (tools named `mcp__vectorshop__*`).

- See what it would do without touching disk: add `--dry-run`
- Say yes to everything non-interactively: add `--yes`

The script is self-contained and auditable — reading it after `curl` before running it is entirely reasonable.

> **Pick the plugin or the script, not both**: installing both registers two MCP servers doing the same job. (The plugin's first run cleans up the script's registration anyway, but there's no reason to take that detour.)

## Requirements

- macOS (Apple Silicon). The binary is signed with an Apple Developer ID and notarized, so it runs straight after download.
- Claude Code, Codex, and/or OpenClaw, depending on which plugin you install.

## Manual install

Grab `vectorshop-cli-macos-arm64.tar.gz` from [Releases](https://github.com/chenyunguiMilook/vectorshop-cli/releases/latest), extract it, and run `./vectorshop --help` from the extracted directory. The binary and the `*.bundle` resources next to it are one unit — don't move the executable on its own. To register the MCP server by hand:

```bash
claude mcp add -s user vectorshop -- "$PWD/vectorshop" --mcp
```

## Repository boundary

This repository is the source of truth for the public VectorShop CLI delivery layer: the standalone `install.sh`, compatible host manifests, shared design skill, plugin bootstrap scripts, delivery tests, documentation, and pinned release hashes live here. The private VectorShop monorepo owns the Swift renderer and produces signed, notarized release archives; binaries are published through this repository's GitHub Releases rather than committed to Git history.

Run the delivery checks locally with:

```bash
python3 tests/check_manifests.py
bash tests/test_install.sh
bash tests/test_plugin.sh
```
