---
sidebar_position: 0
---

# Moodle Page Elements

Besides widgets, the Layout Builder has **system elements**. They place the parts of a Moodle page (header, content, blocks, navigation) in your layout, so you decide where each part appears. You find them under **Add Element**.

:::caution
Every layout used for Moodle pages must contain the **Main Content** element. Without it, course pages, activities and forms show no content.
:::

| Element | What it shows | Settings in the General tab |
| --- | --- | --- |
| **Header** | The site header: logo, main menu, user menu, notifications and header blocks. Its look is set in the theme settings, see [Header Modes](../header/header-modes.md) and [Logo Options](../header/logo-options.md). | Title only. |
| **Main Content** | The main content of the current Moodle page (course, activity, form, dashboard…). | Title only. |
| **Blocks** | The Moodle blocks of a block region. | **Select Region**: the block region to show. |
| **Menu** | A Moodle navigation menu. | **Menu Type**: **Primary** (the main site navigation) or **Secondary** (the tabs of a course or of a settings page, shown when the page has them). Default **Secondary**. |
| **Breadcrumb** | The page title and the breadcrumb trail. | **Show in Admin**: show it to site administrators too. **Show Heading**: show the page title (with its **Font Style**). **Show Page Button**: show the button Moodle adds to some pages (for example to edit a page). **Content Options → Font Style**: typography of the breadcrumb. |
| **Full Header** | The standard Moodle page header, with the page heading and the header actions (for example **Bulk actions** on course pages). | **Show admin only**: when on (default), only site administrators see it. Turn it off when teachers need the header actions. |
| **Activity Header** | The header of an activity: its title, completion conditions and dates. | **Enable Heading Title**: also show the activity title. |
| **Activity Navigation** | The links to the previous and next activity of the course. | Title only. |
| **Course Content Header** / **Course Content Footer** | The areas Moodle and plugins use above and below the course content (for example notifications). | Title only. |

All system elements also have the **Design**, **Animation** and **Visibility** tabs. See [Layout Builder](../layout-builder/layout-builder.md#element-settings).
