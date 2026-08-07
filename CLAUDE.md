# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview
Volks-Typo is an Astro 5 blog theme exploring the aesthetic tension between Bauhaus modernism and WW2-era monumental design — minimalist, high-contrast, with bold industrial typography (Oswald / Roboto Condensed headings, Work Sans body, JetBrains Mono code) and a strong 8-point grid. It ships as a static site with (by design) minimal client-side JavaScript.

## Commands

```bash
npm install              # Install dependencies
npm run dev               # Dev server at http://localhost:4321
npm run build              # Production build to ./dist/
npm run preview            # Preview the production build locally
npm run astro ...          # Run arbitrary Astro CLI commands (e.g. astro add)
npm run check               # astro check — TypeScript/template type checking
npm run lint                 # ESLint over .js/.ts/.astro
npm run format                 # Prettier --write .
npm run test:features           # Playwright browser test suite
```

- There is no separate unit-test runner — all automated tests are Playwright browser tests in `tests/`.
- To run a single Playwright test file or test, use the Playwright CLI directly (not the npm script), e.g.:
  `npx playwright test tests/blog-structure.spec.js`
  `npx playwright test -g "sample blog post renders with proper layout"`
- `npm run test:features` auto-starts `npm run dev` as its web server (see `playwright.config.js`), so a dev server does not need to be started manually first.
- Visual regression baselines live in `tests/features.spec.js-snapshots/`; if a UI change intentionally alters rendered output, regenerate them with `npx playwright test --update-snapshots`.

## Architecture

### Content is loaded via `import.meta.glob`, not the Content Collections API
`src/content/config.ts` defines an Astro Content Collections schema (`blog`) with a Zod schema (title, date, excerpt, categories, tags, author, image, etc.). **However, no page actually queries it with `getCollection()`.** Every page that lists or renders posts (`src/pages/blog.astro`, `src/pages/blog/[...slug].astro`, `src/pages/categories/[category].astro`, `src/components/Sidebar.astro`) instead calls `import.meta.glob('../content/blog/*.md', { eager: true })` (and a separate glob for `*.mdx`) directly against `src/content/blog/`. This means:
- The Zod schema in `src/content/config.ts` is effectively unused/unenforced — frontmatter is read as loose `post.frontmatter.*` with no validation.
- Post slugs are derived from the filename at each call site independently, via `post.file.split('/').pop().replace(/\.(md|mdx)$/, '')` — there is no shared helper, so this string-manipulation is duplicated across pages.
- When adding a new page that needs the post list, follow the existing `import.meta.glob` pattern (merging `.md` and `.mdx` globs) rather than introducing `getCollection()`, to stay consistent with the rest of the codebase — unless you're deliberately migrating everything to Content Collections (a bigger, cross-cutting change).

### `.mdx` posts are inconsistently supported outside of page rendering
`src/pages/rss.xml.js` and `src/pages/search.json.js` only glob `*.md` (not `*.mdx`), while `blog.astro`, `blog/[...slug].astro`, `categories/[category].astro`, and `Sidebar.astro` glob both. This means MDX posts render as full pages and appear in blog/category listings and the sidebar, but silently **do not appear** in the RSS feed or in site search results. Keep this in mind when adding MDX posts or when touching either of these two endpoints — likely a bug to fix if asked to make MDX posts fully first-class, otherwise just be aware of it.

### Blog content must live in `src/content/blog/`, not `src/pages/blog/`
`src/pages/blog/[...slug].astro` is the single dynamic route that renders every post via `getStaticPaths()`. `tests/blog-structure.spec.js` explicitly asserts no `.md`/`.mdx` files exist in `src/pages/blog/`, since a stray content file there would otherwise be treated as a literal Astro page.

### Category slugging is duplicated
Category URLs are generated from the raw category string the same way in three separate templates: `category.toLowerCase().replace(/[\/\s]+/g, '-')` (in `[...slug].astro`'s tag links, and in `[category].astro`'s `getStaticPaths`). There's no shared util for this — if you change the slugging rule, update all call sites, and check `Header.astro`'s client-side search rendering doesn't rely on it too.

### Search is a static JSON endpoint consumed client-side
`src/pages/search.json.js` builds `public`-style JSON (title, url, date, excerpt, categories) from posts at build/request time. `Header.astro` fetches `search.json` client-side (inline `<script>`) and does substring filtering in the browser to power the search overlay — there is no server-side search. Because this endpoint only globs `.md`, see the MDX caveat above.

