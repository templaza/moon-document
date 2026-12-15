---
sidebar_position: 12
---

# Contact Map Widget

The **Contact map** widget shows a full-width Google map in grey tones with a pin in the theme colour, in the site language. In dark mode the map is inverted to match.

| Option | Description |
|---|---|
| **Address shown on the map** | Address to search for |
| **Coordinates** | `latitude,longitude` for the map centre (optional). With coordinates, Google's address card and red pin are hidden |
| **Zoom** | Zoom level from 3 to 20 (default 17) |

The widget shows nothing until an address or coordinates are set (or the theme defines the string `contact_map_location`). The map reloads itself when its width changes a lot, so it always fills the frame.
