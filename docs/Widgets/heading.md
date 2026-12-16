---
sidebar_position: 8
---

# Heading Widget

The Heading Widget in Moon Framework allows you to add clear, structured headings to any section of your Moodle website. It is ideal for page titles, section headings, subtitles, and short introductory headings.

Unlike the Text Widget, which is designed for headings together with longer formatted content, the Heading Widget focuses specifically on creating clean, visually consistent headings.

## 1. How to add the Widget

To add a Heading Widget to your layout:

1. Open the **Moon Layout Builder**.
2. Open an existing layout or create a new one.
3. Select the **Section**, **Row**, and **Column** where you want to place the heading widget.
4. Click **Add Element**.
5. Select **Heading** (in the **Typography** widgets).
6. Open the Heading Widget settings.
7. Configure the content and design options.
8. Click **Save changes**.

## 2. Configure General Settings

The General tab contains the core options for configuring the Heading widget, including the heading text, link, icon, HTML element, spacing, and typography.

![heading-widget-general.png](img/heading-widget-general.png)

### Title

Enter the text you want to display as the heading.

### Use Link

Enable this option to make the heading clickable and link it to a specified URL. When enabled, additional link settings become available.

When it is on, enter the address in **Link URL**.

### Add Icon

Enable this option to add an icon to the heading. Then choose the **Icon** (default `fa-solid fa-heading`) and its **Icon Color**.

>Tip: Choose an icon that supports the meaning of the heading rather than using decorative icons excessively.

### HTML Element

Select the HTML element used to render the heading. Available options are **h1** to **h6** and **div**. The default is **h2**.

Choosing the appropriate heading level helps maintain a clear content hierarchy and improves accessibility and SEO.

### Font Size & Line Height

Configure the heading's **Font Size** and **Line Height**.

You can use the **Inherit** value to inherit typography settings from the corresponding global or theme styles.

### Margin

This allows you to control the distance between the heading and other elements. You can configure the margin for:

* **Top**
* **Right**
* **Bottom**
* **Left**

Use the unit selector to choose the desired measurement unit, and use the **Global** option to apply responsive or global values where supported.

### Clone Title

Enable this option to create a cloned version of the heading title. Enter the text of the clone in **Title Clone Custom**; the clone shows only this text, so leave Clone Title off if you do not fill it in.

The cloned title can be styled independently, allowing you to create additional visual effects or decorative heading treatments.

### Clone Title Margin

When **Clone Title** is enabled, use this setting to control the spacing around the cloned title.

- You can specify separate values for: Top, Right, Bottom, Left.
- This is useful when the cloned title needs different spacing from the primary heading. 
- If Clone Title is disabled, these settings generally do not need to be configured.

### Font Style

Customize the typography of the heading and, when applicable, the cloned title.

The font style settings can inherit the site's global typography settings or use custom values. **Font Size** and **Line Height** are displayed for quick reference and can be adjusted through the available typography controls.

## 3. Meta Options

![heading-widget-meta-options.png](img/heading-widget-meta-options.png)

### Content & Typography

- **Meta**: Enter the secondary subtitle or badge text (e.g., FEATURED, SUBTITLE, or STEP 01).   
- **Font Style**: Click to customize Font Size or Line Height for the meta text, or leave as Inherit to adopt site theme defaults.   

### Spacing & Dimensions

- **Margin**: Set outer spacing around the meta element for Top, Right, Bottom, and Left edges.   
- **Padding**: Set inner spacing between the meta text and its background/border container for Top, Right, Bottom, and Left edges.

### Border & Badge Shape

- **Border Style**: Select an outline style for the meta badge (e.g., None, Solid, Dotted).   
- **Radius**: Customize corner rounding for Top, Right, Bottom, and Left edges.   Controls: Select your preferred measurement unit (px, %, em) and toggle the Lock Icon to adjust all sides uniformly or unlinked. 

### Meta Layout & Position

- **Enable Meta Line**: Toggle ON to add a horizontal line next to the meta text. Then set the line **Width**, **Height** and **Color**.
- **Meta Position**: Choose where the meta text appears relative to the main heading title: **Before Title** (default) or **After Title**.



