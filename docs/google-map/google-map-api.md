---
sidebar_position: 3
---

# Overview

The Google Map module allows administrators to integrate Google Maps into the website by providing a valid Google Maps API key. The key is used by the **Map** widget of the Layout Builder; without it the map cannot load.

> Access Path
Site Administration → Appearance → Themes > Moon theme settings > APIs

![moon-gg-api.png](img/moon-gg-api.png)

# Google Map API Key

- Type: Text Input
- Required: only if you use the Map widget
- Description: Enter a valid Google Maps API key generated from Google Cloud Console.

# API Key Requirements

The API key must have the following services enabled:

- Maps JavaScript API
- Places API (the Map widget loads the `places` library)

Map locations are entered as latitude and longitude, so the Geocoding API is not needed.

> ⚠️ If these APIs are not enabled, the map may fail to load or display errors.

# How to Generate a Google Maps API Key

- Go to Google Cloud Console
- Create or select an existing project
- Navigate to: APIs & Services → Credentials
- Click Create Credentials → API Key
- Enable required APIs for the project
- Restrict the key:
     - Application restriction: HTTP referrers
     - Website restriction: Your domain(s)

# Save & Deployment

- Click **Save** to apply the API key.
- Open a page that contains a Map widget to check that the map renders.
- If the map does not update, purge caches in **Site administration → Development → Purge caches**.
