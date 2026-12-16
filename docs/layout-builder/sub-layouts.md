---
sidebar_position: 3
---

# Sub Layouts

The Sub Layouts feature in the Moon Framework allows you to create reusable layout components that can be easily integrated into different sections of your Moodle site. This feature enhances modularity and consistency across your site.

## Origin of the idea

Sometimes you will encounter annoying problems with editing sections such as the footer of the layout on those styles. Repeating the same work on many styles will make us annoyed. That is why Sub-Layouts were born to solve this problem.

Basically, Sub-Layout plays a role like a whole section. It helps admins to reuse a layout section in different layouts without having to repeat the work of creating same layouts.

## How to Create a Sub Layout

To create sub-layouts, go to:

- Log in Site Administrator (enable editing) > Appearance > Themes > Edit Moon theme's settings
- Go to the `Layout` → `Sub Layouts` tab.
- Click the `New Layout` button.

![moon-sub-layout-save.png](img/moon-sub-layout-save.png)


## How to Use a Sub Layout

To use Sub-Layout. Switch to Layout > Layout.

Add Element >> Select `Sublayout` tab >> Select a `sublayout`. You can see it appear

![moon-choose-sublayout.png](img/moon-choose-sublayout.png)
> Choose a sub-layout from the library

![moon-insert-sublayout.png](img/moon-insert-sublayout.png)

## How to Edit a Sub Layout

If you want to edit sub-layouts. Go back to Layout >> `Sub Layouts` >> Click to title of each sub-layout. 

Edit your sub-layout and save it again. Then go to Frontend to see the result.

:::note
A sub layout element placed in a layout has no **Edit Element** button: its content belongs to the sub layout, not to the layout that uses it. Always edit it in the `Sub Layouts` tab. Every layout that uses the sub layout shows your changes.
:::



## Summary

Basically, a sub-layout is created to help admins reuse a layout section in different layouts without having to repeat the work of creating layouts again and again.