---
sidebar_position: 4
---

# Shared Styles

The kit styles live in `local/moon/scss/kit/` and are compiled into every Moon Kit theme, before the theme's own `style.scss`.

| File | Content |
|---|---|
| `_tokens.scss` | [Design tokens](design-tokens) and their CSS custom properties |
| `_moodle-ui.scss` | Moodle pages: forms, autocomplete, Edit mode switch, buttons, course secondary menu, management pages, restore tables, banners, Courses / Profile / Calendar pages, dark mode |
| `_course-card.scss` | Course card (`.moon-course-card__*`), course list wrapper, category bars and counts |
| `_usermenu.scss` | User menu and its identity card (`.moon-usermenu-head__*`) |
| `_header.scss` | Light/dark row of the mobile menu (`.moon-drawer-colormode`) |
| `_motion.scss` | Keyframes and classes of the [motion](motion) effects |
| `_blog.scss` | Blog list: compact entry cards (`.moon-post-card*`), date label, pagination |
| `_events.scss` | Events grid, event detail page, shared share links (`.moon-share`) and section heading with "View all" (`.moon-related-head`) |
| `_blog-entry.scss` | Blog entry page (`.moon-blog-entry__*`), comments, "Other posts" |
| `_content.scss` | Contact info, contact map, logo strip, featured courses grid |
| `_blocks.scss` | Statistics band, team members, pricing plans, shared block heading (`.moon-block-head`) and decorations (`.moon-shape`) |

## Class names

- Classes of kit components start with `moon-`.
- The layout builder wraps every widget in `div.moon-<element-type>` (underscores become hyphens, e.g. `contact_info` → `.moon-contact-info`). Templates of widgets must **not** use that class for their own root element, or the styles apply twice. The kit uses other names for its roots (`.moon-contact-block`, `.moon-events-list`, `.moon-course-grid`…).
- Do not reuse class names of Moon's own elements, such as `.moon-logo` (header logo).

## Theme styles

A theme adds only what its design needs in `scss/style.scss`, for example rules for its own layout sections. Rules there come after the kit, so they win at the same specificity.
