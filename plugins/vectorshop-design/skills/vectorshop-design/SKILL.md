---
name: vectorshop-design
description: Create, render, inspect, revise, and export editable vector designs with the VectorShop MCP tools. Use for posters, menus, flyers, banners, social graphics, business cards, signs, packaging, maps, programs, invitations, editorial spreads, covers, editable monochrome icons, SF Symbols, and other requests that should deliver a PNG plus an editable .vsp or .vsm source file.
---

# VectorShop Design

Use VectorShop MCP throughout. Never hand-write packages or substitute shell commands.

For monochrome icons, SF Symbols or .vsm, read [symbols.md](references/symbols.md) and start with `symbol_emit`.

## .vsp workflow

1. New work → `emit(quick:true)` with brief, size, locale and category or "auto". Omit quick on older servers. Keep exact copy and assets. Flag missing facts. Use templates only by request. Check locale, size and capacity. For edits inspect `get_design`, change only requested fields.

2. Silently compare two very different silhouettes. Which one tells this particular story at a glance? Let one distinctive feature shape the composition. Plan a strong first read, a useful second read and one rewarding detail. Group by meaning. Make scale, contrast and empty space agree.
   - For information, lay out the hardest line first. Align comparable values. Make the deciding difference obvious at viewing distance. Give each required relationship a visible cue. Protect margins and folds.
   - For imagery, draw the moment or interaction, including what makes it physically convincing. Reserve clear space for the telling gesture, joint or gap. In a double reading preserve a defining contour of each. Echo the subject in the type or surrounding space.

3. Call `render` with strict JSON string `dsl`. Set root frame width, height, fill and children. Use textStyles by font, wrapWidth for long lines, IDs for edits. Use quick tuples when offered and compound paths for like marks. Look up only missing fields. For repeated rows see `dsl.rows` and `setValues`. For difficult shapes try `dsl.illustration`, `dsl.draw.trace`, `dsl.draw.along` or `dsl.draw.field`.

4. First render → `scan:true` if supported and the `checkText` ID if provided. Ignore labels for a moment. Name the strongest unintended reading. Fix the contour or competing mass before adding detail. Use the design without the brief. Can you follow one real example to the end? Compare every required line with the full image, including unquoted endings, accents and repeats. Inspect unmatched items, overlap, crop, textBoxOverflow and red lines.

5. Fix visible failures via `render(designId, revision, patch)`. Avoid resending the whole draft. Try `[{"op":"set","id":"title","props":{"wrapWidth":360}}]`. Use `detail:"status"` for simple edits, `focus` or `proof` to investigate. Check the whole board before delivery. Stop when it works.
6. Call `export` via `export(designId, revision, outPath)` with the latest revision and absolute .vsp path. Replace only with approval. Verify dimensions and background. Deliver PNG and .vsp. If requested 2x/3x needs Pro, deliver free 1x and explain.

Use only advertised options. Follow error hints for `render(retry,patch)` or `render(retry,width,height)`. On REVISION_REQUIRED, STALE_REVISION or PREVIEW_REQUIRED, inspect the current preview first. For legacy fields see `tools.render.strict`. Restore strict mode before delivery.
