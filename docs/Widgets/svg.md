---
sidebar_position: 61
---

# SVG

The **SVG** widget shows an SVG image from the media library at the size you choose. You can recolour it for light and dark mode. Moon cleans the file before it is shown (scripts, event handlers and external links are removed), so only the drawing is printed on the page.

:::info New in Moon 2.0
This widget comes from Astroid Framework and is included in Moon Framework 2.0.0 and later.
:::

![SVG widget](img/moon2-svg.png)

## How to add the widget

1. Open the **Layout Builder** of your Moon theme and edit a layout.
2. Click **Add Element** in the column where you want the widget.
3. Select **SVG** (in the **Media** widgets).
4. Configure the widget and click **Save changes**.

## General

| Setting | Description |
| --- | --- |
| **Select SVG** | Select an SVG file from the media library or upload a new one. The selected SVG will be displayed in the widget. |
| **SVG Width** | Define the width of the SVG component. You can specify the width in pixels. For example, '100px' will create an SVG component with a width of 100 pixels. |
| **SVG Height** | Define the height of the SVG component. You can specify the height in pixels. For example, '100px' will create an SVG component with a height of 100 pixels. |
| **SVG Color** | Override SVG fill and stroke colors for light and dark modes. Areas with fill or stroke set to none remain unchanged. Leave empty to keep the original colors. |

The **Design**, **Animation** and **Visibility** tabs are the same for all widgets. See [Layout Builder](../layout-builder/layout-builder.md#element-settings).
