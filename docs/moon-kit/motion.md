---
sidebar_position: 7
---

# Motion

The motion engine adds scroll and page-load effects to Moon pages: elements fading up one after another, numbers counting up, floating decorations and accent words with a curved stroke. A theme configures it per page, usually in a `page_init` function. The styles are in `scss/kit/_motion.scss`.

All effects except the accent words are skipped when the visitor prefers reduced motion or the browser has no `IntersectionObserver`.

```php
\local_moon\library\motion::init($page, [
    // Highlight a phrase of a heading and draw a curved stroke under one of its words.
    'accents' => [['#hero .heading', 'skills', 'skills']],
    // Elements that fade up one after another as they come into view:
    // [selector, delay step in ms, items per row (0 = no wrap), switch off the Moon wrapper animation].
    'groups' => [['.moon-course-card', 100, 3, true]],
    // Headings without their own Moon animation fade up too.
    'headings' => ['selector' => '#page-content .moon-heading', 'exclude' => '#hero'],
    // Items of a container appear one after another on page load.
    'sequence' => ['container' => '#hero .col-lg-8', 'items' => 'h1, .moon-button', 'start' => 150, 'step' => 120],
    // Elements whose text starts with a number count up.
    'counters' => ['selector' => '.moon-section span', 'pattern' => '^\s*\d+\+\s'],
    // Decoration images float gently; images matching 'spin' turn, 'twinkle' twinkle.
    'decorations' => ['selector' => '.moon-image img', 'pattern' => 'shape-', 'spin' => 'Sun\.png$', 'twinkle' => 'star\.png$'],
    // Other floating elements: [selector, animation delay step in seconds].
    'floats' => [['.my-shape', -2]],
    // How much of a curved stroke must be visible before it draws (0–1).
    'swooshthreshold' => .6,
]);
```

| Key | Effect |
|---|---|
| `accents` | Wraps the phrase in `.moon-accent` (accent colour) and draws a curved stroke (`.moon-swoosh`) under the given word |
| `groups` | Adds `.moon-reveal` with a staggered delay; `items per row` restarts the delay on each row |
| `headings` | Headings fade up when they come into view |
| `sequence` | Items of the container fade up in order on page load (`.moon-seq`) |
| `counters` | Matching elements get `data-moon-count` and count up from 0 |
| `decorations` | Floating (`.moon-float`), spinning (`.moon-spin`) or twinkling (`.moon-twinkle`) decoration images |
| `floats` | Extra floating elements |
| `swooshthreshold` | Visibility ratio before the curved stroke draws |

Any element with `data-moon-count="30+"` counts up on a page that calls `motion::init()`. The [Statistics band](../Widgets/statistics-band) widget uses this for its values.
