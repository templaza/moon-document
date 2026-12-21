---
sidebar_position: 7
---

# Smooth Scroll

Smooth Scroll makes the page glide when visitors scroll with the mouse wheel or the touchpad, instead of jumping line by line. Moon uses the [Lenis](https://github.com/darkroomengineering/lenis) library and keeps it in step with GSAP scroll animations.

:::info New in Moon 2.0
Smooth Scroll is included in Moon Framework 2.0.0 and later.
:::

You find the options in **Site administration → Appearance → Themes**, in the settings of your Moon theme, under **Basic → Smooth Scroll**.

![Smooth Scroll options](img/moon2-smooth-scroll.png)

| Setting | Description |
| --- | --- |
| **Enable Smooth Scroll** | Loads the smooth scroll script on every page of the theme. Off by default. |
| **Scroll Speed** | Time in milliseconds to scroll 1000 px. Shorter scrolls take less time, longer ones more. The default is 1200 ms. |
| **Scroll Easing** | The easing curve of the scroll animation, for example **easeOutCubic** or **easeInOutQuad**. **Default** uses the Lenis curve. See [easings.net](https://easings.net/) to compare them. |
| **Prevent Smooth Scroll** | Parts of the page that keep normal scrolling, as CSS selectors separated by commas, for example `#mymodal, .scroll-box`. Use it for boxes that scroll on their own (pop-ups, code blocks, drawers). |
