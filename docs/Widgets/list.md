---
sidebar_position: 4
---

# List Widget

The **List Widget** in Moon Framework helps you create styled lists with icons, descriptions, and various formatting options. It's perfect for displaying feature lists, contact details, or any list-based content in a customizable layout.

## 1. How to add the List Widget

To add a List Widget to your layout:

1. Open the **Moon Layout Builder**.
2. Open an existing layout or create a new one.
3. Select the **Section**, **Row**, and **Column** where you want to place the list widget.
4. Click **Add Element**.
5. Select **List** (in the **Utility** widgets).
6. Open the List Widget settings.
7. Configure the content and design options.
8. Click **Save changes**.

## 2. General Settings

### Add List Items

![list-widget-general.png](img/list-widget-general.png)

![list-widget-add-item.png](img/list-widget-add-item.png)

You can add multiple list items, each with the following:

- **Title**: Enter the main text for your list item.
- **Description**: Optional. Add supporting text under the title.
- **Icon Type**:
    - `Font Awesome`: Choose an icon from Font Awesome library.
    - `Custom`: Provide your own CSS class for a custom icon.
- **Icon**: Select a Font Awesome icon, or enter your own CSS class when the type is `Custom`.
- **Color** / **Background Color**: The icon colors of this item only.

Above the items, you can also add a **Heading** for the whole list. When it is set, you can change its **Font Style** and **Margin**.

## 3. Misc Options

![list-widget-misc-options.png](img/list-widget-misc-options.png)

Set the overall style of the list using the **List Style** dropdown:
- `Unordered List`: Default bullet list.
- `Ordered List`: Numbered list.
- `Unstyled List`: No bullets or numbers.
- `Inline`: Items appear inline.
- `Description List`: Items display as title-description pairs.
- `List Group`: Bootstrap styled group.
- `List Group Flush`: Removes padding.
- `List Group Numbered`: Numbered group list.
- `Custom`: Icon and text side by side. Use **Vertical Alignment** (Top, Middle or Bottom) to align the icon with the text.

> 💡 If you choose **Description List**, you can also adjust the **Title Width** using a column range (1-12 columns, default 3).

## 4. Title Options

![list-widget-title-options.png](img/list-widget-title-options.png)

- **Title HTML Element**: Choose the tag for item titles (`h1` to `h6`, or `div`). The default is `h6`.
- **Title Font Style**: Adjust the typography for titles.
- **Margin**: Customize spacing around the title.

## 5. Icon Options

![list-widget-icon-options.png](img/list-widget-icon-options.png)

### Color Customization
- **Icon Color**: Set the icon color for both Light and Dark site modes.   
- **Background Color**: Choose the container fill color behind the icon for Light and Dark site modes.

### Size & Container Dimensions

- **Icon Size**: Use the numerical input field or slider to set the icon glyph scale (e.g., 30px). Choose unit measurement (px, %, em).   
- **Width**: Adjust the total width of the icon background container.   
- **Height**: Adjust the total height of the icon background container.

### Spacing & Margins

- **Icon Margin**: Control outer spacing around the icon container for Top, Right, Bottom, and Left edges.   
- **Icon Padding**: Set inner spacing between the icon glyph and its background container border for Top, Right, Bottom, and Left edges.

### Border & Corner Radius

- **Border**: Select an outline frame style for the icon box (e.g., None, Solid, Dotted).   
- **Radius**: Customize corner rounding for the container box for Top, Right, Bottom, and Left corners.   
- **Controls**: For Margin, Padding, and Radius, select your preferred unit (px, %, em) and use the Lock Icon to set all sides uniformly or individually.

## 6. Content Options

![list-widget-content-options.png](img/list-widget-content-options.png)

- **Content Font Style**: Adjust the typography for the description (if used).

## 7. Spacing Options

![list-widget-spacing-options.png](img/list-widget-spacing-options.png)

- **Margin**: Set the spacing between list items.
- **Padding**: Set internal spacing within each item.



