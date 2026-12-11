# counterproductionsonline

Website for **Counter Productions**, a countertop wholesaler, served at
[counterproductionsonline.com](https://counterproductionsonline.com).

## How it deploys

Everything in `site/` is published by GitHub Pages
(`.github/workflows/pages.yml`) on every push to `main`. `site/CNAME` sets the
custom domain.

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
