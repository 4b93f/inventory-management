---
name: vue-component-analysis
description: Analyze Vue 3 component structure and report code-reuse opportunities, oversized components, and violations of project rules. Report only, never edits code. Use when asked to review, audit, or suggest optimizations for Vue components or views.
---

# Vue component analysis

Read-only. Produce a report; do not modify files.

## Target
- Argument given: analyze that file (or directory).
- No argument: analyze all of `client/src/views/*.vue` and `client/src/components/*.vue`, plus `client/src/composables/`.

## Checks

### 1. Code reuse
- Markup blocks repeated across files (stat cards, tables, modals, filter controls, status badges). Suggest a shared component with props/slots.
- Repeated logic across `<script>` blocks (formatting, date handling, aggregation, fetch + loading/error state). Suggest a composable or `client/src/utils/` helper. Check existing `utils/` and `composables/` first and point to what already exists.
- Repeated scoped CSS that belongs in shared styles in `App.vue`.

### 2. Component size and cohesion
- Flag `.vue` files over ~400 lines, or `<script>` over ~200 lines.
- Flag mixed concerns: data fetching, aggregation, and presentation in one component; inline SVG chart code that could be extracted.
- Flag prop drilling more than two levels, and modals owning data they should receive as props.

### 3. Project rules (from CLAUDE.md)
- `v-for` keys must be unique ids (`sku`, `month`, ...), never `index`.
- Dates validated before `.getMonth()` and similar calls.
- Raw data in refs, derived data in computed properties (not recomputed in methods called from the template).
- No emojis in UI text.
- Colors follow the slate palette; status colors only green/blue/yellow/red.
- Components referenced in templates are imported and registered (unresolved components are bugs).
- API calls go through `client/src/api.js`, and each endpoint it calls exists in `server/main.py`.

## Method
1. List target files with line counts (`wc -l`), sort largest first.
2. Grep for patterns: `:key="index"`, `getMonth(`, emoji ranges, `axios` outside `api.js`.
3. Read the flagged and largest files; compare templates and script helpers across files for duplication.
4. Only report what you verified in the code. Cite `path:line`.

## Report format
Markdown, in this order:
1. **Summary**: file count, top 3 issues.
2. **Rule violations**: table of `file:line | rule | fix`. These come first, since they are likely bugs.
3. **Reuse opportunities**: each with the files involved, the proposed component/composable name, and its props.
4. **Size and cohesion**: per file, with a suggested split.
5. **Suggested order of work**, highest value and lowest risk first.

Keep suggestions concrete and small enough to be one PR each. If nothing is found in a category, say so.
