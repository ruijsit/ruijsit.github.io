# Ruijs IT design guide

What ruijsit.nl uses, so product pages (JamHooks, PBX Manager) can share the same look. The live source is `assets/css/style.css`; if this file and the stylesheet differ, the stylesheet is right.

## In short

- **Type:** Barlow for text, Barlow Semi Condensed for headings.
- **Shape:** square corners, 2px lines, no shadows, no gradients.
- **Colour:** one large flat field in the brand colour at the top, then white and light grey.
- **Picture:** one drawing or screenshot of the real thing, not stock icons.
- **Tech:** plain HTML, CSS and JavaScript. No framework, no build step, nothing loaded from other domains.

## Fonts

| Use | Font | Weight | File |
| --- | --- | --- | --- |
| Body text | Barlow | 400 | `barlow-400.woff2` |
| Buttons, labels, navigation | Barlow | 600 | `barlow-600.woff2` |
| Headings | Barlow Semi Condensed | 700 | `barlow-semi-condensed-700.woff2` |

- Copy the whole `assets/fonts/` folder, including `OFL.txt`. The licence (SIL Open Font License) allows commercial use but must travel with the files.
- Host the files yourself. Linking to Google Fonts sends every visitor's IP address to Google.
- The files contain Latin characters only. Arrows such as → are missing and fall back to another font; use an SVG instead.

| Element | Size | Line height |
| --- | --- | --- |
| `h1` | `clamp(2.5rem, 5.4vw, 4.25rem)` | 1 |
| `h2` | `clamp(1.9rem, 3.4vw, 2.75rem)` | 1.1 |
| `h3` | `1.5rem` | 1.1 |
| Intro text under `h1` | `clamp(1.1875rem, 1.7vw, 1.375rem)` | 1.45 |
| Body | `1.125rem` (18px) | 1.55 |
| Small labels | `.9375rem` to `1rem` | |

Keep text lines under about 38em wide.

## Colours

### Shared by every site

| Name | Value | Use |
| --- | --- | --- |
| `--dark` | `#15181d` | Text, lines, footer, dark buttons |
| `--text-muted` | `#4d545d` | Secondary text on white or grey |
| `--text-on-dark-muted` | `#b4bac2` | Secondary text on `--dark` |
| `--bg` | `#ffffff` | Page and header |
| `--bg-alt` | `#ebebe8` | Every other section, fact boxes |
| Live green | `#12734a` | "Live" label, with white text |

### Per brand

| | Ruijs IT | JamHooks | PBX Manager |
| --- | --- | --- | --- |
| `--brand` (large field) | `#f7941d` | `#003033` | `#343a40` |
| `--on-brand` (text on it) | `#15181d` | `#ffffff` | `#ffffff` |
| `--on-brand-muted` | `#15181d` | `#c3d8d7` | `#ffffff` |
| `--accent` (main button) | `#15181d` | `#ff5252` | `#f7941d` |
| `--on-accent` | `#ffffff` | `#001a1c` | `#15181d` |
| `--link` (on white) | `#a65300` | `#003033` | `#a65300` |

The brand fields are in use on ruijsit.nl. The JamHooks coral comes from jamhooks.com. The button and link colours for the two products are a proposal, ruijsit.nl itself uses white buttons on those fields.

### Contrast

Normal text needs at least 4.5, large text and icons at least 3.

| Combination | Ratio | |
| --- | --- | --- |
| `#15181d` on orange | 7.8 | Good |
| White on orange | 2.3 | **Never** |
| Orange text on white | 2.3 | **Never**, use `#a65300` (5.4) |
| White on JamHooks teal | 14.3 | Good |
| `#001a1c` on coral | 5.7 | Good |
| White on coral | 3.2 | Large text only, prefer `#001a1c` |
| White on PBX Manager grey | 11.5 | Good |
| White on live green | 5.9 | Good |

## Layout

- Content is at most `1180px` wide, with `20px` space at the sides.
- Sections have `clamp(48px, 6vw, 88px)` space above and below, and alternate white and `--bg-alt`.
- Header: white, `64px` high, sticky.
- Breakpoints: `600px` (two columns), `760px` (mobile menu below this), `860px` (side-by-side blocks stack below this), `1060px` (four columns).

## Building blocks

Class names are those in `style.css`.

| Block | Class | How it looks |
| --- | --- | --- |
| Page header | `.page-hero` | Flat brand field with breadcrumb, label, `h1` and intro |
| Buttons | `.btn` + `.btn-primary` or `.btn-outline` | Square, 2px border, weight 600 |
| Label | `.tag`, `.tag-live` | Small square label in normal case |
| List of services | `.services` > `.service` | Rows with a 2px line, name left, text right |
| Product panel | `.product` | Flat colour field with label, name, text and button |
| Features | `.features` > `.feature` | Columns with a 2px line on top |
| Checklist | `.checklist` | Orange check marks without a circle |
| Facts | `.facts` | Grey box with label and value pairs |
| Questions | `.faq` | `details` elements between 2px lines |
| Closing call to action | `.cta` | `--dark` field with one filled and one outlined button |

## Avoid

These made the previous version look like a template:

- Gradients, glows and drop shadows
- Pill buttons and rounded cards
- Icons in tinted squares, and grids of identical cards
- Small capital headings above every section title
- One coloured word in a heading
- Slogans that fit any company; name the actual problem or function

## Writing

- Use "-" and never an em dash.
- Write **JamHooks** with a capital H. URLs stay lowercase.
- JamHooks is self-hosted. Don't suggest a cloud service.
- Address Dutch readers with "u".
- Dutch goes in the HTML, English in `assets/js/i18n.js`.

