---
sidebar_position: 63
---

# Toast

The **Toast** widget shows a small notification box, either in the page or fixed in a corner of the screen, with a heading, meta text, content and buttons. Visitors can close it; unless **Always Display?** is on, it stays closed for them afterwards.

:::info New in Moon 2.0
This widget comes from Astroid Framework and is included in Moon Framework 2.0.0 and later.
:::

![Toast widget](img/moon2-toast.png)

## How to add the widget

1. Open the **Layout Builder** of your Moon theme and edit a layout.
2. Click **Add Element** in the column where you want the widget.
3. Select **Toast** (in the **Utility** widgets).
4. Configure the widget and click **Save changes**.

## General

| Setting | Description |
| --- | --- |
| **Position** | Define the position of the toast component on the screen. You can choose from various positions such as 'top-right', 'top-left', 'bottom-right', 'bottom-left', or 'center'. Options: Static Toast, Top Left, Top Center, Top Right, Center Left, Center, Center Right, Bottom Left, Bottom Center, Bottom Right. |
| **Background & Color** | Options: Inherit, Primary, Secondary, Success, Danger, Warning, Info, Light, Dark. |
| **Max Width** | Set the maximum width for the element. |
| **Padding** | Define the padding for the toast component. You can specify the padding in pixels. For example, '30px' will apply a padding of 30 pixels to all sides of the toast. |
| **Always Display?** | Turn it on or off. |

## Heading Options

| Setting | Description |
| --- | --- |
| **Heading** | Heading of text content |
| **HTML Element** | Options: h1, h2, h3, h4, h5, h6, div. |
| **Font Styles** | Font family, size, weight, line height and more. |

## Meta Options

| Setting | Description |
| --- | --- |
| **Meta** | Text value. |
| **HTML Element** | Options: div, Small, del, ins, strong, em. |
| **Font Styles** | Font family, size, weight, line height and more. |

## Content Options

| Setting | Description |
| --- | --- |
| **Content** | Rich text. |
| **Font Styles** | Font family, size, weight, line height and more. |

## Button Options

| Setting | Description |
| --- | --- |
| **Buttons** | Click **Add Item** for each entry. Each item has: Title, Link, Link Target, Icon, Icon Position, Styles, Color, Background Color, Outline Button, Button Size, Padding, Font Styles. |
| **Button Group** | Turn it on or off. |
| **Button Size** | Options: Default, Large, Small, Custom. |
| **Font Styles** | Font family, size, weight, line height and more. |
| **Padding** | Margin or padding per side. |
| **Border Radius** | Options: Rounded, Square, Circle. |
| **Gutter** | Options: Small, Medium, Large, X-Large, 2X-Large. |

The **Design**, **Animation** and **Visibility** tabs are the same for all widgets. See [Layout Builder](../layout-builder/layout-builder.md#element-settings).
