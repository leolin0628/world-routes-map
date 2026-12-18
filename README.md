# Global Circulation System — World Routes & Migration Atlas

An interactive map that reimagines global shipping routes as the **circulatory system of the ocean**: glowing "primary arteries" and "secondary vessels" that structure the sea around human trade, efficiency, and continuous flow.

**[▶ View the live map](https://leolin0628.github.io/world-routes-map/)**

![Screenshot of the Global Circulation System map](docs/screenshot.png)

---

## Concept

Created for the **Sea Entity Project** in *Complexities: Oceans* (NYU, Spring 2026).

The ocean is often imagined as empty, open space between continents. This project treats **global shipping routes** as a "sea entity" in their own right: a system with its own agenda of speed, optimization, and connection. If the routes could speak, they would talk about nothing but movement.

The map is built around a deliberate **visual hierarchy**:

- **Shipping routes dominate.** Major corridors are thick, bright, and glowing. Minor routes branch off like secondary vessels, the way veins branch through a body.
- **Natural movement recedes.** Whale, turtle, and tuna migrations, along with bird, butterfly, and bat flyways, are drawn as thin, low-opacity dashed lines. They are visible but secondary.
- **Ecosystems sit underneath.** Biodiversity hotspots such as the Coral Triangle, the Grand Banks, and the Sargasso Sea appear as faint circles, often crossed directly by the arteries.

This contrast is the argument. Animal migration follows ecological need, while shipping follows human demand, and the map shows how much more visible and valued one is than the other. The header copy ("All pathways optimized for continuous movement", "Designed for maximum efficiency of flow") is written in the voice of the system itself.

The project draws on ideas from the course:

- **Hydrofeminism** (Astrida Neimanis): we are all bodies of water, and the ocean is a body with shipping routes as its circulation.
- **Humans Are Fish** (Becca Franks): humans are embedded in ocean systems, not outside them.
- **"There is no ladder"** (Lulu Miller, *Why Fish Don't Exist*): the rigid hierarchies humans impose on fluid, living systems.

## Map layers

Each layer can be toggled in the top-right control. Hover over any line or zone for its name, and click for details.

| Layer | Style | Contents |
|---|---|---|
| **Maritime Arteries** | Solid, glowing red/orange | Major and middle global shipping lanes (minor lanes filtered out) |
| **Ocean Migration** | Teal dashed | 12 routes: humpback, gray, and sperm whales; loggerhead and leatherback turtles; bluefin tuna; great white and whale sharks; Pacific salmon; southern elephant seal |
| **Aerial Migration** | Amber dotted | 10 routes: Arctic tern, bar-tailed godwit, monarch butterfly, ruby-throated hummingbird, barn swallow, Amur falcon, wandering albatross, straw-colored fruit bat, Swainson's hawk, red knot |
| **Marine Activity Zones** | Faint dashed circles | 22 high-biodiversity or high-productivity regions (Coral Triangle, Great Barrier Reef, Humboldt Current, and others) |

## Running it

It's a single self-contained HTML file with no build step.

- **Online:** open the [live map](https://leolin0628.github.io/world-routes-map/).
- **Locally:** download `index.html` and open it in a browser. An internet connection is needed to load the map tiles, the Leaflet library, the fonts, and the shipping-lane data.

## Built with

- [Leaflet 1.9.4](https://leafletjs.com/) for the interactive map
- [Esri World Dark Gray](https://www.arcgis.com/home/item.html?id=a284a9b99b3446a3910d4144a50990f6) basemap tiles
- [Shipping-Lanes](https://github.com/newzealandpaul/Shipping-Lanes) GeoJSON by newzealandpaul, fetched at runtime
- Google Fonts: Oswald and Crimson Pro
- A small Catmull-Rom spline function to smooth the migration paths into natural curves

See [`docs/DATA_SOURCES.md`](docs/DATA_SOURCES.md) for the research behind each migration route and zone.

## Notes

- Migration routes are **illustrative**: hand-plotted waypoints based on published tracking studies, not raw telemetry.
- The original version used CARTO's `dark_all` basemap. CARTO now watermarks those tiles unless you have an API key, so this repo uses Esri's dark gray canvas instead. Everything else is unchanged from the version submitted.

## License

The code is released under the [MIT License](LICENSE). Shipping-lane data, basemap tiles, and fonts remain under their respective owners' terms.
