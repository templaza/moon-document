---
sidebar_position: 1
---

# Animation (Basic)

**Animation (Basic)** plays an entrance effect, such as fade in, zoom in or bounce, when an item scrolls into view. It is the quickest way to add motion to a page.

You can use it on any **section**, **row**, **column** or **widget** in the Layout Builder.

## Open the settings

1. Go to **Site administration → Appearance → Themes** and open the settings of your Moon theme.
2. Open the **Layout** tab and edit your layout.
3. Click the pencil icon (**Edit Section**, **Edit Row**, **Edit Column** or **Edit Element**) of the item you want to animate.
4. Open the **Animation** tab. **Animation (Basic)** is the first group.

![widget-animation.png](../../Widgets/img/widget-animation.png)

## Settings

| Setting | Description |
| --- | --- |
| **Animation Type** | The effect to play. Choose **None** to turn the animation off. The other settings appear when an effect is selected. |
| **Animation Delay** | Time in **milliseconds** to wait before the effect starts. Default `500`. |
| **Animation Duration** | How long the effect takes, in **milliseconds**. Default `500`. |
| **Animation Loop** | Plays the effect again every time the item scrolls back into view. |
| **Stagger Time** | Time in **milliseconds** between the items selected by **Animation Element**, so they appear one after another. Default `200`. |
| **Animation Element** | A CSS selector, for example `.card`. The effect is applied to each matching element inside the item, instead of to the item itself. |

All of these settings are included in Moon Framework; none of them need a separate license.

### Available effects

The effects come from [Animate.css](https://animate.style/), grouped as in the drop-down:

- **Attention Seekers:** bounce, flash, pulse, rubberBand, shake, swing, tada, wobble, jello, heartBeat
- **Bouncing Entrances:** bounceIn, bounceInDown, bounceInLeft, bounceInRight, bounceInUp
- **Fading Entrances:** fadeIn, fadeInDown, fadeInDownBig, fadeInLeft, fadeInLeftBig, fadeInRight, fadeInRightBig, fadeInUp, fadeInUpBig, fadeInTopLeft, fadeInTopRight, fadeInBottomLeft, fadeInBottomRight
- **Flippers Entrances:** flip, flipInX, flipInY
- **Lightspeed Entrances:** lightSpeedInRight, lightSpeedInLeft
- **Rotating Entrances:** rotateIn, rotateInDownLeft, rotateInDownRight, rotateInUpLeft, rotateInUpRight
- **Sliding Entrances:** slideInUp, slideInDown, slideInLeft, slideInRight
- **Zoom Entrances:** zoomIn, zoomInDown, zoomInLeft, zoomInRight, zoomInUp
- **Specials:** hinge, jackInTheBox, rollIn

## How it behaves on the page

- The item is hidden when the page loads. When it scrolls into the visible part of the window, it waits for **Animation Delay** and then plays the effect.
- Without **Animation Loop**, each item plays its effect only once per page view. With **Animation Loop**, the item is hidden again when it leaves the window and plays the effect again when it comes back.
- Items that are already visible when the page loads start right away (after the delay).

## Animate the items inside a block

With **Animation Element** you can animate the parts of a widget one by one, for example the cards of a grid:

1. Set **Animation Type** to an entrance effect, for example `fadeInUp`.
2. Set **Animation Element** to the class of the items, for example `.card`.
3. Set **Stagger Time**, for example `300`. Items on the same line now start 300 ms after each other. Items on a new line start their own sequence when they scroll into view.

## Tips

- Use one or two effects per page. Many different effects make a page feel busy.
- Keep **Animation Duration** short (300–800 ms) for text and buttons.
- If an item also has **Transform Scenes** (see [Transform (Advanced)](./transform.md)), the transform is used and **Animation (Basic)** is ignored for that item.
- Animated items stay hidden until the effect runs. If an item never appears, check the browser console for JavaScript errors.

:::note
The **Animation** tab also lists an **Animation Background** group. It has no settings in Moon Framework yet.
:::