## Accessibility

- Visible focus: 3px outline in `--dark`, white on dark fields.
- Motion only inside `@media (prefers-reduced-motion: no-preference)`, and it stops by itself.
- Drawings that react to a click also work with the keyboard.
- No sideways scrolling from 320px wide.

## Logo

- `assets/logo/logo-dark-v1.svg` on white.
- `assets/logo/logo-white-v1.svg` on dark fields.
- Not on the orange field: part of the logo is the same orange.

## Starter for a product page

Copy `assets/fonts/` next to the page, then start from this. Change `data-brand` to `ruijsit`, `jamhooks` or `pbxmanager`.

```html
<!DOCTYPE html>
<html lang="en" data-brand="jamhooks">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Product name</title>
  <link rel="stylesheet" href="product.css">
</head>
<body>
  <header class="site-header"><div class="container"><strong>Product name</strong></div></header>
  <main>
    <section class="page-hero">
      <div class="container">
        <span class="tag tag-live">Live</span>
        <h1>What the product does</h1>
        <p class="lead">One or two sentences about who it is for and what it solves.</p>
        <div class="btn-row">
          <a class="btn btn-primary" href="#">Get started</a>
          <a class="btn btn-outline" href="#">Read the docs</a>
        </div>
      </div>
    </section>
    <section class="section">
      <div class="container">
        <h2>What you can do with it</h2>
        <div class="features">
          <div class="feature"><h3>First function</h3><p>What it does, in <a href="#">plain words</a>.</p></div>
          <div class="feature"><h3>Second function</h3><p>What it does, in plain words.</p></div>
          <div class="feature"><h3>Third function</h3><p>What it does, in plain words.</p></div>
        </div>
      </div>
    </section>
  </main>
</body>
</html>
```

```css
/* product.css */
@font-face { font-family: "Barlow"; font-weight: 400; font-display: swap; src: url("fonts/barlow-400.woff2") format("woff2"); }
@font-face { font-family: "Barlow"; font-weight: 600; font-display: swap; src: url("fonts/barlow-600.woff2") format("woff2"); }
@font-face { font-family: "Barlow Semi Condensed"; font-weight: 700; font-display: swap; src: url("fonts/barlow-semi-condensed-700.woff2") format("woff2"); }

:root {
  --dark: #15181d;
  --text-muted: #4d545d;
  --bg: #ffffff;
  --bg-alt: #ebebe8;
  --font: "Barlow", system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
  --font-head: "Barlow Semi Condensed", "Barlow", "Arial Narrow", Arial, sans-serif;
}
[data-brand="ruijsit"]    { --brand: #f7941d; --on-brand: #15181d; --on-brand-muted: #15181d; --accent: #15181d; --on-accent: #ffffff; --link: #a65300; }
[data-brand="jamhooks"]   { --brand: #003033; --on-brand: #ffffff; --on-brand-muted: #c3d8d7; --accent: #ff5252; --on-accent: #001a1c; --link: #003033; }
[data-brand="pbxmanager"] { --brand: #343a40; --on-brand: #ffffff; --on-brand-muted: #ffffff; --accent: #f7941d; --on-accent: #15181d; --link: #a65300; }

*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; font: 1.125rem/1.55 var(--font); color: var(--dark); background: var(--bg); }
h1, h2, h3 { margin: 0 0 .5em; font-family: var(--font-head); font-weight: 700; line-height: 1.1; text-wrap: balance; }
h1 { font-size: clamp(2.5rem, 5.4vw, 4.25rem); line-height: 1; }
h2 { font-size: clamp(1.9rem, 3.4vw, 2.75rem); }
h3 { font-size: 1.5rem; }
p { margin: 0 0 1em; }
a { color: var(--link); text-underline-offset: 3px; }
:focus-visible { outline: 3px solid var(--dark); outline-offset: 3px; }
.page-hero :focus-visible { outline-color: var(--on-brand); }

.container { width: 100%; max-width: 1180px; margin: 0 auto; padding: 0 20px; }
.section { padding: clamp(48px, 6vw, 88px) 0; }
.section-alt { background: var(--bg-alt); }

.site-header { position: sticky; top: 0; z-index: 50; background: var(--bg); }
.site-header .container { display: flex; align-items: center; height: 64px; }

.page-hero { padding: clamp(36px, 5vw, 72px) 0; background: var(--brand); color: var(--on-brand); }
.page-hero .lead { max-width: 34em; margin-bottom: 1.5em; color: var(--on-brand-muted); font-size: clamp(1.1875rem, 1.7vw, 1.375rem); line-height: 1.45; }

.tag { display: inline-block; margin-bottom: 14px; padding: 3px 8px; background: var(--bg-alt); color: var(--dark); font-size: .9375rem; font-weight: 600; line-height: 1.3; }
.tag-live { background: #12734a; color: #ffffff; }

.btn-row { display: flex; flex-wrap: wrap; gap: 12px; }
.btn { display: inline-flex; padding: .7em 1.15em; border: 2px solid transparent; font-weight: 600; line-height: 1.2; text-decoration: none; }
.btn-primary { background: var(--accent); color: var(--on-accent); }
.btn-primary:hover { background: #ffffff; color: var(--dark); }
.btn-outline { border-color: currentColor; color: inherit; }
.btn-outline:hover { background: var(--on-brand); color: var(--brand); }

.features { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 28px 32px; }
.feature { padding-top: 16px; border-top: 2px solid var(--dark); }
.feature h3 { margin-bottom: .3em; font-size: 1.375rem; }
```
