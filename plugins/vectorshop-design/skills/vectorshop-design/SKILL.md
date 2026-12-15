---
name: vectorshop-design
description: Create, render, inspect, revise, and export editable vector designs with the VectorShop MCP tools. Use for posters, menus, flyers, banners, social graphics, business cards, signs, packaging, maps, programs, invitations, editorial spreads, covers, editable monochrome icons, SF Symbols, and other requests that should deliver a PNG plus an editable .vsp or .vsm source file.
---

# VectorShop Design

Use VectorShop MCP throughout. Never hand-write packages or substitute shell commands.

## Symbol workflow

For monochrome icons, SF Symbols or .vsm use native shapes, booleans and three weight masters. If symbol tools are absent, explain the required CLI upgrade.

1. Start with `symbol_emit` for schema, order and examples. Read existing work with `symbol_get_design(file)`. Preserve IDs, geometry, references and metadata. Unify viewBox, stroke and corner treatment across a family.
2. Inspect `symbol_render` at UltraLight/Regular/Black and 16/24/32px. Fix recognition, centering, gaps, margins and geometry via `symbol_render(designId, revision, patch)`. Inspect uncertain state with `symbol_get_design(designId)`. Preview every page at the current revision.
3. Use `symbol_export(designId, revision, outPath)` with an absolute .vsm path. Deliver transparent PNGs and editable .vsm without .vsp Pro requirements. For requested SVG choose `svg:"plain"` or `svg:"sf-symbol"` and distinguish successful export from runtime compatibility.

## .vsp workflow

1. New work starts with `emit` (brief, locale, size, category or `"auto"`). Preserve exact copy and assets. Flag missing facts. Never invent prices, claims, dates or QR destinations. Only use templates on request. Check locale, size and capacity before `render(template,locale,data)`. For edits, inspect `get_design` and change only requested fields.
2. Pick a visual idea specific to this subject. Make a physical detail carry it through the composition. At thumbnail size, test the action or silhouette and the first words read. For a visual pun keep both clues distinct. For signs and maps, follow each route. For print respect folds and edges. Align comparable values and test the longest row. Preserve scales and units.
3. Call `render` with strict JSON string `dsl` and supplied `assets`. Put artwork in one root frame with numeric width, height, background fill and children. Define textStyles and reference by font. Keep text editable. Pass `checkText` when offered by emit. Check unmatched quotes against intentional repeats or splits. Inspect the PNG for occlusion, reading order, line breaks, contrast, accents, joins and crop. Fix defects and red lines.
4. Use `render(designId, revision, patch)`, e.g. `{"op":"set","id":"title","props":{"fontSize":72}}`. For scripts use unique matches in `props:{"js":[["n:80","n:32"]]}` where supported. Inspect the result. Review the whole board without focus or proof before delivery.
5. Call `export` via `export(designId, revision, outPath)` with the latest revision and absolute .vsp path. Use replace only with overwrite approval. Verify size and background. Deliver PNG and .vsp as attachments or absolute paths. Default to free 1x PNG. If requested 2x/3x needs Pro, deliver 1x and explain.

### Look up only what you need

Prefer one targeted `get_skill` (e.g. `dsl.path`) over a manual. Stop when you can draw. Use features advertised by this server.

- Repeated data → auto layout and native instances. `dsl.rows` accepts a string matrix. Edit via `setValues` by id or unique exact match with master property names.
- Drawing → `dsl.illustration`, `dsl.draw.trace`, `dsl.draw.along`, `dsl.draw.field`. Budget nested loops, combine paths of one color. Compare ideas with `preview:true` or `render(dsl,sketches:["A","B"])`. For separate parts see `dsl.stages` and `dsl.compose`.
- Inspect → `geometry:true`, `focus:{id:"hero",zoom:4}`, `proof:"title"`, `get_design(view:"outline",depth:1)` or `view:"nodes"` with `ids` and `fields`. For compact receipts see `dsl.responses`.

### Recovery

- Follow the error hint. Use `render(retry,patch)` or, if offered, `render(retry,width,height)` for missing dimensions. Only success returns a designId.
- REVISION_REQUIRED or STALE_REVISION → check `render(designId)` before retrying. PREVIEW_REQUIRED → inspect full preview.
- For obsolete fields see `tools.render.strict`. Allow strict:false only for legacy migration previews. Repair or preserve old values, then restore strict:true with the current revision.
