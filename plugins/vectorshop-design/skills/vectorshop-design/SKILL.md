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

1. Read the user's brief, target dimensions, copy, assets, language, and delivery location. Make conservative assumptions when details are missing.
2. Call `emit` with the brief and a known category. When supported, `category:"auto"` infers the category only. Otherwise use `list_categories` when unsure. For an existing design, inspect `get_design` and patch the requested fields without replacing the document.
3. Create original work by default. Use a template only when the user selects one. If asked to show templates, use `compare:true` when supported and let the user choose. Check locale, size and capacity before `render(template,locale,data)`. Never invent missing content or QR destinations. For original work, consider distinct compositions. Look up individual topics with `get_skill`, e.g. `dsl.inspiration`, `dsl.raster` or `dsl.blendMode` when advertised. Use `preview:true` for visual examples and `detail:"full"` only when needed.
4. Build one coherent component-DSL document from the returned guidance. Keep simple work in one pass. For original vector art, if advertised, use `dsl.illustration`. Preview one technique with `preview:true`. Adapt the construction to your own silhouette, proportions and viewpoint. When advertised, use `render(geometry:true)` for precision work. Consult `dsl.geometry.check` for path bounds, seams, tangents and Boolean results. Preserve intentional corners and gaps. Recheck after edits. If a finding returns `focus`, reuse it with the original `revision` to zoom in. Include `patch` for a before/after comparison in the same area. When advertised, use `render` with `focus:{id:"hero",zoom:4}` or a page rectangle per `dsl.focus` for close inspection. Omit `focus` to review the complete composition before export. For intricate subjects that need independent review or repeated placement, use `emit(staged:true)` when advertised, or consult `dsl.stages` after emit. Reserve space and agree on palette and stroke weights. Preview each illustration with `render(part:"hero",dsl)` when supported. Check its silhouette, fix defects with the same `part` and use the latest returned `parts` entry with x, y and width. See `dsl.compose` for placement. Review the combined board, patch by group/originalID and export the final board only. Use user-supplied assets through the tools' `assets` argument; do not invent local paths.
5. Call `render` with the raw JSON string in `dsl`, without a JS wrapper or Markdown. Enable `strict:true` on the first render when supported. Inspect the returned image itself, not only the DSL or validation text. Check hierarchy, spacing, alignment, contrast, cropping, legibility, and visual balance.
6. Check change receipts against the requested result. When advertised, use `fields:["changes","geometry.issues"]` for focused feedback and `detail:"full"` for missing diagnostics. If advertised, look up a single parameter with `get_skill(name:"tools.render.patch")`. Use `detail:"full"` only for its complete schema. Consult `dsl.responses` on demand. Keep strict checks enabled on retries. Fix every reported red line and any visible design defect, then render again. Keep the latest returned `designId` and `revision` together. For local changes use `render(designId, revision, patch)` (`set` / `replace` / `remove` / `insert` / `move`, located by element `id`) instead of resending the whole DSL. When supported, use `get_design(view:"outline",depth:1)` to locate a node, then `view:"nodes"` with `ids` and `fields`. Patch instance text with `setValues` using localized property names. When advertised, use `match` instead of id for a unique exact match on instance values. For uncertain or duplicate text, use `get_design(query:…,fields:["values"])` to confirm the id or path. For a redesign, render a fresh DSL as a separate design and preserve the original. Continue until the image is polished and `redLineCount` is zero.
7. Call `export` only after the final render is satisfactory. Use `export(designId, revision, outPath)` with an absolute `.vsp` path. If a revision or asset changes, render and inspect again. Never retry by dropping the revision. Do not set `replace:true` unless the user explicitly approved overwriting existing output.
8. Deliver both the PNG and `.vsp`. In a messaging channel, attach the generated files when the host provides a file-send tool; otherwise report their absolute paths clearly.

### Recovering older .vsp workflows

- For `REVISION_REQUIRED` or `STALE_REVISION`, inspect `render(designId)` before deciding whether to reapply the edit. For `PREVIEW_REQUIRED`, render and review the full design first. Never export an unreviewed DSL or bypass a failed check.
- If a verified older draft contains obsolete fields, consult `get_skill(name:"tools.render.strict")` where available. Preview the original with `render(dsl,strict:false)` only for that migration. Fix obsolete fields or preserve their original values, then review `render(designId,revision,strict:true)`. Use its latest ID and revision for export.

## Quality and delivery rules

- Preserve the user's exact factual copy unless they ask for rewriting. Flag missing facts instead of fabricating prices, dates, addresses, claims, or contact details.
- Prefer a small number of strong visual ideas over crowded decoration.
- Keep text inside safe margins and make the main message readable at thumbnail size.
- Use `render` / `symbol_render` for in-memory iteration and `export` / `symbol_export` for writing deliverables.
- For `.vsp` designs, default to free 1x output. Request 2x or 3x only when the user asks for it; if Pro entitlement is unavailable, deliver 1x and explain the limitation.
- Never claim completion before inspecting the final rendered image.
