---
sidebar_position: 4
---

# Parallax Effects

Parallax is a scrolling effect where the background of an item moves at a different speed than its content. It adds depth to a page and works well for:

* Hero sections
* Call-to-action blocks
* Landing pages

In Moon, parallax is part of the **background settings** of a section, row, column or widget. You can get it in two ways: with a fixed background image, or with the **Enable Parallax** option.

## Open the background settings

1. Go to **Site administration → Appearance → Themes** and open the settings of your Moon theme.
2. Open the **Layout** tab and edit your layout.
3. Click the pencil icon (**Edit Section**, **Edit Row**, **Edit Column** or **Edit Element**) of the item.
4. Open the **Design** tab and set **Background Type** to **Image** (or **Video**).
5. Choose a **Background Image**.

<!-- TODO: screenshot of the background settings in the Design tab -->

## Fixed background (classic parallax)

Set **Background Attachment** to **Fixed**. The image stays in place while the content scrolls over it. Use **Background Size**, **Background Position** and **Background Repeat** to control how the image fills the item, and **Overlay Color** to add a color, gradient or pattern on top of it so text stays readable.

:::note
Many mobile browsers ignore fixed backgrounds and show the image as a normal (scrolling) background.
:::

## Enable Parallax

Turn on **Enable Parallax** to let Moon move the background image while the page scrolls. Moon places the image in a separate layer behind the content and animates it with GSAP ScrollTrigger from the moment the item enters the window until it leaves it.

When **Enable Parallax** is on, two more options appear:

### Parallax Speed

Controls how far the background moves compared with the content. The value goes from `0` to `1`, and the default is `0.3`.

* Low values (`0.1` – `0.3`) give a slow, subtle movement.
* Higher values (`0.5` – `1`) move the background more.

📌 **Recommendation:** use `0.2` – `0.5` for a smooth, professional feel.

### Scrub

Controls how smoothly the background follows the scrollbar, in seconds. The value goes from `0.1` to `10`, and the default is `2`.

* Low values (`0.1` – `0.5`) follow the scroll immediately.
* Higher values (`1` – `3`) add a delay, so the movement feels softer.

📌 **Recommendation:** `0.5` – `1.5` feels smooth and responsive. `2` or more gives a cinematic, but slightly delayed, effect.

## Tips

* Use a large image (at least as wide as the screen), because the parallax layer is slightly bigger than the item so it can move.
* Give the item enough height (with padding or content) so the movement is visible.
* Do not combine **Enable Parallax** with **Background Attachment → Fixed** on the same item. Choose one of the two.
