---
name: saas-redesign
description: Redesign a Vue 3 app shell into a modern SaaS layout with a collapsible dark vertical sidebar, consistent spacing, and clean card layouts. Use when asked to modernize the navigation or give the UI a polished professional look.
---

# SaaS-style redesign (Vue 3)

Apply to the app shell (`client/src/App.vue`) first, then align views.

## Decisions (confirmed with user)
- Sidebar: dark slate (`#0f172a`), content area light (`#f8fafc`)
- Icons: inline SVG, no icon library, no emojis
- Collapsible to icons-only; state persisted in `localStorage`
- Vertical nav on the left replaces the top nav bar

## Layout
- Root: CSS Grid `grid-template-columns: var(--sidebar-w) 1fr`; `--sidebar-w` is 240px expanded, 64px collapsed. Animate with `transition: grid-template-columns 0.2s`.
- Sidebar: sticky, full viewport height, brand at top, nav list, collapse toggle + profile/language controls at bottom.
- Main: padded 24-32px, max content width ~1400px, sticky page header optional.
- Below 900px width: default to collapsed.

## Nav
- Use `<router-link>` with `active-class`; active item gets lighter background and a clear text color, not just color change.
- Collapsed state: hide labels, keep icon; expose label via `title`/`aria-label`.
- Toggle is a `<button>` with `aria-expanded`.
- Keep existing routes and i18n keys (`t('nav.*')`); do not rename routes.

## Design tokens
- Slate scale: `#0f172a` `#1e293b` `#334155` `#64748b` `#e2e8f0` `#f8fafc`
- Status colors: green / blue / yellow / red only
- Spacing scale: 4, 8, 12, 16, 24, 32. Radius 8px (cards), 6px (controls).
- Cards: white, 1px `#e2e8f0` border, subtle shadow, 16-24px padding, consistent heading size.
- Avoid thick one-sided accent borders on rounded cards.
- Text contrast must meet WCAG AA (4.5:1 body).

## Process
1. Read current `App.vue` template, styles, and any global CSS the views rely on.
2. Move global style variables into `:root` tokens; do not break view-scoped styles.
3. Restructure the template; keep FilterBar, ProfileMenu, LanguageSwitcher functional.
4. Verify in browser at `http://localhost:3000`: every route renders, collapse works and persists, no console errors.
5. Per project rules, delegate `.vue` creation or major edits to the `vue-expert` subagent.

## Don'ts
- No new dependencies.
- No emojis in UI.
- Do not change API calls or data logic.
