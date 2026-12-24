<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leoherzog/femto/HEAD/.github/logo-dark.svg">
    <img alt="femto" src="https://raw.githubusercontent.com/leoherzog/femto/HEAD/.github/logo-light.svg" height="46">
  </picture>
</h1>

Semantic HTML made beautiful

Link one stylesheet and plain HTML looks clean and readable: headings, text, links, buttons, forms, tables, cards (`<article>`), accordions (`<details>`) and modals (`<dialog>`) are styled from their elements alone, with no classes needed. A few classes cover what HTML has no element for, such as `.container` and `.grid` for layout and `.secondary`, `.contrast` and `.outline` for button styles.

- Plain CSS: no Sass, and no build step to use or customize it.
- Light and dark color schemes that follow the visitor's system setting, or that you set with `data-theme`.
- Azure plus 19 other theme colors, and 3 options, each one extra file.
- Customizable through `--femto-*` custom properties.
- A color palette with utility classes, in a file of its own.
- Only CSS that is Baseline Widely Available, apart from some vendor-only rules and a few documented exceptions.

[femto.style](https://femto.style/docs) documents every element, component and setting with live examples. AI agents can read the same docs as Markdown, one file per section, listed in [llms.txt](https://femto.style/llms.txt).

## Quick start

### From a CDN

Link femto from [jsDelivr](https://www.jsdelivr.com/package/npm/@leoherzog/femto) in the `<head>` of your page:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@leoherzog/femto@3/dist/femto.min.css">
```

### Download

[Download femto](https://github.com/leoherzog/femto/archive/refs/heads/main.zip) and link `dist/femto.min.css`:

```html
<link rel="stylesheet" href="dist/femto.min.css">
```

### npm

```sh
npm install @leoherzog/femto
```

The [package](https://www.npmjs.com/package/@leoherzog/femto)'s main file is `dist/femto.min.css`, and it exports every file in `css/` and `dist/` by its path, such as `@leoherzog/femto/css/themes/jade.css`. In a CSS file that a bundler processes, import it by those paths:

```css
@import "@leoherzog/femto";
@import "@leoherzog/femto/css/themes/jade.css";
```

A bundler that rewrites CSS for older browsers can break femto's color schemes and its right-to-left mirroring. Vite 8's production build, for example, minifies CSS with Lightning CSS for browsers older than femto supports. It rewrites `light-dark()` into variables that resolve once on `:root`, so `data-theme` on an element no longer changes its colors. It also rewrites `:dir(rtl)` into a list of `:lang()` language codes, so a `dir="rtl"` page whose `lang` is not one of those languages loses what femto mirrors with `:dir()`: the icons of fields and selects, the dropdown's chevron and the direction of an indeterminate `<progress>`. Set the bundler's CSS targets to femto's [minimum versions](#browser-support), for example in `vite.config.js`:

```js
export default { build: { cssTarget: ["chrome125", "edge125", "firefox128", "safari17.5", "ios17.5"] } };
```

List `ios17.5` as well as `safari17.5`: without it, Lightning CSS drops `-webkit-text-size-adjust`, the only form iOS Safari reads. Vite does not accept a Samsung Internet target, and `chrome125` covers Samsung Internet 27, which is built on Chromium 125.

With `css.transformer: "lightningcss"`, Vite also runs Lightning CSS over each CSS file before it minifies, in development too. That step ignores `build.cssTarget` and reads `css.lightningcss.targets`, whose default is also older than femto's minimum versions, so set both. `browserslistToTargets()` takes a [browserslist](https://github.com/browserslist/browserslist) result, here femto's own list, so install `browserslist` too:

```js
import browserslist from "browserslist";
import { browserslistToTargets } from "lightningcss";

const browsers = ["Chrome >= 125", "ChromeAndroid >= 125", "Edge >= 125", "Firefox >= 128", "FirefoxAndroid >= 128", "Safari >= 17.5", "iOS >= 17.5", "Samsung >= 27"];

export default {
  css: { transformer: "lightningcss", lightningcss: { targets: browserslistToTargets(browserslist(browsers)) } },
  build: { cssTarget: ["chrome125", "edge125", "firefox128", "safari17.5", "ios17.5"] },
};
```

### Starter template

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="color-scheme" content="light dark">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@leoherzog/femto@3/dist/femto.min.css">
    <title>Hello, world!</title>
  </head>
  <body>
    <main class="container">
      <h1>Hello, world!</h1>
    </main>
  </body>
</html>
```

## Classes and attributes

Most of femto works from the elements alone. These are the classes and attributes it also reads:

| Markup | What it does |
|---|---|
| `.container`, `.container-fluid` | Centers the content at a maximum width for each breakpoint, or spans the full width |
| `.grid` | Lays its children out in equal columns from 768px, in one column below |
| `.overflow-auto` | Scrolls content that overflows it, such as a wide table |
| `.secondary`, `.contrast`, `.outline` | Button styles; `.secondary` and `.contrast` also color links |
| `role="button"` | An element that looks like a button, such as a link or a `<summary>` |
| `<table class="striped">` | Shades the odd body rows, not counting rows with the `hidden` attribute |
| `<input type="checkbox" role="switch">` | A switch |
| `aria-invalid="true"` or `"false"` on a form field | Invalid or valid border colors, an icon in most text fields, and a matching color on a `<small>` right after the field |
| `role="group"`, `role="search"` | Joins buttons, inputs and selects in one row; `search` rounds the ends |
| `<details class="dropdown">` | A dropdown: a `<summary>` and a `<ul>` that opens below it |
| `<nav aria-label="breadcrumb">` | Breadcrumbs |
| `aria-busy="true"` | A loading spinner before the content. On a button it covers the label, so the button keeps its size; the hidden label stays in the button's accessible name. A button with `data-tooltip` shows no spinner and keeps its label |
| `data-tooltip`, `data-placement` | A tooltip with that text, above the element or where `data-placement` (`top`, `bottom`, `left`, `right`) puts it. Screen readers do not read the text, so the element needs a name of its own, and a hint that matters belongs in the page's text. A switch shows none, since its `::before` is its thumb, so put the tooltip on the switch's `<label>` |
| `<dialog>` holding an `<article>` | A modal. The `.modal-is-open`, `.modal-is-opening` and `.modal-is-closing` classes, which your script sets on `<html>`, lock scrolling and run the opening and closing animations. To keep the page from shifting when `.modal-is-open` hides the scrollbar, your script can also set `--femto-scrollbar-width` on `<html>` to the scrollbar's width |
| `closedby="any"` on a `<dialog>` opened with `showModal()` | Lets a click outside the card close the modal, in Chrome and Edge 134, Firefox 141 and Safari 27.3 or later. The browser closes it without your script, so take `.modal-is-open` off `<html>` in the dialog's `close` event, or the page stays locked. With `closedby`, whatever its value, the dialog is the size of its card instead of the viewport. So size the card with `vw`, `svh` or fixed lengths, not percentages, and place the dialog, not the card: `margin-bottom: 0` on the dialog puts it at the bottom, `margin-inline-end: 0` at the end, and `max-width: none` lets the card be as wide as the viewport |
| `.close`, or `rel="prev"` on a link or button, in a modal's `<article>` | A close button: an × icon at the top right (top left in right-to-left text), in the header if there is one |
| `aria-current` (any value but `"false"`) | Shows a link, button or dropdown item as current, with its hover colors; in breadcrumbs, the current page as plain text |
| `role="link"` | An element that looks like a link |
| `disabled`, `aria-disabled="true"` | A not-allowed cursor; `aria-disabled="true"` on a `<label>` also dims it like a disabled field |
| `aria-controls` | A pointer cursor |
| `dir="rtl"` | Right-to-left text, with the form field icons, chevrons, breadcrumb separators, group and search corners, progress animation, modal close button and modal footer mirrored |

## Files

femto comes in two forms that style a page the same way: one file in `dist/`, or the modules it is built from in `css/`.

| Path | Contents |
|---|---|
| `dist/femto.min.css`, `dist/femto.css` | All of femto in one file, minified and not. Recommended. |
| `dist/femto.colors.min.css`, `dist/femto.colors.css` | The [color utilities](#color-utilities), minified and not. |
| `css/femto.css` | The entry: it `@import`s the 36 modules, in cascade order. |
| `css/femto.colors.css` | The source of the color utilities. |
| `css/tokens/`, `css/layout/`, `css/content/`, `css/forms/`, `css/components/`, `css/utilities/` | The modules. |
| `css/themes/` | The 20 [theme colors](#themes). |
| `css/options/` | The 3 [options](#options). |

Use `dist/femto.min.css` unless you need the modules. It is about 89 KB, 13 KB gzipped and 11 KB with Brotli. With `css/femto.css`, the browser finds the modules only after it has downloaded the entry, then fetches 36 files instead of one, and many small files compress worse than one. Median first contentful paint in milliseconds, with a cold cache, in Chrome and Firefox over emulated links to a local HTTPS server set up like a CDN (2026-10-28 and 29):

| Link (round trip) | HTTP/2, `css/femto.css` / one file | HTTP/3 | HTTP/1.1 |
|---|---|---|---|
| Fiber (5 ms) | 68 / 57 | 80 / 56 | 100 / 60 |
| Cable (28 ms) | 246 / 196 | 247 / 172 | 550 / 192 |
| LTE (70 ms) | 411 / 276 | 380 / 260 | 862 / 280 |
| 4G (170 ms) | 916 / 588 | 846 / 564 | 1976 / 580 |
| Slow 3G (400 ms) | 2525 / 1808 | 2258 / 1452 | 5334 / 1820 |
| 2G (800 ms) | 4622 / 3259 | 4192 / 3000 | 10135 / 3267 |

On a first visit the `@import` entry costs about 2 extra round trips on HTTP/2 and HTTP/3, and 8 to 9 on HTTP/1.1. Repeat visits, from the cache, take about 19 ms either way.

Use `css/` for a [custom module set](#custom-module-set), which can also go in a [cascade layer](#cascade-layer), or to read and edit the modules. A bundler that inlines `@import` turns `css/femto.css` into one file too.

## Themes

femto's built-in color is azure. Each of the 19 others is one file in `css/themes/`: amber, blue, cyan, fuchsia, green, grey, indigo, jade, lime, orange, pink, pumpkin, purple, red, sand, slate, violet, yellow and zinc. Load it right after femto and before your own stylesheets, and in femto's [cascade layer](#cascade-layer) if you use one:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@leoherzog/femto@3/dist/femto.min.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@leoherzog/femto@3/css/themes/jade.css">
<link rel="stylesheet" href="styles.css">
```

A theme file is one `:root, :host` rule that sets nine theme tokens. That is the same specificity as your own overrides on `:root`, so a theme loaded after your stylesheet replaces your values of the tokens it sets. Six of them it sets as a `--femto-light-*` and `--femto-dark-*` pair instead of the token, such as `--femto-light-primary` and `--femto-dark-primary` for `--femto-primary` (see [Color schemes](#color-schemes)), even where both values are the same, and it has no `light-dark()`. It does not replace your plain value of a token it sets as a pair, such as `--femto-primary: #c00`. For a color of your own, copy a theme file and change its values.

femto ships no prebuilt themed copies: there is no `dist/femto.jade.min.css`. To fetch femto and a theme in one request, join them in a jsDelivr combine URL:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/combine/npm/@leoherzog/femto@3/dist/femto.min.css,npm/@leoherzog/femto@3/css/themes/jade.css">
```

This works because neither file has an `@import` and every `url()` in them is a `data:` URI. It does not work with `css/femto.css`: jsDelivr does not rewrite relative paths in combined files, so the entry's `@import`s would not resolve.

## Options

Each file in `css/options/` changes one default:

| File | What it does |
|---|---|
| `responsive-spacings.css` | Gives the page's header, main and footer, sections and cards (`<article>`) more vertical spacing at each breakpoint, and cards more horizontal spacing, from 1.25 to 2.25 times `--femto-spacing`. |
| `fixed-typography.css` | Keeps the root font size at 100% at every width, instead of stepping it up at each breakpoint. |
| `no-transitions.css` | Turns off transitions: links, buttons, form fields and components lose their transitions, the modal opens and closes without animating, and tooltips appear without sliding in. The loading spinner and the indeterminate progress bar still animate. |

Load an option like a theme: right after femto, before your own stylesheets, and in femto's [cascade layer](#cascade-layer) if you use one. Each file's header says what it overrides.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@leoherzog/femto@3/dist/femto.min.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@leoherzog/femto@3/css/options/fixed-typography.css">
<link rel="stylesheet" href="styles.css">
```

## Color utilities

`femto.colors.css` is a separate, standalone file that works with or without femto. It holds the palette as custom properties, `--femto-color-<color>-<shade>` for the 20 theme colors in shades from 50 to 950, and two kinds of utility class: `.femto-color-*` sets the text color, and `.femto-background-*` sets the background color with white or black text. On 31 shades, such as azure-450, the text is white with a contrast below 4.5:1. Each color also has an unshaded name for one of its shades, such as `--femto-color-jade` (jade-550) with `.femto-color-jade` and `.femto-background-jade`, and `--femto-color-light` and `--femto-color-dark` are the white and black text colors the background classes use.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@leoherzog/femto@3/dist/femto.colors.min.css">

<p class="femto-color-jade-600">Jade text</p>
<p class="femto-background-pumpkin-300">Text on a pumpkin background</p>
```

Use `dist/femto.colors.min.css` (about 78 KB, 7 KB gzipped and under 5 KB with Brotli), `dist/femto.colors.css`, or the source, `css/femto.colors.css`.

## Color schemes

femto has a light and a dark scheme. By default it follows the visitor's system setting (`prefers-color-scheme`) on screen, and prints in the light scheme. To choose a scheme, set `data-theme="light"` or `data-theme="dark"` on `<html>` for the whole page, or on one element for a part of it.

```html
<article data-theme="dark">
  <h2>A dark card</h2>
  <p>This card and the text in it use the dark scheme, whatever the rest of the page uses.</p>
</article>
```

On an element, `data-theme` switches the colors femto sets on it and inside it, such as a card's background and the colors of headings, paragraphs, links, buttons and form fields. It does not change the text color the element inherits, which text directly inside it keeps, and it adds no background to an element femto gives none, such as a `<section>` or a `<div>`. Where you need them, set `color: var(--femto-color)` on the element, and `background-color: var(--femto-background-color)` if femto gives it no background.

Every color token is declared once, on `:root` and `:host`. A token that femto or a theme gives a light and a dark value takes them from a pair of tokens of its own, as in `--femto-primary: light-dark(var(--femto-light-primary), var(--femto-dark-primary))`. Other color tokens have no pair: those with one value, such as `--femto-primary-background`, and those set from another token, such as `--femto-primary-hover-underline: var(--femto-primary-hover)`, which follow that token in each scheme. `--femto-box-shadow` uses `light-dark()` in each of its layers. `data-theme` sets `color-scheme`, which picks between the two values, plus the few values `light-dark()` cannot carry (see below). So:

- An element that carries `data-theme` itself, such as a button, heading or form field, keeps its own colors in that scheme.
- Your own color overrides on `:root`, loaded after femto, apply inside every `data-theme` element. Set a token's pair, such as `--femto-light-primary` and `--femto-dark-primary`, to give each scheme its own value, or one of the two to change one scheme. A plain value of the token itself, such as `--femto-primary: #c00`, applies in both schemes, in place of its pair.
- `data-theme="dark"` on a web component's host makes its shadow root dark when the component loads femto there.

femto combines each pair into its token on `:root` and `:host`, so a `--femto-light-*` or `--femto-dark-*` token set on another element has no effect on femto's colors. To change a color in one part of a page, set the token itself on that element, such as `--femto-primary` on a card. An override written with `light-dark()`, such as `--femto-primary: light-dark(#c00, #f66)`, also works, except in browsers without `light-dark()`, where it fails (see [Browser support](#browser-support)).

A `color-scheme` that your own CSS sets on an element also switches femto's colors in that subtree, as it switches the browser's own colors. `data-theme` is still the way to theme an element: it also switches the form validation icons, which `light-dark()` cannot carry.

In forced colors mode, such as a Windows contrast theme, the browser replaces femto's colors with the system's. femto then draws focus as a `Highlight` outline, and the state of checkboxes, radios and switches and the tracks of `<progress>` and range sliders in system colors.

## Custom module set

To load only some modules, save a copy of `css/femto.css` in the same folder, since its `@import` paths are relative to it, and delete the lines you do not need:

```css
/* css/site.css: a copy of css/femto.css with the modules this site does not use deleted */
@import "tokens/base.css";
@import "tokens/breakpoints.css";
@import "layout/elements.css";
@import "tokens/schemes.css";
/* ...the other lines you keep, in the same order... */
@import "utilities/reduce-motion.css";
```

Keep the lines in their order, which is the cascade order, and keep the first four: `tokens/base.css`, `tokens/breakpoints.css`, `layout/elements.css` and `tokens/schemes.css`. They hold the tokens and per-element settings the other modules read; without `layout/elements.css`, for example, headings lose their sizes and weights, and search fields their rounded ends. The copy loads module by module, like `css/femto.css`; a bundler that inlines `@import` turns it into one file. If you install femto from npm, write the same list in your own CSS with package paths, such as `@import "@leoherzog/femto/css/tokens/base.css";`, instead of copying the file. If you also load `no-transitions.css`, copy it too and delete its rules for the modules you left out.

## Cascade layer

femto is not in a cascade layer. To put it in one, import it with `layer()`, and import your theme and option files into the same layer:

```css
/* Paths relative to femto's css/ folder */
@import url(femto.css) layer(femto);
@import url(themes/jade.css) layer(femto);
@import url(options/no-transitions.css) layer(femto);

/* Your own rules follow, unlayered */
```

From npm, use package paths instead, such as `@import "@leoherzog/femto/css/femto.css" layer(femto);`. Your unlayered rules then override femto's, whatever their specificity, except femto's few `!important` declarations. Theme and option files belong in femto's layer: left unlayered, they would compete with your unlayered rules by specificity instead of always losing to them, and would override any rules you put in layers of your own. `dist/femto.min.css` can be imported into a layer the same way.

## Shadow roots

femto declares its tokens on `:host` as well as `:root`, so it also styles the inside of a shadow root that loads it, and the host's `data-theme` picks the scheme there. A `<link rel="stylesheet">` inside the shadow root works with any femto file.

A constructable stylesheet (`adoptedStyleSheets`) needs the text of `dist/femto.css` or `dist/femto.min.css`. `CSSStyleSheet.replace()` and `replaceSync()` drop `@import` rules, so a sheet made from `css/femto.css`'s text would have no rules at all.

```js
// In a module script. One sheet can be adopted by every shadow root that needs femto.
const sheet = new CSSStyleSheet();
sheet.replaceSync(await (await fetch("dist/femto.min.css")).text());
document.querySelector("my-widget").shadowRoot.adoptedStyleSheets = [sheet];
```

## Browser support

femto targets Baseline Widely Available as of 2026-11-17, the day the last feature it relies on, `round()`, became Widely Available:

| Browser | Minimum version |
|---|---|
| Chrome and Edge | 125 |
| Firefox | 128 |
| Safari, macOS and iOS | 17.5 |
| Samsung Internet | 27 |

Each minimum version is at or above what Baseline Widely Available maps to on that date, Safari 17.5 being the first Safari with `light-dark()`. A few features femto uses are missing or partial in some of them, and each is either covered by a vendor-prefixed form or ignored harmlessly. Safari 17.5 reads `backdrop-filter` and `user-select` only with their `-webkit-` prefix, and iOS Safari reads `text-size-adjust` only that way. Browsers that lack `resize`, `::selection`, the `ui-monospace` font, `forced-color-adjust`, `overscroll-behavior` or some `cursor` keywords ignore them, and `accent-color`, partial in some, has no visible effect on femto's own controls. femto also has vendor-only rules, such as `-webkit-tap-highlight-color` and the `::-webkit-` and `::-moz-` form control pseudo-elements, which other browsers ignore. One feature becomes Widely Available after that date: the tooltip's `content: attr(data-tooltip) / ""`, whose empty alternative text keeps the tooltip out of its element's accessible name, became Baseline on 2024-07-09 and is Widely Available on 2027-01-09. Every minimum version above supports it, and browsers that do not, such as Firefox before 128 and Safari before 17.4, read the plain `content: attr(data-tooltip)` before it, so they show the tooltip and count its text in the name. The parity tests run in recent Chrome, Firefox and Safari, not in these versions.

`npm run lint` runs the `use-baseline` rule of @eslint/css over every file in `css/`, with the Baseline data of web-features 3.42.0 from October 2026. It checks property names, at-rule names, `@media` features, pseudo-classes and pseudo-elements, and the keywords, functions and units of ordinary declarations. It does not check custom property values, which is where `light-dark()` and the font stacks live, values nested inside other functions, the alternative text of `content`, vendor-prefixed names or browser versions. Its exceptions are listed and explained in `eslint.config.mjs`.

Browsers without `light-dark()`, which means Chrome and Edge before 123, Firefox before 120, Safari before 17.5 and Samsung Internet before 27, get femto's light scheme only. They ignore a dark system setting and `data-theme="dark"`, on the page, an element or a shadow host, and the browser's own controls stay light unless your own CSS sets `color-scheme: dark`, which femto's colors do not follow there. Themes, plain overrides and `--femto-light-*` overrides apply in them, but an override of your own written with `light-dark()` fails where it is used. These browsers are below femto's minimum versions and are not tested. Tools that rewrite `light-dark()` for them cause a narrower break in supported browsers: `data-theme` on an element stops changing its colors; see [npm](#npm).

## Contributing

Edit the files in `css/`, and never edit `dist/` by hand. Then install the pinned dev tools, check and build:

```sh
npm ci
npm run lint
npm run build
```

`npm run build` runs `build.mjs`, which uses esbuild to inline `css/femto.css` and `css/femto.colors.css` into `dist/`, plain and minified; it only inlines and minifies. Commit `dist/` with your change. The Build workflow (`.github/workflows/build.yml`) lints `css/` and rebuilds `dist/` on every push and pull request. On `dev` it commits `dist/` when the build changed it, so if you forget, pull before your next push; anywhere else, a stale `dist/` fails the check. The parity tests are described in [tests/README.md](tests/README.md).

Read [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) before you open an issue or a pull request.

## Migrating from Pico

femto 3.0 is derived from Pico CSS 2.1.1, copyright 2019-2024 Pico, under the MIT License (see [LICENSE.md](LICENSE.md)). It keeps every element and feature of Pico's default build, its 20 theme colors, its options and its color utilities, rewritten as plain CSS with femto names.

### New file names and URLs

| Pico 2.1.1 | femto 3.0 |
|---|---|
| npm `@picocss/pico` | npm `@leoherzog/femto` |
| Composer `picocss/pico` | None; use npm, a CDN or the [download](#download) |
| `css/pico.min.css`, `css/pico.css` | `dist/femto.min.css`, `dist/femto.css` |
| `css/pico.colors.min.css`, `css/pico.colors.css` | `dist/femto.colors.min.css`, `dist/femto.colors.css` |
| `css/pico.<color>.min.css` | `dist/femto.min.css`, then `css/themes/<color>.css` |
| The classless and fluid classless builds, with or without a color | `dist/femto.min.css`, plus a theme file for a color; see [Dropped builds](#dropped-builds) |
| The conditional builds | None; see [Dropped builds](#dropped-builds) |

The one-file builds moved from `css/` to `dist/`, and `css/femto.css` is now the `@import` entry. On jsDelivr, `https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css` becomes `https://cdn.jsdelivr.net/npm/@leoherzog/femto@3/dist/femto.min.css`.

A themed build such as `pico.jade.min.css` becomes femto plus `css/themes/jade.css`: one combine URL (see [Themes](#themes)), or two `<link>` tags.

```html
<!-- One request -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/combine/npm/@leoherzog/femto@3/dist/femto.min.css,npm/@leoherzog/femto@3/css/themes/jade.css">

<!-- Or two -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@leoherzog/femto@3/dist/femto.min.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@leoherzog/femto@3/css/themes/jade.css">
```

### Find and replace

Replace `pico` with `femto` in class names and custom properties, in your HTML, CSS and scripts. The one exception is the conditional builds' `.pico` class, which you remove (see [Dropped builds](#dropped-builds)). femto has no `--pico-*` aliases, so every name needs the change:

- Custom properties: `--pico-primary` becomes `--femto-primary`, and every other `--pico-` name likewise.
- Color utility classes: `.pico-color-jade-500` becomes `.femto-color-jade-500`, and `.pico-background-*` becomes `.femto-background-*`.

Change file paths, URLs and package names by the table above, not by find and replace: the one-file builds moved to `dist/`, and the packages have new names. Data attributes keep their names: `data-theme`, `data-tooltip` and `data-placement`. `data-tooltip` no longer names its element, though: see [Tooltips and accessible names](#tooltips-and-accessible-names).

### Tooltips and accessible names

This is a breaking change. A tooltip's text is no longer part of its element's accessible name: the bubble's `content` is `attr(data-tooltip) / ""`, whose empty alternative text keeps it out. In Pico 2.1.1 the text counted, so an element with no other name, such as an icon-only button, was named by its tooltip. With femto such an element has no name, which fails WCAG 4.1.2. Give it `aria-label` or text of its own:

```html
<button data-tooltip="Delete" aria-label="Delete">...</button>
```

Screen readers no longer read a tooltip's text on any element, so a hint that matters belongs in the page's text. In return, an element whose label matches its tooltip is no longer announced twice.

### Dropped builds

- The conditional builds (`pico.conditional*.css`) are gone, with their `$parent-selector` setting. They styled what is inside `.pico` and kept some rules for the whole page, such as the root element's colors and typography, `box-sizing` and `background-repeat` on every element, the body's width and margin, `main`'s display, `data-theme`'s color scheme and tokens, `.container`, `.container-fluid` and `.grid`, and the `.modal-is-open`, `.modal-is-opening` and `.modal-is-closing` classes. femto styles the whole page, or a shadow root that loads it. Remove the `.pico` class from your markup, and from your own selectors too, where `.pico button.secondary` becomes `button.secondary`, or the rule stops matching.
- The classless builds (`pico.classless*.css` and `pico.fluid.classless*.css`) are gone. Load femto and put a container class on the header, main and footer that are direct children of `<body>`, the only ones those builds made containers: `.container` for centered widths, or `.container-fluid` for the full width. The classless conditional builds (`pico.classless.conditional*.css` and `pico.fluid.classless.conditional*.css`) were scoped to `.pico` too: remove the class as for the conditional builds, and give the three a container class only if `.pico` was on `<html>`, the only place where they were containers.

```html
<body>
  <header class="container">...</header>
  <main class="container">...</main>
  <footer class="container">...</footer>
</body>
```

### Sass settings

femto has no Sass. Each Pico 2.1.1 setting is now a file, a custom property, or gone:

| Pico 2.1.1 | femto 3.0 |
|---|---|
| `$theme-color` | `css/themes/<color>.css`, after femto. Azure is built in. |
| `$enable-responsive-spacings: true` | `css/options/responsive-spacings.css` |
| `$enable-responsive-typography: false` | `css/options/fixed-typography.css` |
| `$enable-transitions: false` | `css/options/no-transitions.css` |
| `$modules` | A [custom module set](#custom-module-set) |
| `$breakpoints` | Fixed at 576, 768, 1024, 1280 and 1536px |
| `$css-var-prefix` | Gone: always `--femto-` |
| `$semantic-root-element` | Gone: always `body` |
| `$enable-semantic-container`, `$enable-viewport` | Gone with the classless builds. Where `$enable-semantic-container` was true, give the header, main and footer that are direct children of `<body>` (or your `$semantic-root-element`) the class `.container`, or `.container-fluid` where `$enable-viewport` was false. With its default, false, there were no such containers, so add no class |
| `$enable-classes` | Gone: classes are always on |
| `$enable-important` | Gone: femto keeps the default build's `!important` declarations |
| `$parent-selector` | Gone with the conditional builds |
| `pico.colors` settings | Gone: `femto.colors.css` is a static file |

Any other change is a custom property override on `:root`, after femto, such as `:root { --femto-border-radius: 0; }`. Sass palette variables such as `$azure-550` are custom properties in `femto.colors.css`, such as `var(--femto-color-azure-550)`.

If your project still builds with Sass, `@use "pkg:@leoherzog/femto";` includes `dist/femto.min.css`. Do not `@use` `css/femto.css`: Sass leaves its `@import`s as they are, and they would not resolve from your output file.

### Color scheme changes

Color tokens are now declared once, and `data-theme` sets the scheme instead of redeclaring the color tokens (see [Color schemes](#color-schemes)). That changes six things:

- `data-theme` on a button, heading or form field keeps that element's own colors in the chosen scheme. In Pico 2.1.1 such an element took the page's background and text colors: on a dark page, `<button data-theme="light">` was a white box that turned blue on hover.
- `data-theme="dark"` on a web component's host makes its shadow root dark when the component loads femto there. When only the shadow root loaded Pico 2.1.1, it gave that shadow root no color tokens.
- Custom color overrides work on plain `:root` and reach inside `data-theme` elements. Pico 2.1.1 ignored them in the light and automatic dark schemes, where its scheme selectors outranked `:root`, and inside every nested `data-theme` element, which redeclared the tokens. Likewise, your own rules that set `--femto-form-element-focus-color` on a checkbox or radio now take effect from specificity (0,1,1); Pico 2.1.1's scheme selectors outranked them below (0,2,1) or (0,3,1). To give a token a value per scheme, set its new `--femto-light-*` and `--femto-dark-*` pair on `:root`, such as `--femto-light-primary` and `--femto-dark-primary`. Only a token that femto or a theme gives a light and a dark value has a pair. For any other, such as `--femto-primary-background`, a pair name does nothing: set the token itself, with `light-dark()` for a value per scheme.
- A rule of your own that redeclares color tokens for one scheme, under `[data-theme=light]`, `:root:not([data-theme=dark])` or `@media (prefers-color-scheme: dark)`, still applies once renamed, and its values now also reach every `data-theme` element inside, of either scheme. Move each value to its token's pair on `:root` instead, or to `light-dark()` on a token without one. A `:root:not([data-theme=dark])` rule also applied in automatic dark mode: to keep that, give the dark side its value too.
- A `color-scheme` set on an element without `data-theme` now switches femto's colors in that subtree. `data-theme` remains the way to theme an element.
- A script that reads a color token with `getPropertyValue()` gets `light-dark(...)` text for a token declared with `light-dark()` or set from one with `var()`, such as `--femto-primary` and `--femto-primary-hover-underline`, where Pico 2.1.1 gave a color. To get the color in effect, set the token on a property, such as `color: var(--femto-primary)`, and read that property's computed value.

### Supported browsers

Pico 2.1.1 supported every browser in browserslist's `defaults`, with prefixes added by autoprefixer. femto 3.0 supports Chrome and Edge 125, Firefox 128, Safari 17.5 and Samsung Internet 27 (see [Browser support](#browser-support)), and drops the `-ms-` rules, `::-webkit-input-placeholder` and `::-moz-list-bullet`. Browsers without `light-dark()` get only femto's light scheme and are not tested, so stay on Pico 2.1.1 if you need full support in them.

### Other changes

- Firefox shows its keyboard focus ring again on elements that set no outline of their own, such as `video` and tooltips with `tabindex`: femto drops 2.1.1's `:-moz-focusring { outline: none }`. It also draws the focus and `aria-invalid` rings on a field the user has left invalid, as Chrome and Safari already did, because femto drops `:-moz-ui-invalid { box-shadow: none }`.
- Some rendering bugs of 2.1.1 are fixed, such as an indeterminate `<progress>` that looked complete in Firefox with reduced motion. The changelog lists them, most under Fixed in its [3.0.0-alpha.1 entry](CHANGELOG.md#300-alpha1-2026-11-13), which has the other differences from 2.1.1 under Changed, Added and Removed. Later entries add more.
- In `role="group"` and `role="search"`, a focused button has its own focus ring, where Pico 2.1.1 drew one around the whole group. Inside a `data-theme` element, that ring and the one a focused field draws around its group follow the element's scheme.
- With `no-transitions.css`, `--femto-transition` is `0s` (2.1.1 kept `0.2s ease-in-out`), so your own rules that read it stop animating too, and the ring around a group whose field has focus no longer fades.
- One other new token: `--femto-grid-template-columns`, which `.grid` reads.
- The accordion and dropdown chevrons and the loading spinner are CSS masks. On filled buttons they take the button's text color. Your own rules that set `background-image` on them no longer replace the icon, and a `filter` written to recolor Pico's image still applies on top of the new color, so remove both and set `mask` and `background-color` instead. `--femto-icon-chevron: none` or `--femto-icon-loading: none` no longer hides the icon: with no mask, its box is painted as a filled square. Hide it with `display: none` on the pseudo-element instead, in a rule after femto: `details summary::after` for an accordion's chevron, `details.dropdown > summary::after` for a dropdown's, and `[aria-busy=true]:not(input, select, textarea, html, form)::before` for the spinner, since the shorter `[aria-busy=true]::before` loses to femto's rule. A busy button hides its label under the spinner, so where you hide the spinner, show the label again with `:is(button, [role=button])[aria-busy=true] { -webkit-text-fill-color: currentcolor; }` and, for its child elements, `:is(button, [role=button])[aria-busy=true] > * { opacity: 1; }`. A `text-shadow`, and in Firefox an underline, that your rules give a button stays visible under the spinner, so leave it off busy ones.
- If you used a classless build, classes such as `.grid`, `.secondary`, `.dropdown` and `.striped` that it ignored are now styled.

Every difference from Pico 2.1.1 that the parity tests found is registered, with its reason, in [tests/divergences/](tests/divergences/), and [CHANGELOG.md](CHANGELOG.md) lists the changes in each release.

## License

femto is released under the MIT License. See [LICENSE.md](LICENSE.md).
