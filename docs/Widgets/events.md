---
sidebar_position: 9
---

# Events Widgets

Four widgets show the **Site events** of the Moodle calendar: a grid for the Events page, and the parts of the event detail page.

## 1. Create events

Events are ordinary Moodle calendar events of type **Site**:

1. Go to **Calendar** and click **New event**.
2. Set **Type of event** to **Site**.
3. Fill in the event:
   - **Event name**: the title.
   - **Date** and **Duration**: the start and end time.
   - **Location**: the venue (also used for the map on the detail page).
   - **Description**: the text of the detail page. The first picture in the description is the event picture. Lines such as `Seats: 850` and `Phone: 1-700-345-6789` are shown as seats and phone (the lines themselves are hidden on the detail page).
4. Click **Save**.

Administrators see a "Manage events" link below the grid.

## 2. Events – Events grid

Shows the events as cards (picture, name, venue, time, seats, phone, "Read more" button) in a 3 / 2 / 1 column grid.

| Option | Description |
|---|---|
| **Show** | Upcoming and ongoing events (soonest first), or all events (newest first) |
| **Events per page** | Number of cards per page |
| **Show pagination** | Page links below the grid when there are more events |
| **Button text** | Text of the card button (empty: "Read more") |
| **Default image** | Picture for events without a picture in their description |

The button opens the event detail page `/local/moon/event.php?id=…`.

## 3. Event detail page

The detail page uses the theme's **event** Moon layout. Add these widgets to it:

- **Events – Event detail** (left column): picture, title, author, category, reading time, publish date, description, share links. Options: button text and default image.
- **Events – Event info sidebar** (right column): map of the venue, countdown to the start ("Happening now" / "Ended" afterwards), Join button, venue, time, seats and phone.
- **Events – Other events** (below): the next upcoming events as cards, with a "View all events" link. Option: number of events (0 = none).

These widgets only show content on the event detail page.
