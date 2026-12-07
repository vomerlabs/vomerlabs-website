# VomerLabs

An independent studio building software, exploring practical uses for AI, and sharing the process. Built with Astro, strict TypeScript, plain CSS, and Markdown/MDX content collections. The site generates static HTML and needs no client framework, CMS, or backend.

Home, Projects, project details, Lab Notes, note articles, About, Contact, and a custom 404 are implemented. The VomerLabs website is the first real project, marked In progress. One explicitly labeled sample note is published to preview the reading experience. Hosting and production launch configuration remain open.

## Development

Use Node.js 22.22.0 or newer (see `.nvmrc`) and the locked npm dependencies:

```sh
npm ci
npm run dev -- --background
npm run astro -- dev status
npm run astro -- dev logs
npm run astro -- dev stop
```

Use background mode as required by [AGENTS.md](AGENTS.md). Astro normally starts at `http://localhost:4321`; check its output or status for the actual port.

```sh
npm run check
npm run build
npm run check:links
npm run preview
```

`check` validates Astro and TypeScript. `build` validates collection content and writes the static site to `dist/`. `check:links` verifies that every internal link in `dist/` resolves and uses the directory URL form. `preview` serves that build locally. CI runs the same check, build, and link checks on every push and pull request.

## Project structure

```text
src/
  assets/fonts/              Local Kedebideri fonts and their OFL license
  components/
    content/                 Formatted dates and scoped Markdown typography
    home/                    Featured projects and recent Lab Notes sections
    lab-notes/               Shared note preview rows
    projects/                Shared project cards
    site/                    Header, footer, contact band, and page intro
    ui/                      Buttons, action links, status, and arrow icon
  config/site.ts             Studio identity, language, and contact email
  content/                   Project and Lab Notes Markdown/MDX entries
  content.config.ts          Collection loaders and metadata schemas
  layouts/BaseLayout.astro   Document, metadata, skip link, and layout slots
  lib/content.ts             Typed queries, sorting, and draft filtering
  lib/reading-time.ts        Shared reading-time estimate
  pages/                     Home, listings, details, About, Contact, and 404
  styles/                    Global tokens, font faces, and document defaults
public/                      Original logo, favicons, and Apple touch icon
docs/content-authoring.md    Content fields, examples, and publishing rules
scripts/check-links.mjs      Post-build internal link check
.github/workflows/ci.yml     Check, build, and link-check CI
PRODUCT.md                   Confirmed product context
DESIGN.md                    Current visual system and component guidance
.impeccable/design.json      Design-panel previews and metadata
```

Pages load content and compose components. Shared components follow real repeated patterns. Use generated `CollectionEntry` types instead of parallel frontmatter interfaces.

## Routes and content

| Route | Purpose |
| --- | --- |
| `/` | Studio introduction, featured projects, studio overview, and three latest published notes |
| `/projects/` | All projects |
| `/projects/[slug]/` | Project metadata, rendered Markdown/MDX, and related notes |
| `/lab-notes/` | All published notes, or an empty state |
| `/lab-notes/[slug]/` | Published article, optional cover and metadata, and related projects |
| `/about/` | Studio focus, approach, and guiding principles |
| `/contact/` | Large email link, copy-to-clipboard fallback, and conversation guidance |
| `/404` | Missing-page recovery with `noindex`; generates `dist/404.html` |

The current content is available at `/projects/vomerlabs-website/` and `/lab-notes/sample-keeping-a-website-simple/`. The note is sample content, not an additional claim of real studio work; replace it or set `draft: true` when it is no longer needed.

Home and Projects share `ProjectCard`, using h3 and h2 card titles respectively. Cards include status, a linked title, description, optional tags, and an About this project button. They use the card image when supplied and fall back to the cover image. Home and Lab Notes share `NotePreview`, with dates, optional estimated reading time, descriptions, topic chips, and h3/h2 titles. Each listing keeps its own empty state.

