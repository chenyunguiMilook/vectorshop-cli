---
name: vectorshop-design
description: Create, render, inspect, revise, and export editable vector designs with the VectorShop MCP tools. Use for posters, menus, flyers, banners, social graphics, business cards, signs, invitations, covers, editable monochrome icons, SF Symbols, and other requests that should deliver a PNG plus an editable .vsp or .vsm source file.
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

1. Preserve the brief, language, size, exact copy and assets. To edit an existing design, inspect `get_design` and patch only the requested fields. For new work call `emit` with the brief and category. If unsure, use `category:"auto"` when available or `list_categories`.
2. Create original work unless the user chooses a template. If asked, show templates with `compare:true` where supported. Check locale, size and capacity before `render(template,locale,data)`. Never invent copy, prices or QR destinations.
3. Translate the brief into one visible action. Imagine two different silhouettes, choose the one that reads without explanation. Reserve the clearest space for what happens between subjects. In a visual pun keep a distinctive feature of each. For data, show the requested comparison directly and keep texture off marks and labels. Make detail reward a second look. When unsure compare rough shapes with `render(dsl,sketches:["A","B"])` if supported.
4. Call `render` with component DSL as a JSON string in `dsl`, no wrapper. Pass assets via `assets`. Keep strict validation on. Inspect the PNG small first. Can you read the intended action as well as the subject? Remove competing cues and accidental meanings. At full size check copy, contrast, crop and joins. Fix defects and red lines.
5. Keep the latest `designId` and `revision` together. Use `render(designId, revision, patch)`. For script tweaks send only a unique fragment, e.g. `{"op":"set","id":"ink","props":{"js":[["n:80","n:32"]]}}` if supported. For text use e.g. `{"op":"set","id":"title","props":{"fontSize":72}}`. Check the receipt and image. Review the full design without focus or proof before delivery.
6. Call `export` with `export(designId, revision, outPath)` using an absolute .vsp path. Recheck after asset or revision changes. Never drop a revision on retry. Use `replace:true` only with express overwrite approval. Verify final PNG dimensions and background, including any auto-crop. Deliver PNG and .vsp as attachments or absolute paths.

### On demand

Use only options the server advertises. Look up a single topic via `get_skill`, e.g. `dsl.path`, `dsl.display`, `dsl.raster`, `dsl.blendMode` or `tools.render.patch`. Full category manuals can be thousands of tokens. Prefer a field lookup.

- Prefer native shapes and editable type. For a custom subject, adapt the proportions and viewpoint of a `dsl.illustration` study. For tapered contours, repetitions, hatching or patterns, use `dsl.draw` with `preview:true`. Calculate geometry inside a script layer, keeping text separate. Count all layers made by nested loops. Group same-color marks into a compound path. Use `dsl.draw.trace`, `dsl.draw.along` or `dsl.draw.field` for one technique.
- For a reusable illustration see `dsl.stages` and `dsl.compose`. Preview with `render(part:"hero",dsl)`, patch the same part, then place its latest `parts` entry. Export the assembled board.
- For precise work use `geometry:true`, `dsl.geometry.check` and the finding’s focus with its revision. For a close look use `focus:{id:"hero",zoom:4}`. For a difficult title check `proof:"title"`. Preserve intentional gaps and corners.
- Locate layers via `get_design(view:"outline",depth:1)` or `query`, then `view:"nodes"` with `ids` and `fields`. Patch by id with set, replace, insert, remove or move. For instance copy use setValues with localized property names and an id or unique exact match. Check `fields:["changes","geometry.issues"]` or `dsl.responses` when needed.

### Recovering older .vsp workflows

- If a failed first render offers `retry`, use `render(retry,patch)` with that token to correct the draft. Only a successful preview gives a designId.
- For `REVISION_REQUIRED` or `STALE_REVISION`, inspect `render(designId)` before deciding whether to reapply the edit. For `PREVIEW_REQUIRED`, render and review the full design first. Never export an unreviewed DSL or bypass a failed check.
- If a verified older draft contains obsolete fields, consult `get_skill(name:"tools.render.strict")` where available. Preview the original with `render(dsl,strict:false)` only for that migration. Fix obsolete fields or preserve their original values, then review `render(designId,revision,strict:true)`. Use its latest ID and revision for export.

## Quality and delivery rules

- Preserve the user's exact factual copy unless they ask for rewriting. Flag missing facts instead of fabricating prices, dates, addresses, claims, or contact details.
- Prefer a small number of strong visual ideas over crowded decoration.
- Keep text inside safe margins and make the main message readable at thumbnail size.
- Use `render` / `symbol_render` for in-memory iteration and `export` / `symbol_export` for writing deliverables.
- For `.vsp` designs, default to free 1x output. Request 2x or 3x only when the user asks for it; if Pro entitlement is unavailable, deliver 1x and explain the limitation.
- Never claim completion before inspecting the final rendered image.
