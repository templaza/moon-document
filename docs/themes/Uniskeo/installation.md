---
sidebar_position: 2
---

# Installation and demo content

Back up your site (database and `moodledata`) before you install or update plugins.

## Requirements

Moodle 5.1 to 5.3 on a server that meets this table. Moon Framework is included in the package.

| Moodle | PHP | MariaDB | MySQL | PostgreSQL |
|---|---|---|---|---|
| 5.1 | 8.2 or higher | 10.11 or higher | 8.4 or higher | 15 or higher |
| 5.2 | 8.3 or higher | 10.11 or higher | 8.4 or higher | 16 or higher |
| 5.3 | 8.3 or higher | 11.4 or higher | 8.4 or higher | 17 or higher |

PHP also needs the setting `max_input_vars` at 5000 or more.

## You do not have Moodle yet?

Uniskeo is a theme for Moodle, so you need a working Moodle site first. Moodle itself is free. Your web hosting must meet the requirements above. Choose one of these ways:

- **Installer of your hosting.** Many hosting control panels have an installer such as Softaculous or Installatron that sets up Moodle in a few clicks. Check that the version it offers is 5.1 to 5.3.
- **Ask your hosting provider** to install Moodle 5.1 to 5.3 for you.
- **Install it yourself** with the official guide: [https://docs.moodle.org/en/Installing_Moodle](https://docs.moodle.org/en/Installing_Moodle). Download Moodle from [https://download.moodle.org](https://download.moodle.org).

When you can log in to your new site as an administrator, continue with the installation below.

## Files in the package

```
Uniskeo-v<version>/
  1-Plugins/local_moon.zip       Moon Framework (install first)
  1-Plugins/theme_uniskeo.zip    Uniskeo theme
  2-Documentation/
  Licensing.txt
  Credits.txt
  Changelog.txt
```

The file you download from ThemeForest is not a plugin. Unzip it first.

## Install the plugins

1. Log in as an administrator.
2. Go to **Site administration › Plugins › Install plugins**.
3. Choose `local_moon.zip` in **ZIP package** and click **Install plugin from the ZIP file**.
4. Click **Continue** below the validation, then **Continue** again at the end of the page with the server checks, then **Upgrade Moodle database now** and **Continue**.
5. Do the same with `theme_uniskeo.zip`.
6. Moodle may show a page **New settings**, also with settings of Moodle that you do not use: keep the values and click **Save changes**.

![Plugin installer](img/uniskeo-install-plugin.jpg)

If the upload fails, raise `upload_max_filesize` and `post_max_size` in `php.ini` to 32M or more, or extract the zips on the server: `moon` goes to `local/moon` and `uniskeo` to `theme/uniskeo` (on Moodle 5.1 and later: `public/local/moon` and `public/theme/uniskeo`). Then open **Site administration › Notifications**.

## Choose the theme

* **New site without courses:** Uniskeo becomes the site theme and imports its demo content on the first page you open. As administrator, Moodle may take you to the **Dashboard**, which is still empty: click **Home** in the menu to see the demo home page.
* **Site with courses:** Uniskeo adds no content. Go to **Site administration › Appearance › Themes** and choose Uniskeo.

## Demo content

The demo content has 7 course categories, 21 courses, teachers, 9 events and 9 blog entries. Its pictures are plain placeholders.

1. Go to **Site administration › Appearance › Themes › Uniskeo demo content**.
2. Choose the options. **Also apply the demo site settings** replaces menus and changes what visitors can see, so read the text below the box before you tick it.
3. Click **Import demo content**.

![Demo content page](img/uniskeo-demo-content.jpg)

From the command line, in the Moodle folder:

```bash
php theme/uniskeo/cli/import_demo.php --settings --theme
php theme/uniskeo/cli/import_demo.php --help
```

The import only adds content. Running it again skips what is already there.

### Remove the demo content

Use the remove button on the same page. It deletes the unused demo content and restores the settings. Courses with learners, content you edited and your own content stay.

If blog entries were closed to visitors before the import, the **Blog** link asks visitors to log in again. Change this under **Site administration › Appearance › Blog**, or remove the link from the menu.