`getProjects()` and `getFeaturedProjects()` sort by publication date, newest first. `getFeaturedProjects()` selects entries with `featured: true`. `getPublishedLabNotes()` excludes drafts and supplies both note listings and static article paths. Equal dates use entry IDs for stable ordering. Dates do not schedule publication. See [content authoring](docs/content-authoring.md) for schemas, images, related projects and notes, and publishing.

No legacy routes or redirects are configured. If an old public URL ever needs to keep working, add `redirects` in `astro.config.mjs` and verify the generated redirect page and host status code before relying on it.

## Styling and shared components

- Keep page and component presentation in scoped Astro `<style>` blocks.
- Import `tokens.css`, `fonts.css`, and `global.css` through `BaseLayout` only. Global CSS owns document defaults, box sizing, selection, keyboard focus, and reduced-motion safeguards.
- Shared values live in `src/styles/tokens.css`. Use global names such as `--color-text` and `--space-4` directly; avoid page or component aliases for the same value. Keep one-off values local and preserve distinct units and responsive formulas.
- `Prose` anchors its global Markdown selectors to a scoped wrapper. Project details use the default variant; Lab Notes uses `variant="article"`.
- `Button` accepts a required `href`, a label slot, `variant="primary" | "secondary"` (primary by default), and standard anchor attributes. Home and 404 use primary; project cards use secondary. `ActionLink` supplies the shared text links used in homepage, detail, empty, and recovery views.
- Use Astro-processed source images from `src/assets/`. Serve original files such as `public/vomerlabs-logo.svg` unchanged. Preserve the logo's proportions and accessible home-link label.
- Kedebideri regular and bold are served locally with `font-display: swap`; the bold face is preloaded. The OFL license is stored with the fonts. Visitors make no third-party font request.

See [UI usage and token conventions](src/components/ui/README.md) and [DESIGN.md](DESIGN.md). Astro references: [styling](https://docs.astro.build/en/guides/styling/), [content collections](https://docs.astro.build/en/guides/content-collections/), and [routing](https://docs.astro.build/en/guides/routing/).

## Layout interface

`BaseLayout` requires `title` and `description`. Optional props include `canonical`, `ogType` (defaults to `website`), `sharingImage` (accepts `src`, `alt`, and optional `width` and `height`), and `showContactBand` (defaults to `true`). The default slot renders inside `<main id="main-content">`. Named `header`, `footer`, and `head` slots supply the shell and additional metadata. Pages own their headings.

The layout renders `ContactBand` after the main content and before the footer. Contact uses `showContactBand={false}`. `SiteFooter` accepts `showDivider` for its optional top separator; Contact enables the separator. Back to top targets the shared `#main-content` skip target. `StudioPageIntro` supplies the shared About, Contact, Projects, and Lab Notes heroes with `label`, `description`, a heading slot, and optional `showDivider` (default `true`). The two indexes disable that hero divider.

The layout appends the studio name to page titles while avoiding duplication on Home. Astro's `site` setting supplies the production origin for canonical URLs and Open Graph images. The canonical link and `og:url` use the same URL, including any page-level override. Lab Note detail pages use the `article` Open Graph type.

The default share image is the 1200 × 630 VomerLabs wordmark in `public/og-vomerlabs.png`. Project detail pages use their card screenshot or fall back to their cover image, rendered as a top-aligned 1200 × 630 JPEG with the source image's alt text. Projects with neither image use the wordmark. Pass a public image URL or a processed image's `.src` to `sharingImage`.

## Launch work

Configure the sitemap, robots rules, and static-host 404 behavior. Preserve missing-page HTTP 404 responses rather than rewriting every unknown URL to a successful page. Verify delivery for `hi@vomerlabs.com`; the repository currently supplies direct email links and no form, analytics, or response-time promise.

Add real projects and writing when supplied, and replace or hide the sample note before a production release. Keep About focused on the studio without invented biography, credentials, or results. The selected Working Index identity and existing review artifacts remain the baseline; current constraints stay in this README and in [PRODUCT.md](PRODUCT.md).
