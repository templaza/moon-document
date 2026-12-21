---
sidebar_position: 3
---

# Animation Background

**Animation background** draws a moving background behind a section, row, column or widget: flowing waves or one of four 3D line animations. Open the item's settings, go to the **Animation** tab and use the **Animation background** group.

:::info New in Moon 2.0
Animation background is included in Moon Framework 2.0.0 and later.
:::

![The five animation backgrounds](img/moon2-animation-background.png)

| Setting | Description |
| --- | --- |
| **Select an Animation Type** | **None** (default), **Waves**, **Physics**, **Hawking**, **Quantum** or **Heuristics**. |
| **Width / Height** | Size of the animation (not for Waves, which always fill the item), in px, vh, vw or %. |
| **Position** | Where the animation sits inside the item, for example **center center** or **right top** (not for Waves). |
| **First Color** | Main colour of the lines. |
| **Second Color** | Second colour, for Hawking and Waves. |
| **Third Color** | Third ribbon of the Waves. |

Waves are drawn on a canvas; the other four types use [three.js](https://threejs.org/), loaded only on pages that use them. The content of the item stays on top of the animation.

:::tip
Give the item a height (for a section or row, see **Section height** below) so the animation has room to show.
:::

## Section and column height

Sections and rows have a **Section height** / **Column height** setting in their **General** tab:

| Setting | Description |
| --- | --- |
| **Inherit** | The height follows the content (default). |
| **Basic** | A minimum height per device, in px or vh. |
| **Custom** | Any CSS length, for example `calc(100vh - 80px)` for a hero that fills the screen under the header. |

## Filters in Transform

Transform (Advanced) scenes have a **Filter** group with **Blur**, **Brightness**, **Contrast** and **Grayscale**, each with a **from** and **to** value. For example, blur from 10 px to 0 makes an image come into focus while the visitor scrolls. See [Transform (Advanced)](./transform.md).
