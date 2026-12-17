---
name: openpencil-figma-adapter
description: "Adapter that applies the figma-generate-design methodology to OpenPencil. Use this skill WHENEVER interacting with OpenPencil to create or edit designs and wireframes — via the `openpencil` CLI, OpenPencil MCP tools, the running OpenPencil editor, or a .fig file in this project (design/*.fig). Triggers: 'build in OpenPencil', 'draw/create/edit the layout in OpenPencil', 'update the wireframe', 'add a screen/section/modal/form/table/card in OpenPencil', any OpenPencil render/batch_update/eval design work. This skill does not duplicate the Figma skill's methodology or the open-pencil tooling reference; it maps one onto the other."
---

# OpenPencil Adapter for figma-generate-design

This project builds wireframes in **OpenPencil** (`.fig` files under `design/`), not in Figma.
The `figma-generate-design` skill (installed at `.agents/skills/figma-generate-design/SKILL.md`)
is the **source of truth for design methodology**. This adapter explains how to execute that
methodology **through OpenPencil tooling**. The Figma skill itself is untouched and must stay
untouched.

## Relation to other skills (load order)

1. **`open-pencil`** (global skill) — source of truth for OpenPencil *tooling*: CLI commands,
   MCP tool names, design-JSX render syntax and props. Load it first for exact syntax.
2. **`figma-generate-design`** (project skill) — source of truth for *methodology*: section
   planning, design-system reuse, componentization, validation cadence. Read it for the rules.
3. **This adapter** — the mapping. It does not re-teach either side; it translates.

When any OpenPencil interaction starts, follow this order: `open-pencil` →
`figma-generate-design` (methodology sections) → apply the mapping below.

## Rules from figma-generate-design that carry over unchanged

These are methodology rules, independent of the tool. Follow them as written in the Figma skill:

- **Wrapper/parent container first, then fill it** (Step 3). Do not build sections as loose
  top-level nodes and reparent later.
- **Auto Layout by default** — in OpenPencil terms: every container is a flex Frame
  (`flex="row"|"col"`, `gap`, `p`, `justify`, `items`) or a CSS Grid (`grid`, `columns`, `rows`).
  Absolute positioning is the exception and needs a reason.
- **Editability gate**: the deliverable must be editable frames, text, components, and
  hierarchy. Screenshots are only a *verification* artifact (via `export`), never part of the
  design, never a wrapper fill, never a flattened stand-in.
- **Reuse before rebuild**: prefer existing components, variables, and styles already in the
  file ("search before build"). Do not hardcode hex colors or pixel spacing when a variable or
  token exists.
- **Componentize by default**: anything that repeats or maps to a reusable source component
  becomes a Component once, then Instances — not N near-identical frames.
