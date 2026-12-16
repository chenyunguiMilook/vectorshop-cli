# Symbol workflow

For monochrome icons, SF Symbols or .vsm use native shapes, booleans and three weight masters. If symbol tools are absent, explain the required CLI upgrade.

1. Start with `symbol_emit` for a runnable example. If supported, request just the needed `topic` (spec, guide, stroke, weights, examples, patch or export). Use `detail:"full"` for the full manual. Read existing work with `symbol_get_design(file)`. Preserve IDs, geometry, references and metadata. Unify viewBox, stroke and corner treatment across a family.
2. Inspect `symbol_render` at UltraLight/Regular/Black and 16/24/32px. Fix recognition, centering, gaps, margins and geometry via `symbol_render(designId, revision, patch)`. Inspect uncertain state with `symbol_get_design(designId)`. Preview every page at the current revision.
3. Use `symbol_export(designId, revision, outPath)` with an absolute .vsm path. Deliver transparent PNGs and editable .vsm. For requested SVG choose `svg:"plain"` or `svg:"sf-symbol"` and distinguish successful export from runtime compatibility.
