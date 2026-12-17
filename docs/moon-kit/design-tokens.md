---
sidebar_position: 3
---

# Design Tokens

Design tokens are the brand values of a theme: colours, radii and shadows. The kit styles only use tokens, so a theme changes its whole look by setting them.

Tokens are SCSS variables with `!default` values, defined in `local/moon/scss/kit/_tokens.scss`. The main ones are also exported as CSS custom properties `--moon-*`. A theme sets them in its `scss/_tokens.scss`, which `\local_moon\library\helper\scss::get_main_scss($theme, $tokens)` reads before Bootstrap, Moon and the kit.

```scss
// theme/acme/scss/_tokens.scss
$moon-brand: #0d6efd;
$moon-accent: #9ec5fe;
$moon-heading: #111827;
$moon-radius: 10px;
```

Any token a theme does not set keeps its default. Most defaults are derived from `$moon-brand` (Bootstrap's `$primary`), so a theme that only sets its brand colour already gets matching shades.

:::note
Theme colour settings from the Moon layout builder are compiled with their **light** values. Dark mode is applied at runtime with CSS variables (`[data-bs-theme="dark"]`), using the `$moon-dark-*` tokens.
:::

## Base tokens

| Token | Use |
|---|---|
| `$moon-brand` | Main action colour |
| `$moon-brand-hover` | Hover of the brand colour |
| `$moon-brand-strong` | Strong brand surfaces (dark buttons, footer) |
| `$moon-brand-soft` | Soft brand background (hover rows, badges) |
| `$moon-brand-text` | Brand colour for text on light backgrounds |
| `$moon-accent` | Accent on dark surfaces, accent words |
| `$moon-heading` | Headings |
| `$moon-ink` | Body text |
| `$moon-muted` | Secondary text |
| `$moon-surface` | Cards, menus |
| `$moon-surface-alt` | Alternate background |
| `$moon-surface-hover` | Hovered rows and bars |
| `$moon-border` | Default border |
| `$moon-border-strong` | Stronger border (tables, inputs on tinted backgrounds) |
| `$moon-success` | Success colour ("Free" price) |
| `$moon-radius`, `$moon-radius-sm` | Radii |
| `$moon-shadow` | Card shadow |

## Dark mode tokens

| Token | Use |
|---|---|
| `$moon-dark-bg`, `$moon-dark-alt` | Page and alternate backgrounds |
| `$moon-dark-card`, `$moon-dark-card-hover` | Cards |
| `$moon-dark-footer` | Footer |
| `$moon-dark-border`, `$moon-dark-ink`, `$moon-dark-muted`, `$moon-dark-shadow` | Borders, text and shadow |
| `$moon-dark-accent`, `-accent-strong`, `-accent-soft`, `-accent-alt` | Accents, links and active text |
| `$moon-dark-indicator` | Active tab underline, borders |
| `$moon-dark-success` | Success colour |
| `$moon-dark-notice-ink` | Text of "not published" notes |

## Detail tokens

| Token | Use | Default |
|---|---|---|
| `$moon-shadow-ink` | Colour of soft card shadows | `$moon-heading` |
| `$moon-overlay` | Dark overlay behind icon buttons on pictures | `#1e1e22` |
| `$moon-danger`, `$moon-danger-strong` | Delete buttons | `#d63939` |
| `$moon-navy` | Hover / focus of dark buttons | `$moon-brand-strong` |
| `$moon-brand-deep`, `$moon-brand-deep-hover` | Dark buttons, active pagination | darker `$moon-brand` |
| `$moon-heading-alt` | Card titles | `$moon-heading` |
| `$moon-text-soft` | Excerpts | `$moon-muted` |
| `$moon-line-soft` | Pagination borders | `$moon-border` |
| `$moon-chip-border` | Date chips | `$moon-border-strong` |
| `$moon-media-bg` | Placeholder behind pictures | `$moon-surface-alt` |
| `$moon-map-bg` | Placeholder behind maps | `$moon-surface-alt` |
| `$moon-placeholder` | Form placeholders | `$moon-muted` |
| `$moon-rating` | Rating stars | `#f7a541` |
| `$moon-notice-border`, `$moon-notice-bg`, `$moon-notice-ink` | "Not published" notes | amber |

## Component tokens

Components have their own variables, which default to the tokens above. Set them only when a component needs a different value.

| Component | Tokens |
|---|---|
| Course card | `$moon-course-card-*`, `$moon-catbar-bg`, `$moon-catcount-bg` |
| User menu | `$moon-usermenu-active-bg` |
| Mobile menu | `$moon-drawer-divider`, `$moon-drawer-dark-color` |
| Events, blog entry | `$moon-event-ink`, `$moon-event-muted`, `$moon-event-line` |
| Contact widgets | `$moon-contact-ink`, `$moon-contact-muted`, `$moon-contact-line` |
| Statistics, team, pricing | `$moon-block-ink`, `-navy`, `-muted`, `-line`, `-soft`; `$moon-member-shadow-ink`; `$moon-plan-popular-border`; `$moon-team-gradient-mid`, `-end`; `$moon-dark-team-gradient-start`, `-mid`, `-end`; `$moon-deco-lilac`, `-yellow`, `-mint` |

## Moon FX tokens

The gradient colours of the Moon FX widgets (`$moon-fx-1`, `$moon-fx-2`, `$moon-fx-3`, `$moon-fx-night`, `$moon-fx-radius`) are listed on the [Moon FX Effects](fx-effects#colours) page.
