---
sidebar_position: 7
---

# Updating Uniskeo

1. Back up your site (database and `moodledata`), and save your settings as a preset.
2. Install the new `local_moon.zip` first, then `theme_uniskeo.zip`, under **Site administration › Plugins › Install plugins**.
3. Upgrade the Moodle database and purge all caches.

Your layouts and settings are kept. Changes you made in files of the theme are replaced.

## What is new

See `Changelog.txt` in the package.

## Problems

| Problem | Fix |
|---|---|
| Missing dependency `local_moon` | Install `local_moon.zip` first, then the theme. |
| No demo content on a new site | Open any page once, or import it on the demo content page. |
| The demo import stops on a slow server | Run it again, it continues where it stopped, or use the command line. |
| Visitors only see the log in page | Turn off **Force users to log in**; on Moodle 5.3 also turn on **Enable Home**. |
| Styles look broken after an update | **Site administration › Development › Purge all caches**. |
