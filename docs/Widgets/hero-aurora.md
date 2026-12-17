---
sidebar_position: 39
---

# Hero – Aurora Widget

The **Hero – Aurora** widget is a full-width hero for the top of a landing page: a moving aurora background, a heading whose middle words are typed one after another, a course search box, buttons, a trust line and, on the right, a course card mock-up with floating chips.

![Hero – Aurora widget](img/fx-hero-aurora.png)

Put it in a section with **Layout Type: Without container** and the custom class `moon-fx-section--flush`, so the background reaches the edges of the screen (the widget adds its own container).

## Content

![Hero – Aurora settings: General tab](img/fx-hero-aurora-settings.png)

| Option | Description |
|---|---|
| **Background** | **Night aurora** (dark, default), **Brand gradient** or **Light** |
| **Small label above the heading** | Text of the pill above the heading, with a pulsing dot |
| **Title before the typed words** | e.g. `Learn` |
| **Typed words** | One word or phrase per line, e.g. `new skills`, `design`, `coding`. With two or more lines they are typed and deleted one after another, in a moving gradient |
| **Title after the typed words** | e.g. `at your own pace` |
| **Text** | Lead text under the heading |

## Course search

| Option | Description |
|---|---|
| **Show the course search** | Shows a search box that opens Moodle's course search (`/course/search.php`) |
| **Search placeholder** | Placeholder of the box |
| **Search button** | Text of the button |

## Buttons

| Option | Description |
|---|---|
| **Main button text / link** | Gradient button with an arrow |
| **Second button text / link** | Glass button. A link such as `#how-it-works` scrolls to the section with that custom ID |

Links can be site-relative (`/course/index.php`): the site address is added for you.

## Trust line

| Option | Description |
|---|---|
| **Avatar initials** | Up to 5 initials separated by commas, shown as overlapping coloured circles |
| **Rating** | e.g. `4.9`, shown with five stars |
| **Trust text** | e.g. `Loved by 12,000+ learners` |

## Visual

| Option | Description |
|---|---|
| **Visual** | **Course card mock-up**, **Picture** or **None (centred text)** |
| **Image / Picture description** | Picture and alternative text, for **Picture** |
| **Card tag, Card title, Card details** | Texts of the mock-up card |
| **Progress / Progress label** | Progress bar of the card; it fills and its number counts up when the hero appears |
| **Lessons** | Up to 4 lessons, one per line. The first two are shown as done, the third as current |
| **Floating chips** | Up to 3 chips around the visual: **Icon**, **Value** (counts up if it contains a number, e.g. `12k+`), **Label**, **Accent colour** |

The card tilts towards the mouse pointer, the chips float gently and the aurora moves slowly.
