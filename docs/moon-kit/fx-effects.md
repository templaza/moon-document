---
sidebar_position: 8
---

# Moon FX Effects

Moon FX is the set of effect widgets added in local_moon 2026121700, with the section classes and colour tokens that go with them:

| Widget | Effect |
|---|---|
| [Hero – Aurora](../Widgets/hero-aurora) | Moving aurora, typed words, course search, tilting course card, floating chips |
| [Section heading](../Widgets/section-heading) | Gradient phrase, fade up on scroll |
| [Feature cards](../Widgets/feature-cards) | Spotlight and border glow under the pointer, lift on hover |
| [Process steps](../Widgets/process-steps) | Line that fills while scrolling |
| [Testimonial wall](../Widgets/testimonial-wall) | Endless rows in opposite directions |
| [FAQ](../Widgets/faq) | Smooth open and close, works without JavaScript |
| [Call to action – Glow](../Widgets/cta-glow) | Turning gradient border, glowing orbs |

Theme Moon's default front page is built with these widgets.

## How the effects run

The first Moon FX widget on a page adds one small script (`\local_moon\library\effects`). It only reads data attributes, so you can use them in your own HTML too (for example in a **Raw HTML** widget):

| Attribute | Effect |
|---|---|
| `data-fx-reveal` | Fades the element up when it comes into view. `style="--fx-delay: 200ms"` delays it |
| `data-fx-count="12k+"` | The number counts up from 0 when it comes into view |
| `data-fx-words='["design","coding"]'` | Types the words one after another (the text goes in a child `.moon-fx-words__text`) |
| `data-fx-spot` | Writes the pointer position to `--fx-x` / `--fx-y` (on children with `data-fx-spot-item`, if any) |
| `data-fx-tilt="8"` | Tilts the element up to 8 degrees towards the pointer |
| `data-fx-progress` | `--fx-progress` goes from 0 to 1 while the element scrolls through the screen |

The script adds the class `moon-fx` to `<html>`; the styles only hide or move elements under that class. Without JavaScript, or when the visitor prefers reduced motion, the script does nothing and everything is shown without motion. Spotlight and tilt only run with a mouse or pen.

When the [motion engine](motion) is not on the page, the script also counts up the [Statistics band](../Widgets/statistics-band) values and fades in the [Featured courses](../Widgets/featured-courses) cards.

## Section classes

Add these to **Custom Class** of a section in the Layout Builder:

| Class | Effect |
|---|---|
| `moon-fx-section` | Landing page spacing (72–120 px above and below) |
| `moon-fx-section--tight` | Smaller spacing (40–64 px) |
| `moon-fx-section--flush` | No spacing, for the hero |
| `moon-fx-section--alt` | Alternate background (`--moon-surface-alt`) |
| `moon-fx-section--glow` | Alternate background with soft brand glows in the corners |
| `moon-fx-section--fade-top` | Pulls the section up over the bottom of the section above |
| `moon-fx-stats-card` | Shows a Statistics band inside the section as a floating card |

In dark mode, `moon-fx-section` sections use the dark background of the Moon Kit and `--alt` / `--glow` the alternate dark background.

## Colours

The gradients use three tokens, which a theme can set in its `scss/_tokens.scss` like the other [design tokens](design-tokens):

| Token | Default | Use |
|---|---|---|
| `$moon-fx-1` | `$moon-brand` | First gradient colour |
| `$moon-fx-2` | `#a855f7` | Second gradient colour |
| `$moon-fx-3` | `#ec4899` | Third gradient colour |
| `$moon-fx-night` | `#0b0a1f` | Background of the dark hero, the wide bento card and the call to action |
| `$moon-fx-radius` | `24px` | Radius of cards |

They are also available as CSS custom properties: `--moon-fx-1`, `--moon-fx-2`, `--moon-fx-3`, `--moon-fx-night` and `--moon-fx-gradient`.

## Writing your own widget

The class `moon-<widget name>` is used by the Layout Builder on the wrapper of every widget (see [Create a Widget](../developer-guide/create-a-widget)), so a widget's own HTML must not use it as a root class. That is why the heading widget is called `section_heading` and its HTML uses `moon-fx-heading`.
