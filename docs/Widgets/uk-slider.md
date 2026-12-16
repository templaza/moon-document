---
sidebar_position: 34
---

# UK Slider

The **UK Slider Widget** is a slideshow built with the UIkit Slideshow component. Each slide can show an image or a YouTube/Vimeo video, with a title, meta text, description and button. It supports the Ken Burns effect, thumbnails and text navigation.

## How to add the widget

1. Open the **Layout Builder** of your Moon theme and edit a layout.
2. Click **Add Element** in the column where you want the slideshow.
3. Select **UK Slider** (in the **Media** widgets).
4. Configure the widget and click **Save changes**.

## General

Click **Add Item** in **Slides** to add a slide, then **Apply Changes**. Each slide has these settings:

| Setting | Description |
| --- | --- |
| **Image type** | **Image** or **Video**. |
| **Select Image** | The image of the slide. For a video slide, it is used as the poster and thumbnail. |
| **Youtube or Vimeo Url** | The video of the slide, when **Image type** is **Video**. |
| **Title**, **Meta**, **Description** | The texts of the slide. |
| **Link URL**, **Link Text**, **Link Target** | The button of the slide. |

## Slideshow

| Setting | Description |
| --- | --- |
| **Style** | **Style1** or **Style2** layout of the slides. |
| **Height** | **Auto**, **Viewport** (full window height), **Viewport (Minus 20%)** or **Viewport (Minus the following section)**. |
| **Min Height** / **Max Height** | Limits of the height, in px. Defaults `600` and `800`. |
| **Padding**, **Radius** | Spacing and corners of the slideshow. |
| **Effect Type** | The transition: Slide, Fade (default), Scale, Pull or Push. |
| **Autoplay** | Moves to the next slide automatically. (The **Interval** field is not used yet; UIkit uses its default interval.) |
| **Ken Burns Effect** | Slowly zooms and moves the image towards a direction (Top Left, Center, Bottom Right…), for **Ken Burns Duration** seconds (default `9`). |

## Navigation and Dot Options

* **Navigation**: turn on **Nav Enable** to show previous and next buttons. You can replace the arrows with your own **Next text** and **Preview text**, and set the colors and **Padding**.
* **Dot Options**: choose **Dotnav** (dots), **Thumbnav** (image thumbnails) or **Title** (slide titles), then set the typography, **Position**, **Margin**, **Padding** and colors. **Show below slideshow** places the dots or thumbnails under the slides; **Dot Vertical** stacks them vertically.

## Overlay, Title, Meta, Content and Read More

* **Overlay**: **Max Width**, **Padding**, **Text Alignment** and **Overlay Position** of the text box, and its background (**None**, **Color** or a gradient).
* **Title**: **HTML Element** (`h3` by default), **Font Style** and **Margin**.
* **Meta**: **Font Style**, **Background Color**, **Margin**, **Padding**, **Radius** and **Meta Position** (before or after the title).
* **Content**: **Font Style** and **Padding** of the description.
* **Read More**: the button **Style** (a color preset, **Link** or **Custom** with your own colors and borders), **Outline Button**, size and **Border Radius**.
* **Image**: **Image Width** (default `550`), **Image Height** (default `700`), **Radius** and **Border** of the slide image in **Style2**.

The **Design**, **Animation** and **Visibility** tabs are the same for all widgets. See [Layout Builder](../layout-builder/layout-builder.md#element-settings).
