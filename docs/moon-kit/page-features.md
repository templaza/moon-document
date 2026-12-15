---
sidebar_position: 6
---

# Page Features

Page features are small fixes and behaviours for Moodle pages that Moon layouts need. A theme turns them on in its `page_init` callback:

```php
// theme/acme/lib.php
function theme_acme_page_init(moodle_page $page) {
    \local_moon\library\features::page_init($page, \local_moon\library\features::ALL);
}
```

Or list only the ones you want:

```php
use local_moon\library\features;

features::page_init($page, [features::BOOST_LOADER, features::ADMIN_LAYOUT, features::BLOG_ENTRY]);
```

| Feature | What it does |
|---|---|
| `boost_loader` | Loads `theme_boost/loader` (combobox menus, help popovers, tooltips), which Moon layouts do not load |
| `admin_layout` | Management pages use the "admin" layout: course tabs, site home settings, site reports, question and content banks, activity tabs |
| `section_secondary_nav` | The single section page gets the course secondary menu |
| `editmode_in_header` | Edit mode switch in the header on screens ≥ 992px, kept before the light/dark switch |
| `usermenu_email` | Email in the user menu identity card |
| `moremenu_active_fix` | Correct highlighted item when menu items overflow into "More" |
| `moremenu_relayout` | Recalculates the menu overflow when fonts load or the header width changes |
| `signin_label` | "Sign in" instead of "Log in" for guests |
| `colormode_in_drawer` | Light/dark switch at the end of the mobile menu below 992px |
| `blog_page_size` | Blog list shows 9 entries per page (3 × 3 grid) unless the user chose a page size |
| `blog_entry` | Blog entry page: the `blogentry` layout (if the theme has it), site blog breadcrumb, Open Graph / X card tags for sharing, card motion |
| `event_detail_menu` | Event detail page: highlights the menu item of the Events page |
