---
name: vectorshop-design
description: Create, render, inspect, revise, and export editable vector designs with the VectorShop MCP tools. Use for posters, menus, flyers, banners, social graphics, business cards, signs, packaging, maps, programs, invitations, editorial spreads, covers, editable monochrome icons, SF Symbols, and other requests that should deliver a PNG plus an editable .vsp or .vsm source file.
---

# VectorShop Design

Use VectorShop MCP throughout. Never hand-write packages or substitute shell commands.

For monochrome icons, SF Symbols or .vsm, read [symbols.md](references/symbols.md) and start with `symbol_emit`.

## .vsp workflow

1. New work → `emit(quick:true)` with brief, size, locale and category or "auto". Omit quick on older servers. Keep exact copy and assets. Flag missing facts. Use templates only by request. Check locale, size and capacity. For edits inspect `get_design`, change only requested fields.

2. Before drawing, silently choose the first read, second read and one memorable relationship. Compare two different arrangements in your head. Prefer the one with a convincing silhouette, deliberate empty space and a clear route through the information.
   - Information first → lay out the hardest line before the picture. Align repeated values on a strong axis. Make the deciding cue stand out across the room. Follow one entry to its end. Protect margins and folds. Size text for actual viewing distance.
   - Image first → capture a precise gesture, angle or material. Let type and image share a contour, rhythm or gap. Hide the label. Can the silhouette identify this specific subject or both clues of a visual pun? Separate critical contact points from busy contours.

3. Call `render` with strict JSON string `dsl`. Set root frame width, height, fill and children. Reference textStyles by font. Give edited layers IDs. Set wrapWidth for long lines. Use quick tuples when offered, compound paths for like marks. Query only missing fields. For repeated rows see `dsl.rows` and `setValues`. For difficult shapes try `dsl.illustration`, `dsl.draw.trace`, `dsl.draw.along` or `dsl.draw.field`.

4. Use `scan:true` on the first preview if supported. Look at the small image first. What dominated? If wrong, move or quiet the competing mass before adding detail. At full size check line endings, accents, overlaps, crop, textBoxOverflow and red lines. Pass the `checkText` ID from emit. If absent, omit it. Inspect unmatched quotes including splits and repeats.

5. Fix visible failures via `render(designId, revision, patch)`. Avoid resending the whole draft. Try `[{"op":"set","id":"title","props":{"wrapWidth":360}}]`. Use `detail:"status"` for simple edits, `focus` or `proof` to investigate. Check the whole board before delivery. Stop when it works.
6. Call `export` via `export(designId, revision, outPath)` with the latest revision and absolute .vsp path. Replace only with approval. Verify dimensions and background. Deliver PNG and .vsp. If requested 2x/3x needs Pro, deliver free 1x and explain.

Use only advertised options. Follow error hints for `render(retry,patch)` or `render(retry,width,height)`. On REVISION_REQUIRED, STALE_REVISION or PREVIEW_REQUIRED, inspect the current preview first. For legacy fields see `tools.render.strict`. Restore strict mode before delivery.
