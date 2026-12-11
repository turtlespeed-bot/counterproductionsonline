# counterproductionsonline

Website for **Counter Productions**, a countertop wholesaler, served at
[counterproductionsonline.com](https://counterproductionsonline.com).

## How it deploys

Plain HTML and CSS, no build step. Cloudflare Pages serves `site/` and
redeploys on every push to `main` (same setup as automata-woodworks.com).

**Cloudflare Pages settings:** framework preset None, build command empty,
build output directory `site`, production branch `main`. Custom domain
`counterproductionsonline.com` is added under the Pages project's Custom domains.

## Design

Option A (clean, light, minimal) was picked from three drafts and is the homepage,
focused on laminate countertops (post-form and custom),
`site/index.html`. Text highlighted yellow (class `ph`) is placeholder content
waiting on real details: search for `class="ph"` to list what's still missing.
