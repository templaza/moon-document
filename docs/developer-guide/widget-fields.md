---
sidebar_position: 2
---

# Widget Settings Fields

The settings dialog of a widget is built from the fields you add in `set_fields()` of its `config.php` (see [Create a Widget](./create-a-widget.md)). This page lists the field types you can use and how to read their values in `render.php`.

## Tabs and groups

Every widget starts with the built-in tabs **General**, **Design**, **Animation** and **Visibility**. Their keys are `general-settings`, `design-settings`, `animation-settings` and `visibility-settings`.

* `set_field_set('general-settings')` chooses the tab that the next `add_field()` calls go to. Most widgets only add fields to the General tab.
* A field of type `group` creates a collapsible group in the tab. Other fields join it with `'group' => '<group key>'`. The General tab already has a group named `general`.

```php
$this->set_field_set('general-settings');

// A new group in the General tab.
$this->add_field('badge_styles', [
    'type'  => 'group',
    'label' => 'widget_styles',
]);

$this->add_field('badge_padding', [
    'group' => 'badge_styles',
    'type'  => 'spacing',
    'label' => 'padding',
]);
```

## Common keys

| Key | Description |
| --- | --- |
| `type` | The field type, see below. |
| `label` | Language string identifier of the label. |
| `description` | Language string identifier of the help text shown under the field. |
| `default` | The value used until the administrator changes it. |
| `group` | The group the field belongs to. |
| `options` | For `list`, `radio` and `multiselect`: an array of `value => label string`. |
| `attributes` | Extra settings of the field type (see the table below). |
| `conditions` | Shows the field only when the condition is true (see [Show and hide fields](#show-and-hide-fields)). |

## Field types

| Type | What it shows | Useful `attributes` | Value in `render.php` |
| --- | --- | --- | --- |
| `text` | A one-line text box. | `hint`: placeholder text. | String. |
| `textarea` | A multi-line text box. | `code`: a language such as `scss` or `html` turns it into a code editor. | String. |
| `editor` | A rich text editor. | | HTML string. |
| `list` | A drop-down list. | | The selected value. |
| `multiselect` | A list where several values can be picked. | | JSON array of objects with a `value` key (or an array). |
| `radio` | Buttons to pick one option. | `role`: `switch` shows an on/off switch (values `1` and `0`); `image` shows the options as images. | The selected value. |
| `range` | A slider with a number box. | `min`, `max`, `step`, `postfix` (unit, or several units separated by `\|`, for example `px\|vh`), `responsive` (`true` for a value per device). | A number, or a JSON object per device when `responsive` is `true`. |
| `color` | A color picker. | | JSON with a `light` and a `dark` value. Read it with `style::get_color()`. |
| `gradient` | A gradient editor. | | JSON. Read it with `style::get_gradient_value()`. |
| `media` | A media picker for files of the Moon media library. | `media`: `images` or `videos`. | The URL of the file. |
| `icons` | A Font Awesome icon picker. | | The icon CSS class, for example `fas fa-star`. |
| `spacing` | Top, right, bottom and left values per device. | | JSON. Apply it with `style::set_spacing_style($style, $value, 'padding')` (or `'margin'`, `'radius'`). |
| `border` | Border width, style and color. | | JSON. Apply it with `style::add_border_style($selector, $value)`. |
| `typography` | Font family, size, weight, line height, letter spacing, transform and color. | `options`: which pickers to show (copy them from an existing widget). | JSON. Apply it with `style::render_typography($selector, $value)`. |
| `subform` | A list of items, each with its own fields (like the items of a list or slider). | `form`: the JSON of a `form` built from the item fields. | JSON. Read it with `new sub_form($value)`. |
| `heading` | A heading with a description, to explain the next fields. | | None. |
| `divider` | A horizontal line. | | None. |

Moon's own settings use a few more types (`animations`, `fromto`, `regions`, `preloaders`…) for special cases. Look at `local/moon/classes/library/helper/constants.php` if you need one of them.

## Show and hide fields

`conditions` takes an expression with the keys of other fields in square brackets. You can combine checks with `AND` and `OR` and use parentheses.

```php
$this->add_field('badge_link', [
    'group'      => 'general',
    'type'       => 'text',
    'label'      => 'link_url',
    'conditions' => "[use_link]==1",
]);

$this->add_field('badge_gradient', [
    'group'      => 'general',
    'type'       => 'gradient',
    'label'      => 'gradient',
    'conditions' => "[background_type]=='gradient' AND [use_link]==1",
]);
```

A hidden field keeps its value; it is only hidden in the dialog. Check the controlling field in `render.php` as well.

## Item lists (subform)

To let administrators add several items, declare the item fields in a `form` and pass its JSON to a `subform` field:

```php
use local_moon\library\helper\form;

$items = [
    'general-settings' => [
        'label'  => 'general',
        'fields' => [
            'title' => [
                'type'  => 'text',
                'label' => 'title',
            ],
            'icon' => [
                'type'  => 'icons',
                'label' => 'icon',
            ],
        ],
    ],
];
$repeater = new form('subform', ['formsource' => $items, 'formtype' => 'string']);

$this->add_field('badges', [
    'group'      => 'general',
    'type'       => 'subform',
    'label'      => 'items',
    'attributes' => [
        'form' => $repeater->render_json('subform'),
    ],
]);
```

In `render.php`, loop over the items:

```php
use local_moon\library\helper\sub_form;

$badges = new sub_form($this->params->get('badges', ''));
foreach ($badges->data as $item) {
    $title = $item->params->get('title', '');
    $icon = $item->params->get('icon', '');
    // $item->id is a unique ID you can use in CSS selectors.
}
```

## Styles from settings

Use the style builders of the element so the CSS only applies to this widget, and so dark mode values are output correctly:

```php
use local_moon\library\helper\style;

$padding = $this->params->get('badge_padding', '');
style::set_spacing_style($this->style->child('.course-badge'), $padding, 'padding');

$font = $this->params->get('badge_font', '');
if (!empty($font)) {
    style::render_typography('#' . $this->id . ' .course-badge', $font, null, $this->is_root);
}
```
