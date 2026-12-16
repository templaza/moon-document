---
sidebar_position: 9
---

# Counter

The **Counter Widget** allows you to display animated numerical statistics on your website. You can add multiple counter items, configure their counting animations, arrange them in a responsive grid, and customize their typography and card appearance.

## 1. General

The General section allows you to set the widget title and manage the counter items displayed on your website.

### Title

Enter a title for the Counter Widget. The default value is **Counter**.

This field identifies the widget and may also be displayed as its heading, depending on the template configuration.

### Items

The Items section displays the list of counter items added to the widget.

**To add a new counter item:**

1. Click the **Add Item** button.
2. A new counter item will be created.
3. Configure its settings.
4. Click **Apply Changes** to save your configuration.

You can add multiple counter items to display different statistics within the same widget.

## 2. Add Counter Item

:::caution
In Moon Framework 1.0.17 the Counter widget shows the **Number** exactly as you enter it. The **Duration**, **Prefix**, **Prefix Position**, **Use Number Format**, **Separator** and **Alignment** settings are saved but not yet used on the page, so there is no counting animation. To get numbers that count up, use the [Statistics band](./statistics-band.md) widget.
:::

Click **Add Item** to create a counter. Each item provides individual settings to control its numerical value, counting animation, prefix, and alignment.

### Number

Specify the final numerical value that the counter will count up to.

**Example:** `1000`

Enter the numeric value without additional symbols. Use the **prefix** option to add currency symbols, percentage signs, or other text.

### Duration

Set the duration of the counting animation.

**Example:** `500`

The value is typically measured in milliseconds:

- `500` – Half a second.
- `1000` – One second.
- `2000` – Two seconds.

A larger value results in a longer counting animation.

### Prefix

Enter a character or text string to display alongside the counter number.

Examples:

- `$` – Currency symbol.
- `+` – Additional quantity.
- `%` – Percentage.
- `k` or `M` – Abbreviated units.

### Prefix_position

Choose the position of the prefix relative to the counter number.

| Option     | Description                            | Example |
| ---------- | -------------------------------------- | ------- |
| **before** | Displays the prefix before the number. | `$1000` |
| **after**  | Displays the prefix after the number.  | `1000%` |

Use **before** for currency symbols and **after** for percentage signs or trailing units.

### Use_number_format

Enable this option to format numerical values for better readability.

For example:

- Disabled: `1000`
- Enabled: `1,000`

When it is on, the **Separator** field sets the thousands separator (default `,`).

This option is particularly useful when displaying large numbers.

### Alignment

Set the horizontal alignment of the counter content within its card.

- **Left** – Aligns the content to the left.
- **Center** – Centers the content.
- **Right** – Aligns the content to the right.

### Apply Changes

Click **Apply Changes** to save the current counter item's settings.

The button is available in two locations:

- At the top-right of the counter item.
- At the bottom of the settings panel.

Note: Apply your changes before closing the item to ensure that your configuration is saved.

### Configuration Example

To create a centered currency counter displaying `$1,000`, use the following settings:

| Option            | Value   |
| ----------------- | ------- |
| number            | `1000`  |
| duration          | `500`   |
| prefix            | `$`     |
| prefix_position   | before  |
| use_number_format | Enabled |
| Alignment         | Center  |

## 3. Grid Options

The Grid Options section controls how counter items are arranged within the widget. You can configure different layouts for different screen sizes to ensure a responsive display.

### Device Selector

The device selector provides six responsive breakpoint options, represented by icons at the top of the settings panel.

Select a device icon to configure the grid settings for the corresponding screen size.

Each breakpoint has its own settings, allowing you to customize the counter layout for desktop, laptop, tablet, and mobile devices.

### Column

Specify the number of counter cards displayed in each row.

For example, selecting **5 Columns** displays five counter items per row at the selected breakpoint.

You can reduce the number of columns on smaller screens to maintain a comfortable layout.

### Row Gutter

Control the vertical spacing between rows of counter cards.

Choose a larger gutter value to increase the distance between rows.

### Column Gutter

Control the horizontal spacing between counter cards in the same row.

Adjust this value to create more or less space between individual cards.

### Use Masonry

Enable this option to use a masonry-style grid layout.

Masonry typically arranges items of different heights to minimize empty spaces, creating a more dynamic layout.

Disable this option to maintain a conventional grid with aligned rows.

### Suggested Responsive Layout

The following configuration provides a useful starting point for a responsive counter grid:

| Device        | Suggested Columns |
| ------------- | ----------------- |
| Large Desktop | 4–5               |
| Laptop        | 3                 |
| Tablet        | 2                 |
| Mobile        | 1                 |

Adjust these values according to your content and website layout.

## 4. Content Options

The Content Options section allows you to customize the typography and text appearance of the counter content.

### Font Style Summary

The Font Style summary panel displays the current typography configuration, including:

- Font Family
- Font Size
- Line Height

When these values are set to **Inherit**, the counter follows the typography settings defined by the active theme or global styles.

### **Font Family**

