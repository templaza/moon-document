---
sidebar_position: 1
---

# Button

The **Button Widget** in Moon Framework allows you to create stylish, customizable buttons that link to internal or external pages. You can also configure icons, styles and sizes, per button or for the whole group.

## 1. Add the widget to a layout

To add a Button Widget to your layout:

1. Open the **Moon Layout Builder**.
2. Open an existing layout or create a new one.
3. Select the **Section**, **Row**, and **Column** where you want to place the button widget.
4. Click **Add Element**.
5. Select **Button** (in the **Utility** widgets).
6. Open the Button Widget settings.
7. Configure the content and design options.
8. Click **Save changes**.

## 2. General Settings

![button-widget-general.png](img/button-widget-general.png)

Click on the Add Item button to add a new button

![button-widget-add-item.png](img/button-widget-add-item.png)

### Title
- This is the visible label of the button.

### Link
- The URL the button will point to.
- You can use any internal or external link (e.g., `https://moonframe.work/`).

### Link Target
- Shown when a link is set. Choose how the link opens:
    - **Default**: Follows the normal behavior.
    - **New Window**: Opens in a new window/tab.
    - **Parent Frame**: Opens in the parent frame.
    - **Full body of the window**: Opens in the full window.

### Icon
- Add an icon next to the button label.
- You can choose from the Font Awesome icon library.

### Icon Position
- Shown when an icon is set. **first** places the icon before the label, **last** after it.

### Style
- Choose from the Bootstrap button styles: Primary (default), Secondary, Success, Danger, Warning, Info, Light, Dark, Link, Text, or **Custom**.
- With **Custom**, switch between **Color** and **Color Hover** to set the **Color**, **Color Hover**, **Background Color** and **Background Hover Color** of this button.

### Outline Button

- Toggle an outline style.

### Button Size
- The size of this button: Default, Large, Small or Custom. With **Custom**, set its **Padding**.

### Font Style

- Configure the font style of the button text.

## 3. Widget Styles

![button-widget-style.png](img/button-widget-style.png)

### Button Group

- Toggle to group multiple buttons together for aligned display.

### Button Size
- The size of all buttons: Default, Large (`btn-lg`), Small (`btn-sm`) or Custom.
- With **Custom**, you can set the **Font Style** and the **Padding** of the buttons.

### Border Radius
- Choose from:
    - Rounded (default)
    - Square (`rounded-0`)
    - Circle (`rounded-pill`)

### Gutter

- Adjust the spacing between buttons: Small, Medium, Large (default), X-Large or 2X-Large. Only shown when **Button Group** is off, because grouped buttons touch each other.

 