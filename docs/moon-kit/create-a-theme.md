---
sidebar_position: 2
---

# Create a Theme

Moon Framework comes with a command line tool that writes a new Moon Kit based theme.

```bash
php local/moon/cli/create_theme.php --name=acme --fullname="Acme Academy" [--from=moon]
```

| Option | Description |
|---|---|
| `--name` | Theme name: lowercase letters, digits and underscores. `acme` creates `theme_acme`. |
| `--fullname` | Human readable name, e.g. `"Acme Academy"`. |
| `--from` | Theme whose Moon layouts and presets are copied (default: `moon`). Use `--from=unilearn` to start from UniLearn's pages, or `none` to skip. |

Then go to **Site administration > Notifications** to install the theme, and choose it in the theme selector.

## What the generator writes

- `version.php`, `config.php` (parents: `boost`, `moon`), `lib.php`, language file.
- `scss/_tokens.scss`: the brand values of the [design tokens](design-tokens).
- `scss/style.scss`: styles that only this theme needs.
- Stubs for the course renderer and the user menu template (see [Renderers and templates](renderers-and-templates)).
- `page_init` that turns on all [page features](page-features).
- `moon/`: the Moon layouts and presets copied from the `--from` theme.

## After generating

1. Put the brand colours in `theme/acme/scss/_tokens.scss`.
2. To use the blog pages of the kit, add the blog renderer stub (see [Renderers and templates](renderers-and-templates#blog)).
3. To use the blog entry and event detail designs, add Moon layouts named `blogentry` and `event` to the theme (the kit uses them when they exist).
4. Build the pages in the Moon layout builder with the kit [widgets](/category/widgets).
5. After changing `version.php`, `db/` files or element types in layouts, run the Moodle upgrade.

:::tip
Values in `_tokens.scss` must be plain values (`#5b2bd6`, `12px`): Bootstrap variables are not defined yet when the tokens are read.
:::