Choose the font source using the available **System / Google** selector.

- **System:** Uses fonts available on the visitor's device.
- **Google:** Allows you to select a font from the Google Fonts library.

Select a font from the dropdown list after choosing the font source.

Choose **Inherit** to use the font defined by the theme.

### **Alt Font Family**

Select an alternative font family for the counter text.

The default option is **Default**.

This option can be used to apply an alternative or secondary font configured within the theme.

### **Font Weight**

Set the thickness of the counter text.

Choose an available font weight supported by the selected font family, such as Light, Regular, Bold, or Extra Bold.

### **Font Size**

Set the size of the counter text.

You can configure the font size using:

- The value input field.
- The unit selector, such as `px`.
- The slider control.
- The **Global** selector to define the responsive scope.

Use the responsive selector to specify different font sizes for different screen sizes.

### **Letter Spacing**

Control the horizontal spacing between characters.

- Positive values increase the spacing between letters.
- Negative values decrease the spacing between letters.

You can adjust the value using the input field, unit selector, or slider.

The **Global** selector allows you to define the responsive scope of this setting.

### **Line Height**

Set the vertical spacing between lines of text.

This option is particularly useful when counter content wraps onto multiple lines.

Configure the value using the input field, unit selector, and slider. You can also define its responsive scope using the **Global** selector.

### **Font Color**

Set the text color for different color modes.

- **Light:** Defines the text color in light mode.
- **Dark:** Defines the text color in dark mode.

Click the corresponding color circle to open the color picker.

A checkered circle indicates that no custom color has been selected.

### **Text Transform**

Control the capitalization of the counter text.

Available options include:

| Option         | Description                                   |
| -------------- | --------------------------------------------- |
| **Inherit**    | Follows the inherited text-transform setting. |
| **Uppercase**  | Converts all text to uppercase.               |
| **Lowercase**  | Converts all text to lowercase.               |
| **Capitalize** | Capitalizes the first letter of each word.    |

### **Font Style**

Use the available style controls to apply additional text formatting.

- **Bold:** Makes the text thicker.
- **Italic:** Displays the text in italic style.
- **Underline:** Adds an underline beneath the text.

Click each option to enable or disable the corresponding style.

## 5. Card Options

The Card Options section provides controls for customizing the appearance and behavior of individual counter cards.

### **Card Style**

Choose a predefined style for the counter card.

The default option is **Default**.

Select another available style to change the overall appearance of the card.

### **Card Size**

Set the size of the counter card.

The default option is **Default**.

Choose an available size to adjust the card's overall spacing and dimensions.

### **Border Radius**

Control the shape of the card corners.

Select an available border-radius style to define whether the corners are square, rounded, or fully rounded.

### **Rounded Size**

Specify the degree of corner rounding when **Border Radius** is set to Rounded.

Available size options may include:

- **Small:** Slightly rounded corners.
- **Medium:** Moderately rounded corners.
- **Large:** More pronounced rounded corners.

### **Enable Grid Match Height**

Enable this option to make counter cards in the same grid row maintain equal heights.

This is useful when counter items contain different amounts of content and you want to achieve a consistent grid layout.

### **Hover Transition**

Choose the transition effect applied when visitors hover over a counter card.

The transition controls how smoothly visual changes, such as shadows, appear when the mouse moves over the card.

### **Box Shadow**

Configure the shadow displayed around the counter card in its normal state.

Choose an available shadow preset to add depth or keep the card appearance flat.

### **Box Shadow Hover**

Configure the shadow displayed when visitors hover over the counter card.

Using a stronger shadow than the normal state can create a raised or lifted visual effect.

## 6. Configuration Tips

Here are some useful recommendations when configuring the Counter Widget:

- **Display business statistics:** Add multiple counter items and configure the number of columns in Grid Options.
- **Improve mobile layouts:** Reduce the column count for tablet and mobile breakpoints.
- **Highlight important numbers:** Use a larger Font Size and heavier Font Weight.
- **Display currency values:** Configure the prefix and prefix position appropriately.
- **Improve number readability:** Enable `use_number_format` when displaying large values.
- **Maintain consistent card heights:** Enable **Enable Grid Match Height**.
- **Adjust card spacing:** Customize Row Gutter and Column Gutter for each responsive breakpoint.

## **7. Troubleshooting**

| Issue                                     | Suggested Solution                                                           |
| ----------------------------------------- | ---------------------------------------------------------------------------- |
| Counter item changes are not displayed.   | Click **Apply Changes** and save or update the page.                         |
| The prefix appears in the wrong position. | Check the `prefix_position` setting.                                         |
| Large numbers are difficult to read.      | Enable `use_number_format`.                                                  |
| Counter cards have different heights.     | Enable **Enable Grid Match Height**.                                         |
| Cards are too close together.             | Increase Row Gutter or Column Gutter.                                        |
| Counter text is too large on mobile.      | Configure Font Size for the mobile breakpoint.                               |
| The selected font is not displayed.       | Check Font Family, Alt Font Family, and inherited theme typography settings. |
