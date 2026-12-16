---
name: vectorshop-design
description: Create, render, inspect, revise, and export editable vector designs with the VectorShop MCP tools. Use for posters, menus, flyers, banners, social graphics, business cards, signs, packaging, maps, programs, invitations, editorial spreads, covers, editable monochrome icons, SF Symbols, and other requests that should deliver a PNG plus an editable .vsp or .vsm source file.
---

# VectorShop Design

Use VectorShop MCP throughout. Never hand-write packages or substitute shell commands.

For monochrome icons, SF Symbols or .vsm, read [symbols.md](references/symbols.md) and start with `symbol_emit`.

## .vsp workflow

1. New work → `emit(quick:true)` with brief, size, locale and category or "auto". Omit quick on older servers. Keep exact copy and assets. Flag missing facts. Use templates only by request. Check locale, size and capacity. For edits inspect `get_design`, change only requested fields.

2. Silently rank what the viewer must notice first, find next and discover up close. Compare two different silhouettes. Choose the one that conveys an idea specific to this brief. Let two meanings share a form. Spend detail where it rewards a second look.
   - Information → lay out the hardest line first. Align comparable fields. Reserve the strongest contrast for the answer. Subdue the picture if it steals the first read. Put related cues together. Protect margins and folds.
   - Imagery → draw a specific interaction. Use weight, direction and contact to make it convincing. Preserve both defining contours in a double reading. Distinguish repeated subjects by action and silhouette.
   - For each required relationship, point to visible evidence. Test the opposite meaning. If the same drawing would still fit, change it.

3. Call `render` with strict JSON string `dsl`. Set root frame width, height, fill and children. Use textStyles by font, IDs for edits, wrapWidth for horizontal text. Prefer quick tuples, compound paths and reusable marks. Look up only missing fields. Repeated data → `dsl.rows` and `setValues`. Difficult shapes → `dsl.illustration`, `dsl.draw.trace`, `dsl.draw.along` or `dsl.draw.field`.

4. First preview → `scan:true` if supported. Omit `checkText` unless emit supplies its token. Read small without the brief. Which detail takes attention from the intended first read? Remove it or change the scale. Trace one use to the end. Compare all required copy at full size including endings and repeats. Check crop, joins, unmatched items, textBoxOverflow and red lines.

5. Fix visible failures via `render(designId, revision, patch)`. Use DSL IDs or paths from `get_design`. Avoid generated preview IDs and full resends. Try `[{"op":"set","id":"title","props":{"wrapWidth":360}}]`. Use `detail:"status"` for simple edits, `focus` or `proof` to investigate. Check the whole board before delivery. Stop when it works.
6. Call `export` via `export(designId, revision, outPath)` with the latest revision and absolute .vsp path. Replace only with approval. Verify dimensions and background. Deliver the PNG and editable .vsp. Use `scale:2` or `scale:3` for requested high-resolution PNGs. Both are free with CLI 0.8.0+. If an older server requires Pro, suggest updating and restarting the session.

Use only advertised options. If a copy check fails, use `render(retry)` when offered. Follow error hints for `render(retry,patch)` or `render(retry,width,height)`. On REVISION_REQUIRED, STALE_REVISION or PREVIEW_REQUIRED, inspect the current preview first. For legacy fields see `tools.render.strict`. Restore strict mode before delivery.