### Dark mode: inline pre-hydration script + CSS custom properties
`public/theme-init.js` is loaded via a blocking `<script is:inline>` in `Layout.astro`'s `<head>`, *before* any styles/content render, and sets `document.documentElement.dataset.theme` from `localStorage` or `prefers-color-scheme` to prevent a flash of unstyled/wrong-theme content. `ThemeToggle.astro` flips the attribute and persists the choice. All theming is CSS custom properties redefined under `[data-theme="dark"]` in `src/styles/global.css` — components should style via `var(--color-*)` tokens, never hardcoded colors, and dark-mode overrides for the few remaining hardcoded colors (e.g. category tag ochre/dark-red in search results) are added as explicit `:global([data-theme="dark"]) ...` blocks in each component's scoped `<style>`.

### Base path / deployment configuration
The site supports deployment either at a domain root (Netlify/Vercel) or under a subdirectory (GitHub Pages), controlled by two env vars read in `astro.config.mjs`: `SITE` and `BASE_PATH`. Every internal link in components/pages must be prefixed with `import.meta.env.BASE_URL` (see the `const base = ...` pattern repeated in `Header.astro`, `blog.astro`, `[...slug].astro`, `[category].astro`) rather than hardcoded absolute paths, or links break under a non-root `BASE_PATH`. `.github/workflows/deploy.yml` builds and deploys to GitHub Pages with `SITE=https://jdrhyne.github.io` and `BASE_PATH=/volks-typo/`.

### Design tokens
All spacing, color, and font tokens are CSS custom properties defined once in `src/styles/global.css` (`:root` and `[data-theme="dark"]`) and consumed throughout scoped component styles:
- Spacing: 8px grid via `--grid-unit` (always use `calc(var(--grid-unit) * N)`, never raw px).
- Colors: `--color-background`, `--color-surface`, `--color-text-primary/secondary/muted`, `--color-border`, `--color-accent` (semantic tokens layered over the raw `--color-white/black/…` and `--color-accent-red` palette).
- Fonts: `--font-heading-primary` (Oswald), `--font-heading-secondary` (Roboto Condensed), `--font-body` (Work Sans), `--font-mono` (JetBrains Mono) — all self-hosted via `@fontsource/*`, imported in `Layout.astro`.
- Layout: `--max-width` (1200px), `--sidebar-width` (320px, desktop breakpoint at 1024px), `--content-padding`.

### Site metadata/config
`src/config.ts` is the single place for site title, description, author, social links, and `siteUrl` — components read from it (e.g. `Header.astro`, `SEO.astro`, `Sidebar.astro`) rather than hardcoding values.

### Component structure
- `Layout.astro` — root HTML shell: fonts, global CSS, theme-init script, `SEO.astro`, then `Header` / optional `Sidebar` / page content (`<slot />`) / `Footer` in a CSS grid (single column on mobile, sidebar + content on desktop).
- `Header.astro` — sticky header; owns hamburger mobile-menu logic and the client-side search overlay (both plain inline `<script>`, no framework).
- `Sidebar.astro` — author bio, recent posts, category list; independently globs blog content (see content-loading caveat above).
- `SEO.astro` — meta tags, Open Graph, Twitter card, canonical URL, RSS `<link>`, driven by `Layout` props and `config.ts` defaults.
- `TableOfContents.astro` — renders headings extracted by `src/utils/table-of-contents.ts` (regex-based Markdown heading parser, not an AST), used only on the post page for H2/H3 scroll-spy navigation.
- `src/utils/reading-time.ts` — strips frontmatter/code/markdown syntax via regex and estimates reading time at 200 wpm; used per-post on `[...slug].astro`. `blog.astro`'s listing hardcodes `"5 min read"` rather than computing it — a known inconsistency if asked to fix listing pages.

## Content Frontmatter
Posts go in `src/content/blog/*.md` or `*.mdx`. Recognized frontmatter fields (read ad hoc from `post.frontmatter`, not schema-validated at runtime despite `content/config.ts`): `title`, `date` (`YYYY-MM-DD`), `author`, `excerpt`, `description`, `categories` (array), `tags` (array), `image`, `draft`. Note `draft` is defined in the Content Collections schema but, since pages bypass that API, is **not actually respected anywhere** — a `draft: true` post still gets built and listed. Flag this if asked to implement draft-hiding.
