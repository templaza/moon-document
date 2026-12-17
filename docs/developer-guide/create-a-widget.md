---
sidebar_position: 1
---

# Create a Widget

A widget (also called an *element*) is a block that site administrators can add to a layout with **Add Element** in the Layout Builder. Moon Framework ships many widgets, and you can add your own, either in a theme or in Moon Framework itself.

## Where widgets live

Moon looks for widgets in two folders:

| Folder | Use it for |
| --- | --- |
| `local/moon/elements/<name>/` | Widgets that are part of Moon Framework. |
| `theme/<your_theme>/elements/<name>/` | Widgets of a Moon based theme. They are only available when that theme is active. |

`<name>` is the widget type: lowercase letters, digits and underscores, for example `course_badge`.

A theme can also **override** a Moon widget: if `theme/<your_theme>/elements/<name>/` has the same name as a folder in `local/moon/elements/`, Moon uses the theme's `config.php` and `render.php` instead of its own.

## The files of a widget

Each widget folder contains two files:

```text
elements/
└── course_badge/
    ├── config.php   the widget information and its settings form
    └── render.php   the HTML output on the page
```

### config.php

`config.php` declares a class named `moon_element_<name>` that extends `local_moon\library\helper\moon_element`. The constructor gives the information shown in **Add Element**; `set_fields()` adds the settings.

```php
<?php
// This file is part of Moodle - https://moodle.org/
// ... GPL header ...

/**
 * Course badge widget: settings.
 *
 * @package   theme_mytheme
 * @copyright 2026 Your Name
 * @license   https://www.gnu.org/licenses/gpl-3.0.html GNU GPL v3 or later
 */

defined('MOODLE_INTERNAL') || die();

use local_moon\library\helper\moon_element;

/**
 * Course badge widget.
 */
class moon_element_course_badge extends moon_element {
    /**
     * Widget information.
     */
    public function __construct() {
        parent::__construct([
            'name'         => 'course_badge',
            'title'        => 'Course badge',
            'description'  => 'A small badge with a label and a link',
            'icon'         => 'as-icon as-icon-tag',
            'category'     => 'utility',
            'element_type' => 'widget',
        ]);
    }

    /**
     * Settings form.
     */
    public function set_fields(): void {
        // Add the following fields to the General tab.
        $this->set_field_set('general-settings');

        $this->add_field('badge_text', [
            'group'   => 'general',
            'type'    => 'text',
            'label'   => 'badge_text',
            'default' => 'New',
        ]);
        $this->add_field('badge_link', [
            'group' => 'general',
            'type'  => 'text',
            'label' => 'link',
        ]);
        $this->add_field('badge_color', [
            'group' => 'general',
            'type'  => 'color',
            'label' => 'background_color',
        ]);
    }
}
```

| Key | Description |
| --- | --- |
| `name` | The widget type. Must match the folder name. |
| `title` | The name shown in **Add Element**. |
| `description` | A short description shown in **Add Element**. |
| `icon` | The icon CSS class shown in **Add Element**. |
| `category` | One or more categories, separated by commas, for example `media,utility`. Moon uses `typography`, `media`, `utility`, `Course`, `Blog`, `Events`, `Contact` and `Content`. |
| `element_type` | `widget` for a normal widget. Moon's own page parts (header, main content, blocks…) use `system`. |
| `multiple` | Optional, default `true`. Set it to `false` if the widget may only be added once to a layout. |

Read [Widget Settings Fields](./widget-fields.md) for all field types and options.

### render.php

`render.php` is included when the page is displayed. Inside it, `$this` is the element being rendered:

| Variable | What it is |
| --- | --- |
| `$this->params` | The saved settings. Read a value with `$this->params->get('field_name', 'default')`. |
| `$this->id` | The unique HTML ID of the element. |
| `$this->style` | A style builder for the light color mode. Styles you add are output for this element only. |
| `$this->style_dark` | The same for the dark color mode. |

Anything you `echo` is placed inside the element's wrapper, which already handles the **Design**, **Animation** and **Visibility** tabs.

```php
<?php
// ... GPL header and docblock ...

defined('MOODLE_INTERNAL') || die();

use local_moon\library\helper\style;

$params = $this->params;
$text = $params->get('badge_text', '');
if ($text === '') {
    return;
}
$link = $params->get('badge_link', '');

// Colors are stored with a light and a dark value.
$color = style::get_color($params->get('badge_color', ''));
if (!empty($color['light'])) {
    $this->style->child('.course-badge')->add_css('background-color', $color['light']);
    $this->style_dark->child('.course-badge')->add_css('background-color', $color['dark']);
}

$badge = \html_writer::span(s($text), 'course-badge badge');
echo $link ? \html_writer::link(new \moodle_url($link), $badge) : $badge;
```

Escape what you output with Moodle functions such as `s()`, `format_string()` or `format_text()`, as in any Moodle code.

## Language strings

Labels, descriptions and option texts are language string identifiers. Moon looks them up in this order:

1. The language file of the active theme (`theme/<your_theme>/lang/en/theme_<your_theme>.php`).
2. The language file of Moon Framework (`local/moon/lang/en/local_moon.php`).

If no string is found, the identifier itself is shown. In the example above, `link` and `background_color` already exist in Moon, so only `badge_text` must be added to your theme:

```php
$string['badge_text'] = 'Badge text';
```

## Make the widget appear

1. Copy the folder to `theme/<your_theme>/elements/` (or `local/moon/elements/`).
2. Purge the Moodle caches (**Site administration → Development → Purge caches**). If you changed the theme's language file, the caches must be purged too.
3. Open the Layout Builder, click **Add Element** and find your widget in its category.

## Tips

- Start from an existing widget of a similar kind in `local/moon/elements/` and adapt it.
- Do not use the class `moon-<name>` (with `_` written as `-`, e.g. `moon-section-heading` for `section_heading`) for the root of your HTML: the Layout Builder already uses it on the wrapper of every widget (see [Shared Styles](../moon-kit/shared-styles.md)).
- Put the CSS of your widget in your theme's SCSS, and use `$this->style` only for values that come from the settings.
