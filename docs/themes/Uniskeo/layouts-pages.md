---
sidebar_position: 5
---

# Layouts and pages

| Page | Address |
|---|---|
| Home | `/` |
| About us | `/local/moon/page.php?id=about` |
| Pricing | `/local/moon/page.php?id=pricing` |
| Instructors | `/local/moon/page.php?id=instructors` |
| Questions and answers | `/local/moon/page.php?id=faq` |
| Events | `/local/moon/page.php?id=events` |
| Contact | `/local/moon/page.php?id=contact` |
| Blog | `/blog/` |

## Edit a page

Open the theme panel, then **Layouts**, choose a layout, edit its sections, columns and widgets, and click **Save**. Header and footer are sub layouts shared by the pages.

![List of layouts](img/uniskeo-layouts.jpg)

How sections, rows and widgets work is described in the Layout Builder chapter of this documentation.

## Photo in a frame

The pictures of people at the head of the home page and in the newsletter block above the footer are made for cut-outs (PNG or WebP with a transparent background). You can use normal photos instead.

1. Edit the **Image** widget with the picture: the head of the home page is in the layout **Uniskeo - Home**, the newsletter block is in the sub layout of the footer.
2. Choose your photo.
3. Set **Kind of picture** to **Photo in a frame**.
4. Use **Part of the photo that stays in the frame** to move the view, then save.

On phones and tablets the head of the home page shows no picture.

## Log in page

The drawing on the log in page is a picture of the layout **Log in**, with one version for light mode, one for dark mode and a small one for phones. It keeps its own colours when you change the main colour: replace it there with your own picture.

## Contact form

Messages go to the **Support contact** (**Site administration › Server › Support contact**). The site needs working outgoing mail and a valid **No-reply address**.

## Events

The Events page lists the upcoming **site** events of the Moodle calendar. The first picture in the description becomes the picture of the event.

## Prices on the Pricing page

The plans of the Pricing page are examples. Edit them in the layout of that page. The page does not take payments: course prices come from the enrolment methods of your courses.

## Map and video

Google Maps and YouTube are loaded only after a visitor clicks them.