- **Meaningful layer names** matching the source structure.
- **Build and verify section by section**, then validate the whole view.
- **One composition screenshot** after composing, one more only after a targeted fix.
- **Assert the product font** — do not default to Inter; identify the typeface first
  (see the Figma skill's `references/discover-product-font.md`, which applies here too).

## Concept mapping: Figma → OpenPencil

| In figma-generate-design | In OpenPencil |
|---|---|
| Target file (`fileKey`, `create_new_file`) | A `.fig` file path (e.g. `design/wireframe-kit.fig`) in headless CLI mode, or the document open in the editor in app mode (omit the path). MCP: `open_file { path }` / `new_document {}` |
| Read structure (`get_metadata`, read-only scripts) | CLI: `info`, `tree`, `pages`, `node`, `find`, `query`. MCP: `get_page_tree`, `get_node`, `find_nodes`, `query_nodes`, `node_tree` |
| Session (`create_session`, pass `sessionId`) | Not needed. State is per tool call; keep node IDs yourself between calls |
| Design-system discovery (`get_libraries`, `search_design_system`) | Inventory the file itself: MCP `get_components`, `list_variables` / `list_collections` / `find_variables`; CLI `variables`, `find --type COMPONENT`; `analyze colors/typography/spacing` for existing conventions. There is no remote team library — the file's own components and variables are the design system |
| Wrapper frame (`figma.createAutoLayout("VERTICAL")` + resize) | `render` a root JSX `<Frame name="..." w={WIDTH} h="hug" flex="col">` — or `create_shape` + `set_layout` for imperative edits |
| Auto Layout properties (`primaryAxisAlignItems`, `layoutSizing`, etc.) | design-JSX props: `flex`, `gap`/`rowGap`/`columnGap`, `p`/`px`/`py`/`pt`/`pr`/`pb`/`pl`, `justify`, `items`, `grow`, `w`/`h` with `"hug"`/`"fill"`, `grid`/`columns`/`rows` + `colStart`/`colSpan` — full prop table in the `open-pencil` skill |
| Component instances (`importComponentByKeyAsync`, `createInstance`) | MCP `create_component` / `create_instance`; JSX `<Component>` / `<Instance>` elements; `node_to_component` to promote an existing frame |
| Variant selection / `setProperties` text overrides | Simpler model: apply overrides on the instance's children with `set_text`, `update_node`, or `batch_update` |
| Variables (`setBoundVariable`, `setBoundVariableForPaint`) | MCP `create_variable`, `bind_variable`, `set_variable`; `design_to_tokens` to extract existing tokens from nodes |
| Text styles (`textStyleId`) / effect styles (`effectStyleId`) | `set_font`, `set_text_properties`, `set_effects`; JSX props `size`, `weight`, `font`, `color`, `shadow`, `blur` |
| Icons (`figma.createNodeFromSvg`) | `import_svg` (MCP) or `search_icons` / `insert_icon` for icon libraries. Same rule as Figma: **never reconstruct icons from rotated primitives** |
| Batched construction with `Promise.all` | `render` accepts a whole subtree in one call; use `batch_update` for multiple property edits — no need to serialize independent mutations |
| Structural validation via returned node IDs | Every tool response returns node IDs; verify with `get_node` / `node_children` / `get_page_tree` when evidence is missing |
| One composition screenshot for visual validation | `export_image { id }` (node-scoped) or CLI `openpencil export <file> --node <id> -o check.png`; then inspect it |
| Show the user the result | `select_nodes { ids }` + `viewport_zoom_to_fit { id }` in app mode |
| Error recovery (`get canvas, then change`) | `get_jsx` before editing a node and `diff_jsx` to compare before/after; `render` is declarative, so a failed section can simply be re-rendered |

## Adapted workflow

1. **Load `open-pencil`** for CLI/MCP syntax; **load `figma-generate-design`** Steps 1–2 for
   planning and design-system thinking.
2. **Understand the deliverable** (Figma skill Step 1): read source code or the description,
   list the sections and components, identify the product font (use the Figma skill's
   `references/discover-product-font.md` + `list_fonts` / `list_available_fonts`).
3. **Inventory the design system in the file** (replaces Step 2): `info` / `get_page_tree`,
   `get_components`, `list_variables`, `analyze typography/colors/spacing`. Reuse what exists
   before creating new components or variables.
4. **Build** (Steps 3–4): `render` the wrapper frame, then each section into it. Prefer
   declarative JSX (`render`) over imperative mutation; use `batch_update` for tweaks.
5. **Validate** (Step 5): read back counts and IDs via `get_page_tree`/`get_node`; take **one**
   `export_image` of the wrapper; run `lint` and `analyze` for consistency. If a defect shows,
   apply targeted fixes, then one more export. The most recent passing export is final.
6. **Deliver**: in app mode, select the result and zoom to fit; in headless mode, `save_file`
   (or CLI `-w`) and report the file path. Report any sections left unbuilt and why.

## What does NOT apply from figma-generate-design

- `use_figma`, `figma-use`, `create_session`/`sessionId`, Figma MCP servers, `fileKey`.
- Remote/published team libraries, `get_libraries`, `search_design_system`, Code Connect
  (`*.figma.tsx` mappings) — there is no Figma org here; the local file is the library.
- The sibling references `../figma-use/references/*.md` (component/variable/text-style/effect
  patterns, gotchas) — that skill is **not installed**; skip those links. The two references
  inside the figma skill itself (`references/componentization.md`,
  `references/discover-product-font.md`) ARE installed and apply.
- `generate_image` / `generate_vector_illustration` Figma AI credits and `upload_assets` —
  instead use OpenPencil `search_icons` / `insert_icon` / `stock_photo`, or import SVG.
- The "Parallel Workflow with generate_figma_design" (screenshot capture) — not available;
  when content images are needed, place them as editable image fills via `set_image_fill`
  or `stock_photo` and say so.

## Non-goals

This adapter teaches neither OpenPencil tooling details (see the `open-pencil` skill) nor
design methodology rationale (see `figma-generate-design`). When the two sources disagree on
*design quality*, `figma-generate-design` + `ui-ux-pro-max` / `impeccable` win; when they
disagree on *tool behavior*, the `open-pencil` skill wins.
