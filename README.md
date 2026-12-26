# Civilization VI Hex Tile Map Maker

A lightweight, zero-dependency, interactive HTML5 hex map maker designed specifically for **Civilization VI** city and empire planning.

## Features

- **Pointy-Topped Hex Grid (Civ VI Native Geometry):**
  - Pointed tips facing North and South.
  - Flat vertical edges on the East and West.
  - Symmetrical diagonal edges for NE, SE, SW, and NW.

- **Rivers Along Hex Edges:**
  - Rivers run along tile boundaries (NE, E, SE, SW, W, NW).
  - **Map Drawing:** Select the **Rivers (R)** tool and click directly near any hex edge to toggle a river on or off.
  - **Panel Editor:** Select a tile to see a live mini-hex diagram with 6 interactive directional buttons to toggle rivers for that tile.
  - Automatic edge sharing: when a river is placed on Hex A's East edge, it automatically synchronizes with Hex B's West edge.

- **Dynamic (0, 0) Origin System:**
  - The very first hex you create automatically becomes the origin `(0, 0)`.
  - At any point, select any tile in the inspector and click **"Set as (0, 0)"** to re-anchor your coordinate system. All other tiles immediately recalculate their relative `(q, r)` coordinates.
  - Toggle coordinate labels on/off with one click.

- **Full Civilization VI Data Model:**
  - **Terrain:** Grassland, Plains, Desert, Tundra, Snow, Coast, Ocean.
  - **Elevation:** Flatland, Hills, Mountain (with peak and snowcap rendering).
  - **Features:** Woods, Rainforest, Marsh, Floodplains, Oasis, Geothermal Fissure, Volcanic Soil, Reef, Ice.
  - **Districts:** Campus, Holy Site, Commercial Hub, Theater Square, Industrial Zone, Encampment, Harbor, Aqueduct, Dam, Canal, Neighborhood, Preserve, Government Plaza, Diplomatic Quarter, Entertainment Complex, Water Park, Aerodrome, Spaceport.
  - **Cities:** City Center toggle with customizable City Name and Capital indicator.
  - **Resources (Categorized):**
    - *Strategic:* Horses, Iron, Niter, Coal, Oil, Aluminum, Uranium.
    - *Luxury:* Diamonds, Gold, Silver, Spices, Wine, Tea, Coffee, Silk, Cotton, Citrus, Cocoa, Pearls, Marble, Jade, Mercury, Salt, Sugar, Tobacco, Truffles, Amber, Whales, Turtles.
    - *Bonus:* Wheat, Rice, Maize, Cattle, Sheep, Deer, Copper, Stone, Fish, Crab.
  - **Improvements:** Farm, Mine, Quarry, Plantation, Pasture, Camp, Lumber Mill, Fishing Boats, Seaside Resort, Oil Well.
  - **Planning Notes:** Custom notes per tile (e.g. `+4 Campus adjacent to 2 mountains and geothermal`).

- **Navigation & Canvas Tools:**
  - **Select & Inspect (V):** Click any tile to inspect and edit; click empty space to create a new hex.
  - **Rivers Tool (R):** Click hex edges directly to draw/erase rivers.
  - **Paint Brush (B):** Rapidly paint the currently selected terrain onto clicked tiles.
  - **Erase (E):** Delete tiles.
  - **Smooth Pan & Zoom:** Drag to pan (or right-click drag / middle-click drag), scroll wheel to zoom smoothly towards cursor, recenter and zoom-to-fit buttons.

- **Storage & Portability:**
  - **Auto-save:** Every edit automatically persists in browser `localStorage`.
  - **Export JSON:** Download your map as a `.json` backup file.
  - **Import JSON:** Load any previously saved map file.
  - **Export PNG:** Generate a high-resolution 2x retina screenshot of your map layout.
  - **Completely Self-Contained:** Runs directly from `index.html` by double-clicking it on your computer — no server or node modules required!

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `V` | Select & Inspect tool |
| `R` | River drawing tool |
| `B` | Paint brush tool |
| `E` | Erase tile tool |
| `Delete` / `Backspace` | Delete selected tile |
| `Scroll Wheel` | Zoom in / out towards cursor |
| `Right / Middle Drag` | Pan map |

## Licence

Released under the [MIT License](LICENSE). Copyright (c) 2026 Mat Tivey.
