---
sidebar_position: 1
---

# Typography

The Typography settings of Moon Framework let you change the fonts and text styles of your whole Moodle site: the body text, the menus, the headings and any part of the page you choose with a CSS selector. You can use system fonts, Google Fonts or font files of your theme, without writing CSS.

## Accessing the Typography Settings

1. Log in as a site administrator.
2. Go to **Site administration → Appearance → Themes**.
3. Open the settings of your Moon theme, then **Typography**.

## Typography groups

Each group has a **Typography Properties** switch. Leave it on **Default** to keep the theme's styles, or choose **Custom** to show the typography controls.

| Group | What it changes |
| --- | --- |
| **Body Typography** | All body text. The other groups inherit from it. |
| **Menu Typography** | The items of the main (primary) menu. |
| **Submenu Typography** | The items of dropdown menus and of the submenus of the mobile menu. |
| **Second Menu Typography** | The tabs of the secondary navigation (for example the tabs of a course). |
| **H1 Typography** … **H6 Typography** | Headings of each level. |
| **Custom Typography** | Any element you choose: enter one or more **CSS Selectors** (for example `.course-title, .card-title`), then set the typography. |

The logo text and tag line have their own typography options in [Logo Options](../header/logo-options.md).

## Typography Options

![moon-body-typo.png](img/moon-body-typo.png)

- **Font Family**: choose the source with the **System**, **Google** or **Local** buttons, then search for the font.
  - **System**: common fonts that are installed on most computers (Arial, Georgia, Verdana…).
  - **Google**: the Google Fonts library. The site loads the font from Google Fonts on the pages that use it.
  - **Local**: fonts shipped with your theme. Put `.ttf`, `.otf` or `.woff` files in the `fonts` folder of the theme (`theme/<your_theme>/fonts/`); the **Local** button appears when the folder has fonts.
- **Alt Font Family**: a system font used while the main font loads, or if it is not available.
- **Font Weight**: from 100 (thin) to 900 (black).
- **Font Size**, **Letter Spacing** and **Line Height**: set a value and a unit for each device size with the device switch, so text can be smaller on phones.
- **Text Transform**: Inherit, Uppercase, Lowercase or Capitalize.

A preview of the selected font is shown above the controls. If you prefer that the settings page does not load Google Fonts for this preview, turn on **Hide Preview Font** in **Site administration → Plugins → Local plugins → Moon Framework**.

:::tip
Text colors are set in [Color](./color.md), not in Typography.
:::
