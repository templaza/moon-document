---
sidebar_position: 2
---

# Installation and demo content

Back up your site (database and `moodledata`) before you install or update plugins.

## Files in the package

```
Unibluvo-v<version>/
  1-Plugins/local_moon.zip       Moon Framework (install first)
  1-Plugins/theme_unibluvo.zip    Unibluvo theme
  2-Documentation/
  Licensing.txt
  Credits.txt
  Changelog.txt
```

The file you download from ThemeForest is not a plugin. Unzip it first.

## Install the plugins

1. Log in as an administrator.
2. Go to **Site administration › Plugins › Install plugins**.
3. Upload `local_moon.zip` and click **Install plugin from the ZIP file**.
4. On the **Validation** page click **Continue**. On the **Server checks** page scroll down and click **Continue** again.
5. Click **Upgrade Moodle database now**. If a **New settings** page follows, click **Save changes**.
6. Do steps 2 to 5 with `theme_unibluvo.zip`. On a new site the **New settings** page can also list External database, LDAP and Shibboleth, because the demo content adds profile fields. You do not need to change them: click **Save changes**.

![Plugin installer](img/unibluvo-install-plugin.jpg)

If the upload fails, raise `upload_max_filesize` and `post_max_size` in `php.ini` to 32M or more, or extract the zips on the server: `moon` goes to `local/moon` and `unibluvo` to `theme/unibluvo` (on Moodle 5.1 and later: `public/local/moon` and `public/theme/unibluvo`). Then open **Site administration › Notifications**.

## Choose the theme

* **New site without courses:** Unibluvo becomes the site theme and imports its demo content on the first page you open. While you are logged in as an administrator, the site address can open your empty Dashboard: click **Home** in the menu to see the home page.
* **Site with courses:** Unibluvo adds no content. Go to **Site administration › Appearance › Themes** and choose Unibluvo.

## Demo content

1. Go to **Site administration › Appearance › Themes › Unibluvo demo content**.
2. Choose the options. **Also apply the demo site settings** replaces menus and changes what visitors can see, so read the text below the box before you tick it.
3. Click **Import demo content**.

![Demo content page](img/unibluvo-demo-content.jpg)

From the command line, in the Moodle folder:

```bash
php theme/unibluvo/cli/import_demo.php --settings --theme
php theme/unibluvo/cli/import_demo.php --help
```

The import only adds content. Running it again skips what is already there.

### Remove the demo content

Use the remove button on the same page. It deletes the unused demo content and restores the settings. Courses with learners, content you edited and your own content stay.

If blog entries were closed to visitors before the import, the **Blog** link asks visitors to log in again. Change this under **Site administration › Appearance › Blog**, or remove the link from the menu.
