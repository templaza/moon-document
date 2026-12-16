---
sidebar_position: 2
---

# Transform (Advanced)

**Transform (Advanced)** builds scroll-driven animations with [GSAP](https://gsap.com/) and its ScrollTrigger plugin. An item can move, fade, rotate, scale or skew **while the visitor scrolls**, or play a sequence once when it reaches a point on the screen.

You can use it on any **section**, **row**, **column** or **widget** in the Layout Builder. Open the item's settings, go to the **Animation** tab, and use the **Transform (Advanced)** group.

<!-- TODO: screenshot of the Transform (Advanced) settings -->

## How it works

1. A transform is a list of **scenes**. Each scene animates some properties **from** one value **to** another.
2. The scenes play **one after another**, like the steps of a timeline.
3. The **Scroll Settings** decide when the timeline runs: either linked to the scroll position (**Scrub**), or played once when the item reaches the **Start** point.

:::note
When an item has at least one transform scene, its **Animation (Basic)** effect is not used.
:::

## Create a scene

1. In **Transform Scenes**, click **Add Item**. A new scene is created and its settings open.
2. Fill in the **from** and/or **to** value of the properties you want to animate. Leave the others empty.
3. Click **Apply Changes** to keep the scene.
4. Add more scenes if you need more steps. Drag a scene to change the order; use the icons of a scene to edit, duplicate or delete it.
5. Click **Save changes**, then **Save** the layout.

### Scene properties

Every property except the tween settings has a **from** and a **to** input.

| Group | Property | Unit / values |
| --- | --- | --- |
| Move | **Translate X**, **Translate Y** | px (horizontal / vertical offset) |
| Opacity | **Opacity** | `0` (transparent) to `1` (opaque) |
| Rotate | **Rotate X**, **Rotate Y**, **Rotate Z** | deg |
| Scale | **Scale X**, **Scale Y** | `1` = original size, `0.5` = half, `2` = double |
| Skew | **Skew X**, **Skew Y** | deg |
| Tween | **Duration** | seconds the scene takes. Default `0.5` |
| Tween | **Stagger** | seconds between elements when **Animation Element** matches several elements. Default `0` |

- Fill **from** and **to** to animate between two values (for example Translate Y from `120` to `0`).
- Fill only **from** to animate from that value to the item's normal state.
- Fill only **to** to animate from the item's current state to that value.

## Timeline Settings

These settings appear after you add the first scene.

| Setting | Description |
| --- | --- |
| **Animation Element** | A CSS selector such as `.card`. The scenes are applied to the matching elements inside the item instead of to the item itself. Use it with **Stagger** to animate a list of cards one after another. |
| **Repeat** | How many extra times the timeline plays, from `-1` to `10`. `-1` repeats forever. Default `0`. Use it with **Scrub** set to `0`; with a scrubbed animation the scroll position decides the progress. |

## Scroll Settings

| Setting | Description |
| --- | --- |
| **Start** | When the animation starts, written as `<element edge> <screen edge>`. `top 80%` means: when the **top** of the item reaches **80%** of the screen height (measured from the top). You can use `top`, `center`, `bottom`, percentages or pixels, for example `center center` or `top 100px`. |
| **End** | When the animation ends, in the same format, for example `top 40%`. You can also use a relative value such as `+=500`, which ends the animation 500px of scrolling after **Start**. |
| **Scrub** | Links the animation to the scroll position. The value is the time in seconds (`0` to `20`) the animation takes to "catch up" with the scrollbar; higher values feel smoother. Set it to `0` to turn scrubbing off: the timeline then plays on its own when **Start** is reached. Default `2`. |
| **Pin** | Keeps the item fixed on the screen between **Start** and **End** while the animation runs. |
| **Pin Spacing** | Shown when **Pin** is on. Adds space below the pinned item so the following content does not scroll underneath it. On by default. |
| **Markers** | Shows the **start**, **end**, **scroller-start** and **scroller-end** lines on the page. Use it while you set up **Start** and **End**, and turn it off before publishing. |
| **Toggle Actions** | What happens when the item enters, leaves, enters back and leaves back the scroll range, as four words, for example `play none none reverse`. Possible words: `play`, `pause`, `resume`, `reverse`, `restart`, `reset`, `complete`, `none`. Only used when **Scrub** is `0`. |

The scroll values are passed to GSAP ScrollTrigger; see the [ScrollTrigger documentation](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) for all accepted formats.

## Examples

### Slide up and fade in while scrolling

One scene, linked to the scroll position:

- Scene: **Translate Y** from `120` to `0`, **Opacity** from `0` to `1`, **Duration** `1`
- **Start** `top 90%`, **End** `top 40%`, **Scrub** `1`

The item is 120px lower and invisible when its top reaches 90% of the screen, and reaches its normal position and full opacity when its top reaches 40%. Scrolling back up reverses it.

### Play a two-step entrance once

- Scene 1: **Rotate Z** from `-20` to `0`, **Scale X** and **Scale Y** from `0.6` to `1`, **Duration** `1`
- Scene 2: **Translate X** to `60`, **Duration** `0.5`
- **Start** `top 80%`, **Scrub** `0`, **Toggle Actions** `play none none reverse`

The item rotates and zooms in, then moves 60px to the right. It plays when the item reaches 80% of the screen and reverses when you scroll back above that point.

### Cards one after another

- Scene: **Translate Y** from `80` to `0`, **Opacity** from `0` to `1`, **Duration** `0.6`, **Stagger** `0.2`
- **Animation Element** `.card`, **Start** `top 85%`, **Scrub** `0`

## Tips

- Turn on **Markers** while you tune **Start** and **End**.
- Animate Translate, Opacity, Scale and Rotate for smooth results.
- **Pin** is best used on sections. Pinning small widgets inside a column can push the layout in unexpected ways.
