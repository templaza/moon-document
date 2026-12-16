---
sidebar_position: 1
---

# Header Modes

The Moon Header System supports three primary modes, each with its own layout options and configuration parameters.
---

To select a header mode, follow these steps:
1. Go to Site Administrator > Appearance > Themes > Theme Settings (Current theme) > Header > Header
2. Make sure **Enable Header** is on (it is on by default).
3. Select a **Header Mode** option: **Horizontal** (default), **Stacked** or **Sidebar**.
4. Save your changes.

![moon-header.png](img/moon-header.png)

## Horizontal Header

The horizontal header layout arranges elements in a row across the page. It offers three different menu placement options: left, center, and right.

* **Left**: The logo and the menu items are positioned to the left and the header block is to the right
* **Center**: Here the logo is to the left, menu items are in the center and the header block is on the right
* **Right**: Here the logo is to the left, the menu items and header block are to the right

## Stacked Header

The stacked header provides more complex layouts with elements stacked in multiple rows. It supports five layout variants:

* **Center Balance** - Logo centered between left and right sections
* **Center** - Logo and menu centered
* **Separated** - Logo with menu items separated evenly
* **Divided** - Logo on left, menu below
* **Divided** Logo Left - Logo on left in a fixed width column with menu and other elements in adjacent columns

Some stacked layouts have an extra option:

* **Odd number menu item position** (Separated): when the menu has an odd number of items, choose whether the extra item goes to the **left** (default) or **right** of the logo.
* **Divided Logo Width** (Divided Logo Left): the width of the logo column, in px. Default `200`.

## Sidebar Header

The sidebar header positions elements in a vertical column on the side of the page. It offers three placement options:

* **Left** - Vertical header on the left side
* **Right** - Vertical header on the right side
* **Topbar** - Combination of horizontal topbar with vertical sidebar

With **Topbar**, the **Sidebar Position** option places the vertical sidebar on the **left** (default) or **right**.

## Header Blocks 
The header has up to three blocks: **Header Block 1** is always available, **Header Block 2** depends on the header mode, and **Header Block 3** is only available with the stacked **Divided Logo Left** and the sidebar **Topbar** layouts.

Choose what you want to display in each header block:

* **Blank**: Leave a blank space (default)
* **Region**: Show the blocks of a Moodle block region, which you choose in the next option (Block Position)
* **Custom**: Show your own HTML, which you write in the next option (Block Custom HTML)

:::info[Note]
Some Header Blocks will only work on desktops, not for tablets and mobile.
:::

### Header Breakpoint

Choose a breakpoint so the header collapses into the mobile menu when the screen is narrower than it: Small, Medium, Large (default), X-Large, 2X-Large, or **Always** to always use the mobile menu. This option is not available with the Sidebar mode.


