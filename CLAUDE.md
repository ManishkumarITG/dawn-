# CLAUDE.md

This file is auto-loaded into Claude Code's context. It documents this repo and defines working rules for any future edits.

---

## Working Rules (read before doing any work)

1. **Read this file first.** Before starting any task — edits, refactors, reviews — re-read this file end-to-end. It is the source of truth for conventions and the change log.
2. **Log every code change.** After any file edit or creation in this repo, append an entry to the [Change Log](#change-log) at the bottom of this file. One entry per logical change, not per file.
3. **Log format:** ` - YYYY-MM-DD — <path/to/file> — <what changed and why in one line>`. Use today's date (the environment provides it). Group multi-file changes under one dated bullet with indented sub-bullets if they share a purpose.
4. **Do not edit history.** Never rewrite or delete past change-log entries. Only append.
5. **If a change is reverted,** add a new entry noting the revert — do not remove the original.

---

## Project Overview

This is a **Shopify theme** based on **Dawn** (Shopify's reference theme). It follows the standard Shopify theme layout — Liquid templates + JSON section configs + vanilla JS + CSS modules. No build step; files are served directly by Shopify's theme runtime.

## Directory Structure

```
dawn/
├── assets/       (185 files) CSS, JS, SVG icons, images. Flat folder — Shopify serves these at /assets/<name>.
├── config/       Theme-wide settings.
│   ├── settings_schema.json   Editable settings exposed in the theme editor.
│   └── settings_data.json     Currently saved setting values.
├── layout/       Top-level HTML shells.
│   ├── theme.liquid           Default layout for all pages.
│   └── password.liquid        Password-protected storefront layout.
├── locales/      Translations. `*.json` for storefront strings, `*.schema.json` for theme-editor strings. `en.default.json` is the base.
├── sections/     (54 files) Reusable page regions. Each `.liquid` file has a `{% schema %}` block. JSON files in here (e.g. `header-group.json`) are section groups.
├── snippets/     (37 files) Small reusable Liquid partials rendered via `{% render 'name' %}`.
└── templates/    Page-type templates. `.json` files compose sections; `.liquid` files are legacy/standalone.
    └── customers/             Account-area templates (login, register, order, etc.).
```

## Key Conventions

- **Liquid is the templating language.** Tags: `{% ... %}`, output: `{{ ... }}`. Use `{%- -%}` to strip whitespace.
- **Sections** must contain a `{% schema %}` JSON block at the bottom declaring settings, blocks, and presets.
- **Snippets** are rendered with `{% render 'snippet-name', arg: value %}`. Snippets get an isolated scope — pass data in explicitly.
- **Assets** are referenced via `{{ 'file.css' | asset_url }}` and `{{ 'file.js' | asset_url | script_tag }}`.
- **JS is vanilla** — custom elements (e.g. `<product-form>`, `<cart-drawer>`) extending `HTMLElement`. No framework, no bundler.
- **CSS is modular** — `component-*.css` per component, `section-*.css` per section, loaded on demand via `{{ 'file.css' | asset_url | stylesheet_tag }}`.
- **Translations** use `{{ 'namespace.key' | t }}`. New UI strings must be added to `locales/en.default.json` (storefront) or `en.default.schema.json` (editor).
- **No build step.** Edit files directly; Shopify CLI (`shopify theme dev`) hot-reloads on push.

## Editing Guidance

- Prefer editing existing sections/snippets over creating new ones. Dawn's structure is well-factored.
- When adding a setting, update both `settings_schema.json` (if global) OR the section's `{% schema %}` block, and reference via `settings.key` or `section.settings.key`.
- Keep accessibility intact: Dawn uses ARIA attributes, focus traps, and `sr-only` patterns deliberately — preserve them.
- Test changes in a dev store with `shopify theme dev` — there is no unit test suite for Liquid.

---

## Change Log

<!-- Append new entries at the bottom. Format: - YYYY-MM-DD — <file> — <what/why> -->

- 2026-04-18 — `CLAUDE.md` — Initial creation. Documented repo structure, conventions, and working rules for future Claude sessions.
- 2026-04-18 — `sections/header.liquid` — Full rewrite to Flipkart-style layout: blue top bar (logo + "Explore Plus" tagline, search form posting to `routes.search_url`, Login/Account button, Become-a-Seller link, More dropdown placeholder, Cart with item-count bubble) and a white category strip below. Categories are driven by a new `category` block type (text `name` + url `link`, no images) with 10 Flipkart defaults preset. Retained `sticky-header` custom element and Organization JSON-LD; dropped legacy mega-menu/drawer/locale-form paths since they are replaced by the Flipkart layout for this practice build.
