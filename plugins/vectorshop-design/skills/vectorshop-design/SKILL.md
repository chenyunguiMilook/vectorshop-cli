---
name: vectorshop-design
description: Create, render, inspect, revise, and export editable vector designs with the VectorShop MCP tools. Use for posters, menus, flyers, banners, social graphics, business cards, signs, packaging, maps, programs, invitations, editorial spreads, covers, editable monochrome icons, SF Symbols, and other requests that should deliver a PNG plus an editable .vsp or .vsm source file.
---

# VectorShop Design

Use the VectorShop MCP tools for the complete design loop. Do not replace them with shell commands or hand-written `.vsp` files.

## Choose the document type

For monochrome icons, SF Symbols, or `.vsm` requests, use the symbol workflow below. For posters and other composed designs, use the `.vsp` workflow. `.vsm` icons use native shapes, boolean operations and three weight masters; they are separate from `.vsp` reusable component instances.

## Symbol workflow

1. Call `symbol_emit` with the brief before writing a symbol spec. It returns the current schema, coordinate/boolean-order rules and runnable examples.
2. Create a spec with stable page/shape IDs. Use a consistent viewBox and stroke/corner style across an icon family. For existing `.vsm` work, call `symbol_get_design(file)` to retain native geometry, reference assets and page metadata.
3. Call `symbol_render` and inspect the actual UltraLight/Regular/Black and 16/24/32px previews. Check recognition, optical centering, margins, endpoints and negative space. Fix every geometry error and visible defect.
4. Iterate with `symbol_render(designId, revision, patch)`. Use `symbol_get_design(designId)` when the current spec is unclear. Render every page at the current revision before export.
5. Deliver with `symbol_export(designId, revision, outPath)` using an absolute `.vsm` path. This writes the editable native document and transparent PNGs. Request `svg:"plain"` for an ordinary SVG, or `svg:"sf-symbol"` for an SF Symbols template when requested; report template export separately from system/runtime compatibility validation.
6. Deliver the PNG and `.vsm`; include any requested SVG. `.vsm` editing currently has no `.vsp` Pro lock. Do not reuse `.vsp` Pro messages for icons.

If the connected server lacks `symbol_*`, explain that its CLI binary needs the release containing symbol authoring. Do not fabricate unavailable tools or hand-write package internals.

## .vsp workflow

1. For new work, call `emit` with the brief, size and locale. Use the known category or `category:"auto"` and check `list_categories` if ambiguous. Keep the language, exact copy and supplied assets. Flag missing facts. Never invent prices, dates, claims or QR destinations.
2. Design from scratch unless the user chooses a template. If asked, show candidates via `compare:true` where supported. Check size, locale and capacity before `render(template,locale,data)`. For an existing design, inspect `get_design` and patch only requested fields.
3. Design for how the piece will be used. At a distance, pair a bold silhouette with one decisive cue. In print, plan around folds and edges. For lists, test the longest row and align values. For routes or instructions, trace each path in order. For trends, keep changes and units legible without decoration. For an expressive image, make the action visible through shape, contrast and negative space. Keep a distinct feature of each subject in a visual pun. If torn, compare rough shapes via `render(dsl,sketches:["A","B"])`.
4. Call `render` with strict component DSL as a JSON string in `dsl`, assets via `assets`. If `emit` offers `checkText`, pass that token to compare quoted copy with rendered text layers. Review unmatched quote numbers against the brief, including intentionally split text. Inspect the actual PNG at reading distance and close up. Check hierarchy, accents, line breaks, contrast, joins and crop. Fix defects and red lines.
5. Keep the latest `designId` and `revision` together. Use `render(designId, revision, patch)`, e.g. `{"op":"set","id":"title","props":{"fontSize":72}}`. For a script edit use `props:{"js":[["n:80","n:32"]]}` with a unique match if supported. Check the receipt and image. Review the whole board without focus or proof before delivery.
6. Call `export` via `export(designId, revision, outPath)` with an absolute .vsp path. Never drop a revision. Use `replace:true` only with express overwrite approval. Verify final dimensions and background. Deliver PNG and .vsp as attachments or absolute paths.

### Focused lookups

Use only options advertised by the server. Prefer a field via `get_skill` such as `dsl.path`, `dsl.display`, `dsl.raster`, `dsl.blendMode` or `tools.render.patch`. Whole manuals can cost thousands of tokens.

- Prefer native shapes, editable type and auto layout. On supporting servers, `dsl.rows` shows how to turn a string matrix into native instances. Edit one with `setValues` by id or unique exact match, using the property names from the master.
- Adapt a `dsl.illustration` study or look up `dsl.draw.trace`, `dsl.draw.along` or `dsl.draw.field` for contours, spacing or patterns. Use `preview:true` for visual choices. Keep type outside scripts. Budget nested loops and combine same-color marks into compound paths.
- For reusable artwork see `dsl.stages` and `dsl.compose`. Preview `render(part:"hero",dsl)`, patch the part and place its latest `parts` entry.
- Inspect with `geometry:true`, `dsl.geometry.check`, `focus:{id:"hero",zoom:4}` or `proof:"title"`. Locate layers by `get_design(view:"outline",depth:1)` or `query`, then `view:"nodes"` with `ids` and `fields`. For smaller receipts see `dsl.responses`.

### Recovery

- If the first draft returns `retry`, correct it via `render(retry,patch)`. Only a successful preview creates a designId.
- For `REVISION_REQUIRED` or `STALE_REVISION`, inspect `render(designId)` before reapplying changes. For `PREVIEW_REQUIRED`, render and review the full design. Never export unreviewed work.
- For verified obsolete fields, see `tools.render.strict`. Use `render(dsl,strict:false)` only to preview a legacy migration. Correct or preserve old values, return to `render(designId,revision,strict:true)` and use the latest revision.

Use in-memory previews for iteration. Default to free 1x PNG. For requested 2x or 3x without Pro entitlement, deliver 1x and explain the limit.
