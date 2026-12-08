# CLAUDE.md: project context for AI assistants

This file orients an AI coding assistant working on this repository. Read it first.

## What this is

The personal portfolio of **Swetha Thanabalan** (Product / UX / Visual Designer),
live at **swethathanabalan.com**.

**The live site is the static folder `new-site/`.** It is plain HTML, CSS and JS with no
framework and no npm build. The old React/Vite app in `src/` (plus `public/`, `package.json`,
`vite.config.ts`, etc.) is **not deployed**. It stays only for reference. Don't edit it
expecting the live site to change.

- **Hosting:** GitHub Pages via GitHub Actions (`.github/workflows/deploy.yml`), custom
  domain from `CNAME` (`swethathanabalan.com`). DNS is at Porkbun.
- **Fonts:** Google Fonts: Fraunces (headings), Inter (body), Caveat (handwritten notes).

## How the site is built

- **`new-site/index.html` is the single source file.** It holds every page, all styles
  (one `<style>` block) and all scripts (at the bottom).
- Pages are `<section>`s in that file, shown by a small hash router:
  home, `#about`, `#photography`, `#graphic-design`, `#sahay`, `#monster-walk`, `#septa`,
  `#adult-you`. Links use real paths plus `data-spa="<id>"` (e.g.
  `<a href="/project/sahay/" data-spa="sahay">`). On click the router switches the hash
  instead of loading a new page.
- **`scripts/build-project-pages.py` generates the indexable pages** from `index.html`:
  `/project/sahay/`, `/project/monster-walk/`, `/project/septa/`, `/project/adult-you/`,
  `/about/`, `/photography/`, `/graphic-design/`. Each gets its own title, description,
  canonical, OG/Twitter tags, JSON-LD and cover image. The script also rewrites
  `new-site/sitemap.xml` (including gallery images). Standard library only.
- **Never hand-edit the generated pages.** Edit `new-site/index.html`, then run:

  ```bash
  python3 scripts/build-project-pages.py
  ```

  Commit the regenerated files too. The deploy workflow also runs the script.
- **Redirect stubs (keep them):** old URLs `/project/sahay-home-companion/`,
  `/project/talofa-games-retention/`, `/project/septa-mobile-redesign/`,
  `/project/adult-you-platform/`, `/project/wanderai/`,
  `/project/amazon-cancellation-teardown/`, `/deck/`, `/deck/quick/` and `404.html` are
  small redirect pages that keep old links working.

## Run / deploy

```bash
cd new-site && python3 -m http.server 8000   # open http://localhost:8000
```

- **Deploy:** pushing to `main` runs the workflow: build project pages, then upload
  `new-site/` to GitHub Pages. **Pushing to `main` deploys to the live site. Confirm with
  the user before pushing.**
- If a deploy fails with `No artifacts named "github-pages" were found` right after a
  successful upload, it is a transient GitHub error. Re-run the workflow
  (`gh run rerun <id>`).

## Where things live (in `new-site/`)

- Theme tokens: CSS variables on `:root` in `index.html`. Light, dark and high-contrast
  themes use `data-theme` on `<html>` and the theme menu in the nav.
- Galleries: `assets/photography/`, `assets/graphic/`. About photos/video: `assets/about/`
  (tap-to-flip stacks, `[data-deck]`). Every image needs alt text (the lightbox reads it).
- Sahay prototype: `assets/sahay-app/` (embedded in an iframe on the Sahay page).
- Project covers / OG images: `assets/<project>/cover.jpg` (set per page by the build script).
- **Contact section** (`#contact`, bottom of every page): email, "View résumé" and LinkedIn.
- **Résumé:** `new-site/Swetha_Thanabalan_Resume.pdf`. The "View résumé" button opens it
  directly. To update it, replace the file and **keep the exact file name**.
- `robots.txt` points to `https://swethathanabalan.com/sitemap.xml`.
- Structured data (Person and WebSite JSON-LD) is in the `<head>` of `index.html`. Project
  pages get their own JSON-LD from the build script.

## Analytics and search

- **Google Analytics 4:** property "Swetha Thanabalan Portfolio", Measurement ID
  `G-WGZC4LZF5T` (account tys.swetha@gmail.com). The tag is in the `<head>` of
  `index.html`, so it reaches every generated page.
  - Because in-page navigation is hash-based, a small script in that tag sends a
    `page_view` on `hashchange` using the page's real path (e.g. `/project/septa/`).
    "Page changes based on browser history events" is **turned off** in GA4 enhanced
    measurement to avoid double counting. If you add a new page, add its id → path to the
    `paths` map in that script.
  - Enhanced measurement is on (scrolls, outbound clicks, file downloads), so résumé
    downloads and LinkedIn clicks are tracked.
  - The older GA4 property `G-XB86TK4EY2` belongs to swethaphotography.com. Don't use it here.
- **Google Search Console:** Domain property `swethathanabalan.com`, verified with a
  Porkbun DNS TXT record (don't delete it). Sitemap submitted on 2026-12-08.

## Critical conventions

1. **Never invent findings, metrics, product outcomes, or features** in project copy. Only
   use facts the user provides. This is a hard rule.
2. **Writing voice:** short and plain, no em dashes, no AI-writing tropes (negative
   parallelism, rule-of-three padding, "leverage/utilize/seamlessly", dramatic fragments).
   Project pages use a neutral voice (no "I" or "we"), except Key decisions, which uses "I".
   Never label anything "case study", don't mention years, and keep the tone diplomatic.
3. **Respect `prefers-reduced-motion`** in all CSS and JS animation.
4. **Brand indigo is `#4338CA`** (`--accent` / `--gold`). Colors go through the CSS
   variables, not hardcoded hex.
5. **Keep SEO/AEO intact:** each page needs its own title, description and canonical (the
   build script handles this). Update `PAGES` in the script when adding a page.
6. **Imagery is real photography** (the user's own or sourced), not illustrated or AI-rendered.

## Companion docs

The files in `docs/` (`01`–`07`) and `new-site/README.md`'s "Before going live" list were
written for the React site and the migration. Most of that list is now done. Treat them
as history, and trust this file where they disagree.

## Known open items

- `sameAs` in the Person schema is LinkedIn-only. Add other profiles (e.g. Instagram) when
  the user confirms which.
- No testimonials on the site yet (owner task).
- WanderAI, the Amazon teardown and the /deck pages were not carried into the new site
  (their old URLs redirect). Bring them back only if the user asks.
- `assets/hero-hike.mp4` and `assets/about/dance.mp4` (~6 MB each) could be compressed.
- The old React app in `src/` could be removed once the user is sure it isn't needed.
