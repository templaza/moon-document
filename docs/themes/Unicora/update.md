---
sidebar_position: 7
---

# Updating Unicora

1. Back up your site (database and `moodledata`), and save your settings as a preset.
2. Install the new `local_moon.zip` first, then `theme_unicora.zip`, under **Site administration › Plugins › Install plugins**.
3. Upgrade the Moodle database and purge all caches.

Your layouts and settings are kept. Changes you made in files of the theme are replaced.

## What is new in 1.6.1

* A header logo you upload is shown, and colours and fonts you choose are used on every page, also in dark mode.
* Saving the theme settings no longer turns headings into Arial. Sites that already saved get the fonts of the theme back with the upgrade.
* A course that nobody can join by themselves shows no price, and the enrolment page opens at its form.
* Portrait photos on My courses and on the log in page keep the face in view.
* Course cards on the dashboard and My courses have a larger photo and name.
* Phones: opening the menu no longer jumps to the top of the page.
* Fixes for dark mode, Moodle in a subfolder and the links left after removing the demo content.

## What is new in 1.6.0

* New Courses page with search, sorting and filters, and a course page that visitors can open.
* New learning page with progress and the next lesson.
* "Photo in a frame" for normal photos.
* Better spacing, dark mode and phone layouts.
* Moodle 5.0 to 5.3.

If you wrote your own CSS for the cards: the classes `uc-course`, `uc-event`, `uc-post` and `uc-go` are now `tk-course`, `tk-event`, `tk-post` and `tk-go`.

## Problems

| Problem | Fix |
|---|---|
| Missing dependency `local_moon` | Install `local_moon.zip` first, then the theme. |
| No demo content on a new site | Open any page once, or import it on the demo content page. |
| The demo import stops on a slow server | Run it again, it continues where it stopped, or use the command line. |
| Visitors only see the log in page | Turn off **Force users to log in**; on Moodle 5.3 also turn on **Enable Home**. |
| Styles look broken after an update | **Site administration › Development › Purge all caches**. |
