---
sidebar_position: 1
---

# Layout Builder

The Layout Builder is a visual and intuitive tool in the Moon Framework that allows you to design your Moodle website’s layout using a drag-and-drop interface. 
It enables you to structure your site without writing any code.

## Overview

Moon Framework’s Layout Builder gives you full control over your Moodle theme’s structure using a visual drag-and-drop interface. The layout is organized as a nested tree:

``` 
root  
└── sections  
    └── rows  
        └── cols  
            └── elements (components, modules, widgets, etc.)
```


## Layout Hierarchy Breakdown

* **Root**: The top-level container for your layout.
  * The top-level container that holds all sections.
  * Usually corresponds to the entire template layout.
  * Not editable directly but serves as the parent container.
* **Sections**: A section is a major block of layout, commonly used to separate different parts of the page like Header, Main Content, Footer, etc.
  * Parent: root
  * Children: rows
  * Configurable Properties:
    * Name (label)
    * Background (color/image/video)
    * Width (container/container-fluid/full-width)
    * Padding & margin
    * Custom classes and IDs
* **Rows**: Rows are horizontal containers within sections that can hold multiple columns.
  * Parent: section
  * Children: cols
  * Configurable Properties:
    * Name (label)
    * Background (color/image/video)
    * Padding & margin
    * Custom classes and IDs
* **Columns**: Columns are vertical containers within rows that hold elements like text, images, modules, etc.
  * Parent: row
  * Children: elements
  * Configurable Properties:
    * Name (label)
    * Width (Bootstrap grid classes). Each column’s width is defined using the 12-grid system (e.g., 6+6, 4+4+4)
    * Background (color/image/video)
    * Padding & margin
    * Custom classes and IDs
