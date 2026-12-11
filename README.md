# counterproductionsonline

Website for **Counter Productions**, a countertop wholesaler, served at
[counterproductionsonline.com](https://counterproductionsonline.com).

## How it deploys

Plain HTML and CSS, no build step. Cloudflare Pages serves `site/` and
redeploys on every push to `main` (same setup as automata-woodworks.com).

**Cloudflare Pages settings:** framework preset None, build command empty,
build output directory `site`, production branch `main`. Custom domain
`counterproductionsonline.com` is added under the Pages project's Custom domains.

## Draft designs

| Path | Style |
| --- | --- |
| `site/index.html` | Chooser page linking the three options |
| `site/modern/` | A: clean, light, minimal |
| `site/industrial/` | B: dark, bold, trade/contractor focused |
| `site/showroom/` | C: warm, elegant, designer focused |

Text highlighted yellow (class `ph`) is placeholder content waiting on real
details. Once a design is picked, move its `index.html` up to `site/` and
delete the others.
