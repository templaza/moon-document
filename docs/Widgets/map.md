---
sidebar_position: 22
---

# Map

The **Map Widget** embeds a Google Map. In **Basic** mode it shows an address with a simple embedded map. In **Advanced** mode it uses the Google Maps JavaScript API, with a marker, an info window and several locations.

:::info
The **Advanced** mode needs a Google Maps API key. Add it first in your Moon theme settings, see [Google Map API](../google-map/google-map-api.md). The **Basic** mode works without a key.
:::

## How to add the widget

1. Open the **Layout Builder** of your Moon theme and edit a layout.
2. Click **Add Element** in the column where you want the map.
3. Select **Map** (in the **Utility** widgets).
4. Configure the widget and click **Save changes**.

## General

| Setting | Description |
| --- | --- |
| **Title** | The name of the widget. It is also used as the accessible title of the map. |
| **Map option** | **Basic** or **Advanced**. |
| **Location** | (Basic) The address to show, for example `Hanoi, Vietnam`. |
| **Address Location** | (Advanced) The latitude and longitude of the marker, separated by a comma, for example `40.7324319, -73.824807`. |
| **Map Type** | (Advanced) Roadmap, Satellite, Hybrid or Terrain. |
| **Map Height** | The height of the map, in px. Default `300`. |

## Map Options

| Setting | Description |
| --- | --- |
| **Info Window** | (Advanced) The text shown in a popup when the visitor clicks the marker. |
| **Zoom** | The zoom level of the map. Default `15`. |
| **Mouse Scroll** | (Advanced) Lets visitors zoom the map with the mouse wheel. Off by default, so the page scrolls normally. |
| **Show Controllers** | (Advanced) Shows the zoom and map type buttons. |

## Multiple Maps

| Setting | Description |
| --- | --- |
| **Multiple Locations** | (Advanced) Shows more markers on the same map. |
| **Multiple Location Items** | Add one item per marker, with its **Address Location** (latitude, longitude) and **Info Window** text. |

The **Design**, **Animation** and **Visibility** tabs are the same for all widgets. See [Layout Builder](../layout-builder/layout-builder.md#element-settings).

:::tip
For a contact page, the [Contact map](./contact-map.md) widget may be quicker to set up.
:::
