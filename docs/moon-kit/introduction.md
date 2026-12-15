---
sidebar_position: 1
---

# Introduction

The **Moon Kit** is the shared layer of Moon Framework (`local_moon`) for Moon based themes. A theme only declares its brand (colours, logo, layouts and their content). It gets everything else from `local_moon`:

- the styles of Moodle's own pages;
- the course list and course cards;
- the user menu;
- the blog list and blog entry pages;
- the events pages;
- page behaviour fixes and the motion effects;
- a set of ready-made widgets.

A fix made in the kit reaches every theme at once.

The UniLearn theme was the first theme built this way: most parts of the kit were extracted from it.

## Layers

```
local_moon (framework, shared)
  scss/kit/            design tokens + shared styles
  classes/output/      course card, course renderer, blog renderer, events, content blocks
  classes/library/     features (opt-in page behaviour), motion
  elements/            widgets for the layout builder
  templates/           course card, user menu, blog, events, widgets
  event.php            event detail page
  cli/create_theme.php theme generator

theme_xxx (brand, thin)
  scss/_tokens.scss    brand values of the tokens
  scss/style.scss      brand-only styles
  moon/                Moon layouts and presets (with the page content)
  stubs                course renderer, blog renderer, user menu template, page_init, SCSS callback
```

Moodle only lets themes override renderers and core templates. So the logic lives in `local_moon`, and the theme keeps one-line stubs that extend or include it.

## In this section

- [Create a theme](create-a-theme): generate a new theme with the CLI.
- [Design tokens](design-tokens): the colours, radii and shadows a theme can set.
- [Shared styles](shared-styles): what the kit styles and the class naming rules.
- [Renderers and templates](renderers-and-templates): course list, blog, user menu, events and texts.
- [Page features](page-features): opt-in fixes and behaviour for Moodle pages.
- [Motion](motion): scroll and page-load effects.

The widgets of the kit (events, blog, contact, logo strip, featured courses, statistics, team, pricing) are described in [Widgets](/category/widgets).
