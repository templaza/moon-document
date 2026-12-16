---
sidebar_position: 6
---

# Color Mode

Moon Framework supports a light and a dark color mode. You choose which modes your site uses, and visitors can switch between them.

Go to **Site administration → Appearance → Themes**, open the settings of your Moon theme, then **Basic → Color Mode**.

![moon-color-mode.png](img/moon-color-mode.png)

## Color Mode

Choose one of the three options:

* **Light**: the site always uses the light mode.
* **Light / Dark** (default): the site has both modes. Visitors can switch with the color mode switch in the header.
* **Dark**: the site always uses the dark mode.

## Light / Dark options

When you choose **Light / Dark**, you have these options:

* **Enable Color Mode Transform**: when on, the site changes color mode by itself while the visitor scrolls, instead of showing the switch. Then choose:
  * **Transform Type**: **Light to Dark** starts in light mode and turns dark, **Dark to Light** does the opposite.
  * **Transform Offset**: how far the visitor must scroll before the mode changes, as a percentage of the page height (1 to 100, default 50). Scrolling back up changes the mode back.
* **Color Mode Default**: shown when the transform is off. The mode used on the first visit: **Auto** (dark from 6 PM to 6 AM on the visitor's clock, light the rest of the day), **Light** or **Dark**. When a visitor uses the switch, the site remembers their choice for 3 days.

## Adjust the colors of each mode

After enabling the color mode, go to the **Colors** section and set the colors for the body, header, sticky header, main menu, dropdown menu, course index, block drawer and mobile menu in both light and dark modes. See [Color](../styling/color.md).

If you do not set different colors for the two modes, you will not see much change when the color mode changes on the site.

You can also set a dark mode logo, see [Logo Options](../header/logo-options.md).
