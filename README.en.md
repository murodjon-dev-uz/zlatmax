# zlatmax

[Russian](README.md)

| Demo | Repository | Author | Year |
|------|------------|--------|------|
| [murodjon-dev-uz.github.io/zlatmax](https://murodjon-dev-uz.github.io/zlatmax) | [github.com/murodjon-dev-uz/zlatmax](https://github.com/murodjon-dev-uz/zlatmax) | Murodjon Nuritdinov | 2023 |

## About

**zlatmax** is an educational portfolio static mockup of the **ZLATMAX** knife e-commerce site (Zlatoust brand). Three linked HTML pages share the same header, footer, and styles.

This is **not** a production store: no server logic, cart, checkout, or user accounts. Many links (About, favorites, compare, some buttons) are placeholders (`#` or empty `href`). Content and contacts come from the original training template.

## Implementation highlights

- **BEM**-style naming (`__` elements, `_` modifiers).
- Responsive layout: CSS `clamp`, media queries, **Dynamic Adapt** (`data-da`) for menu relocation.
- **Swiper** sliders on the home page, catalog, and product page.
- **noUiSlider** price range filter in the catalog.
- **Spollers** (`data-spollers`) for filters, footer, and phone dropdown.
- **Popups** (`data-popup`), e.g. callback form UI.
- Custom **select**, **rating**, quantity control, checkboxes.
- **Lazy-loaded** images (`data-src` / `data-srcset`).
- **WebP** with **JPEG** fallback via `<picture>`.
- Icon font (`fonts/icons.woff2`) and **Montserrat** (Google Fonts).
- **Tippy.js** tooltips on the home hero.

## Stack

| Layer | Technologies |
|-------|----------------|
| Markup | HTML5, `lang="ru"` |
| Styles | Minified CSS (`style.min.css`), responsive, BEM |
| Scripts | Minified JS (`app.min.js`: Swiper, noUiSlider, Tippy, etc.) |
| Fonts | Montserrat, icon font |
| Build | None — only minified assets in the repo |
| Hosting | GitHub Pages (`main` branch) |

## Repository layout

```
zlatmax/
├── index.html          # home
├── catalog.html        # catalog with filters
├── product.html        # product details
├── favicon.ico
├── css/
│   └── style.min.css
├── js/
│   └── app.min.js
├── fonts/
├── img/
├── .github/workflows/
│   └── cache.yml
├── README.md
└── README.en.md
```

Each page is a root-level HTML file so paths to `css/`, `js/`, and `img/` work locally and on GitHub Pages without extra configuration.

## Quick start

```bash
git clone https://github.com/murodjon-dev-uz/zlatmax.git
cd zlatmax
```

Serve locally:

```bash
python3 -m http.server 8080
```

Open:

- home — `http://localhost:8080/`
- catalog — `http://localhost:8080/catalog.html`
- product — `http://localhost:8080/product.html`

## Deploy

Live demo: [https://murodjon-dev-uz.github.io/zlatmax](https://murodjon-dev-uz.github.io/zlatmax) (GitHub Pages from `main`).

Entry point: `index.html`. After CSS/JS changes, bump cache-busting query strings in HTML (see below).

The workflow `.github/workflows/cache.yml` writes `cache_headers.txt` on push to `main`; default GitHub Pages **does not** apply it as HTTP headers. Use `?_v=` / `?v=` in HTML to refresh cached assets.

## Page sections

| Page | File | Main blocks |
|------|------|-------------|
| Home | `index.html` | header with mega-menu, hero slider, category cards, bestsellers, promos and new arrivals, articles |
| Catalog | `catalog.html` | breadcrumbs, filters (price, checkboxes, spollers), product grid, pagination |
| Product | `product.html` | gallery (Swiper), specs, options, price, tabs (description / reviews / delivery), related products |

## Limitations

- No backend, API, or database.
- Forms are not submitted; client-side validation only.
- Many links are stubs.
- No SCSS/JS sources in the repo (minified only).
- Lazy images may not show without JavaScript.

## Cache busting

| Asset | Query param | Example |
|-------|-------------|---------|
| CSS / JS | `?_v=` | `css/style.min.css?_v=20230127140201` |
| Favicon | `?v=` | `favicon.ico?v=1` |

Bump `?_v=` in all HTML files when changing CSS or JS. Bump `?v=` on the favicon when replacing the icon.

## License

© Murodjon Nuritdinov. All rights reserved. Do not copy or use the code without the author's permission.
