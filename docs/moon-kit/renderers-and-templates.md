---
sidebar_position: 5
---

# Renderers and Templates

Moodle only lets a theme override renderers and core templates, so the kit keeps the logic in `local_moon` and the theme adds small stubs.

## Course list

In the theme, `classes/output/core/course_renderer.php`:

```php
namespace theme_acme\output\core;

class course_renderer extends \local_moon\output\course_renderer {
}
```

It provides:
- course cards on the Courses page;
- course counts on the category bars;
- the first category level opened with its courses;
- a flat, paginated list for `/course/index.php?categoryid=N`.

## Course card

`\local_moon\output\course_card::export($course)` returns the data of one card (template `local_moon/course_card`):
- category and instructor;
- the real price from paid enrolment methods, or "Free";
- lessons (visible activities) and learners;
- the button label (Continue / View course / Enroll now).

With the theme setting `theme_<name> | demolearners = 1`, a demo site shows symbolic learner numbers that stay the same for each course.

## Blog

The blog list shows compact cards (picture, date, title, excerpt), and the entry page follows the "Single blog" design (template `local_moon/blog_entry`): picture, date, reading time, author, content, tags, share links and comments.

In the theme, `renderers.php` (loaded by Moodle) declares the blog renderer:

```php
class theme_acme_core_blog_renderer extends \local_moon\output\blog_renderer {
}
```

The [page feature](page-features) `blog_entry` uses the theme's `blogentry` Moon layout for the entry page when the theme has one. Add the [Blog – Other posts](../Widgets/blog-other-posts) widget to that layout to show other entries below.

## User menu

In the theme, `templates/core/user_action_menu_items.mustache`:

```handlebars
{{> local_moon/usermenu_items }}
```

This adds the identity card (avatar, name, email) at the top of the user menu.

## Events

Site events of the Moodle calendar are shown by the [Events widgets](../Widgets/events). The detail page of one event is `/local/moon/event.php?id=N`. It uses the theme's `event` Moon layout when there is one, otherwise the standard layout.

## Texts

Kit components read their texts with `\local_moon\output\kit_strings::get($identifier)`. A theme overrides any of them by defining the same identifier in its own language file, e.g. its address for the contact widgets:

```php
// theme/acme/lang/en/theme_acme.php
$string['contact_email'] = 'hello@acme.example';
$string['contact_map_location'] = '1 Main Street, Springfield';
$string['social_youtube'] = 'https://www.youtube.com/@acme';
```

Widget option labels follow the same rule: the theme's string first, then `local_moon`'s.
