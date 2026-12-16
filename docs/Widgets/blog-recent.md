---
sidebar_position: 32
---

# Blog Recent

The **Blog Recent Widget** shows the latest entries of the Moodle site blog, with their image, title, author, comment count and a short excerpt. Use it on your home page to show news and announcements.

:::info
The widget reads the Moodle blog. Make sure blogs are enabled in **Site administration → Appearance → Blog** and that the entries are visible to the visitors of the page.
:::

## How to add the widget

1. Open the **Layout Builder** of your Moon theme and edit a layout.
2. Click **Add Element** in the column where you want the posts.
3. Select **Blog Recent** (in the **Blog** widgets).
4. Configure the widget and click **Save changes**.

## General

| Setting | Description |
| --- | --- |
| **Title** | The name of the widget in the Layout Builder. |
| **Style** | **style1** and **style3** show the posts as cards in a grid or slider. **style2** shows the newest post large on the left and the other posts in a list on the right. |
| **Interval of time considered recent** | Only posts published in this period are shown: from 2 hours to 5 years. Default 7 days. |
| **Limit** | The maximum number of posts. |

## Grid and Slider Options

(style1 and style3) Choose the number of posts per row and the gutters for each screen size with the device switch (by default 3 on large screens and 1 on smaller screens). **Enable Slider** (on by default) shows the posts in a slider, with **Autoplay**, **Navigation** arrows and their colors, and **Dotnav**.

## Item Options

**Background Color**, **Border**, **Padding**, **Border Radius**, **Content Padding**, **Box Shadow** and **Box Shadow Hover** of each post card.

## Title, Meta and Content Options

| Group | Settings |
| --- | --- |
| **Title Options** | **Title Font Style** and **Margin** of the post titles. With style2, the large post on the left has its own font and margin. |
| **Meta Options** | Typography, **Show Author**, **Show Comment**, **Color** and **Margin** of the post details. |
| **Content Options** | **Show content** adds an excerpt, cut to **Limit Words** (default `15`), with its typography and **Margin**. |

## Image Options

| Setting | Description |
| --- | --- |
| **Image Position** | **Top** or **Left** of the card (style1 and style3). With **Left**, set the image width for each screen size and whether the content is vertically centered. |
| **Image height** | (style2) The height of the image of the large post. |
| **Border Radius**, **Min Height**, **Margin** | Shape, minimum height and spacing of the images. |

The **Design**, **Animation** and **Visibility** tabs are the same for all widgets. See [Layout Builder](../layout-builder/layout-builder.md#element-settings).

:::tip
To show other posts on a blog entry page, use the [Blog – Other posts](./blog-other-posts.md) widget.
:::