* **Elements**: Elements are the actual content blocks within columns, such as the Moodle main content, blocks, menus and widgets (text, image, grid, etc.).
  * Parent: col
  * Children: none (elements are leaf nodes)
  * Configurable Properties:
    * Type (system element such as Main Content or Blocks, a widget, or a sub layout)
    * Content (text, images, items, courses…)
    * Alignment, max width and element tag
    * Padding & margin
    * Custom classes and IDs
    * Animation and visibility per device
    * Custom CSS (see [Custom CSS for Elements](#custom-css-for-elements))

## Working with Layout Builder

1. **Accessing the Layout Builder**:
   1. Log in to Site Administrator Panel.
   2. Navigate to Appearance > Themes
   3. Edit the current Moon theme
   4. Click on the Layout tab.
2. **Add Section**
    1.	Click “Add Section”
    2.	Enter a name (e.g., “Header”)
    3.	Configure width and background

3. **Add Row**
   1.	Inside a section, click “Add Row”
   2.	Choose column layout (1-column, 2-column, etc.)

4. **Add Columns**
   1.	Columns are added by default when you add a row
   2.	You can split columns, resize, duplicate, or delete them

5. **Add Elements**
   1.	Click inside a column
   2.	Choose from: Component, Module Position, or Widget
   3.	Configure the element’s name or settings

## Element Settings

Click the pencil icon (**Edit Section**, **Edit Row**, **Edit Column** or **Edit Element**) to open the settings of an item. Sections, rows, columns and widgets share the same tabs:

| Tab | What you set there |
| --- | --- |
| **General** | The title shown in the Layout Builder, **Custom Class** and **Custom ID**. Widgets add their own content and style options to this tab. |
| **Design** | **Element Tag**, **Overflow**, **Max Width**, **Block Alignment**, **Text Alignment**, background (color, image, video or gradient, with an optional overlay and [parallax](./parallax-background.md)), border, **Custom Colors** (text, link and link hover color), **Sticky Effect**, **Margin**, **Padding** and **Custom CSS**. |
| **Animation** | [Animation (Basic)](./animation/animation-basic.md) entrance effects and [Transform (Advanced)](./animation/transform.md) scroll-driven animations. |
| **Visibility** | Hide the item on extra-small, small, medium, large, extra-large or extra-extra-large devices. |

### Sticky Effect

**Sticky Effect** keeps an item fixed at the **Top** or the **Bottom** of the window while the visitor scrolls past its parent.

* **Sticky Effect**: **Inherit** (off), **Top** or **Bottom**.
* **Sticky Effect Offset**: the distance from the edge of the window, per device, in `px`, `vh`, `rem`, `em` or `%`.
* **Sticky Effect Offset Breakpoint**: the device width from which the sticky effect applies. Below it, the item scrolls normally.

## Custom CSS for Elements

Every section, row, column and widget has a **Custom CSS** option that lets you style that single item with your own SCSS or CSS, without editing theme files or adding global styles.

### Adding Custom CSS to an Element

1. Open the **Layout** tab of your Moon theme settings.
2. Click the pencil icon of the section, row, column or widget you want to style.
3. Switch to the **Design** tab and find the **Custom CSS** group.
4. Enter your code in the **Custom CSS** field. Do not include `<style>` tags.
5. Click **Save changes**, then **Save** the layout.

<!-- TODO: screenshot of the Custom CSS field in the Design tab -->

### How It Works

* **SCSS and CSS are both accepted.** The field is a code editor, and you can use plain CSS or SCSS features such as nested selectors.
* **Your code is compiled on the page.** Moon compiles the SCSS with the built-in SCSS compiler and adds the resulting CSS to the page that shows the item.
* **Your code is scoped automatically.** Moon wraps everything you enter in the item’s own ID, so the styles only affect that item and its children. You do not need to write the ID yourself.

### Example

Enter the following in the **Custom CSS** field:

```scss
color: red;
.title {
  font-size: 20px;
}
```

Moon scopes this code to the item and outputs CSS similar to the following (`#element-id` stands for the ID that Moon generates for the item):

```css
#element-id {
  color: red;
}
#element-id .title {
  font-size: 20px;
}
```

Declarations written directly, such as `color: red;`, apply to the item itself. Nested selectors, such as `.title`, apply only to matching items inside it.

:::note

Because the code is compiled as SCSS, make sure what you enter is valid SCSS or CSS. Moon does not check the code when you save it, and invalid SCSS can cause an error on the pages that show the item.

:::

## Responsive Configuration

![moon-layout-responsive.png](img/moon-layout-responsive.png)

![moon-responsive-device-settings.png](img/moon-responsive-device-settings.png)

The Layout Builder allows you to configure how your layout behaves on different screen size. You can click on the settings icon to manage the which devices should be added. 

* **XXL** \(Larger Desktop\): Default layout for larger screens.
* **XL** \(Desktop\): Adjusts layout for standard desktop screens.
* **LG** \(Tablet\): Optimizes layout for tablet devices.
* **MD** \(Mobile Landscape\): Configures layout for mobile landscape orientation.
* **SM** \(Mobile Portrait\): Adjusts layout for mobile portrait orientation.
* **XS** \(Extra Small\): Configures layout for very small screens (e.g., small phones).

## Saving and Applying Layouts

* Use the Save or Save & Close buttons to apply changes
* Use Export and Import to back up or reuse layout configurations (JSON format)

## Add A New Layout

![moon-add-new-layout.png](img/moon-add-new-layout.png)

To create a new layout, click on the "New Layout" button, then you can create a new layout. Remember to save the layout so that the system saves that layout as a new layout file for your theme.

## Layout Types

![kandei-save-layout.png](img/kandei-save-layout.png)

![kandei-layout-type.png](img/kandei-layout-type.png)

After clicking the Save button, you can see a popup appearing to edit the layout info. 
* Layout type: Choose a layout type available from the list.
* Title: Enter the layout's title (About, Contact, Home ...).
* Description: Enter the layout's description (Leave blank if unnecessary).
* Select a thumbnail: Select a thumbnail image if you need.

## Load default settings

![moon-save-default-settings.png](img/moon-save-default-settings.png)

When you add a new layout, you can click on the button "Load default setting" to load the default layout without adding sections, rows, and elements manually. 

Besides, Loading default setting also helps you duplicate the layout of a prebuilt layout. By doing that, you should set a prebuilt layout as default, then create a new layout and then click "Load default setting". 

## Mark as Default

![moon-mark-as-default2.png](img/moon-mark-as-default2.png)

To select a layout as the template's default. Select the layout and click the "Mark as Default" button or click the Star icon next to the layout's name.

##  Delete Layout

![moon-delete-layout.png](img/moon-delete-layout.png)

* Find the layout you want to remove (e.g., “Contact”). Hover over it to reveal action icons. 
* Click the trash/bin icon next to the layout name (highlighted in your image).
* Use Bulk Delete: Tick the checkbox next to one or multiple layouts and Click the “Delete Layout” button on the right side.
* When you edit a layout, you can also delete a layout by clicking on the close icon of the layout you want to delete.

![moon-delete-layout2.png](img/moon-delete-layout2.png)

## Import/Export Layout

![moon-import-export-layout.png](img/moon-import-export-layout.png)

You can export the layout file to a JSON file by clicking the "Export" button. You can also import a layout file from a JSON file by clicking the "Import" button.

## Layout Link

From the layout list, you can hover on a layout to reveal icons. Click the 🔗 (link icon). This will:

* Either open the page in a new tab OR
* Show you the frontend URL of that layout.
* Copy that URL 

Then go to Site Administration > Appearance > Theme Advanced Settings > Custom Menu. There you can add the page url to create menu items according to the menu format.

## Best Practices

* Plan the sections of a page (header, hero, content, footer) before you start adding rows and widgets.
* Use [Sub Layouts](./sub-layouts.md) for parts that repeat on many layouts, such as the footer, so you only edit them once.
* Keep the **Main Content** element in every layout that Moodle pages use, otherwise the page content (courses, activities, forms) is not shown.
* Use the **Visibility** tab instead of separate layouts when an item should only appear on some devices.
* Prefer the element’s **Custom CSS** for small, local style changes, and the theme’s SCSS for styles that apply to the whole site.
* Export your layouts as JSON before big changes, so you can import them back if needed.

## FAQs

**My changes do not appear on the site.**
Make sure you clicked **Save** in the Layout Builder, then purge the Moodle caches (**Site administration → Development → Purge caches**) and reload the page.

**An item is missing on mobile.**
Check the **Visibility** tab of the item and of its parent section, row and column.

**Can I use the same footer in several layouts?**
Yes. Build it once as a [Sub Layout](./sub-layouts.md) and insert it into each layout.

