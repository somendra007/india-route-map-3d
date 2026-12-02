# 🗺️ India Route Map 3D

An interactive 3D route planner for India that turns any trip into an animated journey. Plan a route, press **Start journey**, and watch a navigation pointer travel the road in 3D, with real mountain terrain rising as you enter the Himalaya or the Western Ghats.

**🔗 Live demo:** https://somendra007.github.io/india-route-map-3d/

Everything runs in a single HTML file. No backend, no build step, no API keys.

---

## ✨ Features

### Route planning
- Start, destination and **up to 8 stops**
- Smart search: 38 built-in places (Delhi landmarks and hill stations) plus live search across India via OpenStreetMap
- **Use my current location** as a starting point
- **Pick on map**: click anywhere to set a custom start, end or stop
- Drag to reorder stops, one-click reverse route
- Three travel modes: 🚗 Drive, 🚲 Cycle, 🚶 Walk
- Trip summary with total time, distance and a leg-by-leg breakdown
- Automatic straight-line estimate if road routing is unavailable

### Animated journey
- Start, pause, resume and replay the journey
- Timeline scrubber, previous/next stop buttons
- Playback speed from **0.05x to 30x**
- Optional auto-pause at each stop

### Camera views
- **Top view:** flat, north up
- **3D follow:** tilted camera that follows the pointer (Very close / Close / Medium / Far)
- **Street level:** close to the ground, with drifting cloud and dust effects

### Maps and 3D
- Three base maps: **Default**, **Satellite** and **Dark**
- **Auto 3D mountains:** terrain and hill shading rise smoothly only inside the Himalaya and Western Ghats zones (height 0.5x–3x)
- 3D buildings and place labels toggles
- Open Google Street View at the current journey point

### Styling
- 8 route color themes, including an animated **Rainbow flow**
- Adjustable thickness for the full route and the covered path
- Navigation pointer: classic arrow or a 3D model (motorcycle, car, truck, cycle or walking person), built with Three.js

### Project mode (timed journey)
- Splits the route into checkpoints from real turn-by-turn data
- Set the exact arrival time (MM:SS) at each checkpoint
- Playback hits every checkpoint on time, great for syncing with a voice-over or music
- Save and load projects in your browser

### Reel overlay (for recording)
- 9:16 vertical frame with animated placeholder UI, ready for Reels and Shorts
- Mask guides show the safe video area
- **Clean view** hides the side panel for screen recording

---

## ⌨️ Keyboard shortcuts

These work while the reel overlay is on (and focus is not inside a text box):

| Key | Action |
|-----|--------|
| `Space` | Play / pause journey |
| `G` | Toggle mask guides |

---

## 🚀 Getting started

**Use online:** open the [live demo](https://somendra007.github.io/india-route-map-3d/).

**Run locally:** download `index.html` and open it in a modern browser (Chrome, Edge, Firefox). An internet connection is needed for map tiles and routing.

> Tip: "My location" needs HTTPS, so it works on the live site but may not work when the file is opened directly from your computer.

---

## 🛠️ Tech stack

| Part | Used |
|------|------|
| Map engine | [MapLibre GL JS](https://maplibre.org/) 4.7.1 |
| 3D vehicle models | [Three.js](https://threejs.org/) 0.160.0 |
| Base map style | [OpenFreeMap](https://openfreemap.org/) (Liberty) |
| Satellite imagery | Esri World Imagery |
| Dark map | CARTO Dark Matter |
| Terrain elevation | Mapzen Terrarium tiles (AWS Open Data) |
| Routing | [OSRM](https://project-osrm.org/) (routing.openstreetmap.de) |
| Place search | [Nominatim](https://nominatim.org/) (OpenStreetMap) |

---

## 📁 Project structure

```
india-route-map-3d/
├── index.html   # The whole app: HTML, CSS and JavaScript
└── README.md
```

---

## ⚠️ Notes and limitations

- Routing and search use free public servers with fair-use limits. They are fine for personal use and demos, not for heavy traffic.
- Saved projects are stored in your browser's local storage, so they stay on that device and browser only.
- Auto 3D terrain is enabled only inside the defined mountain zones; plains stay flat for smoother performance.
- Travel times are estimates from the routing service, not live traffic.

---

## 🙏 Credits

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors. Imagery © Esri, Maxar, Earthstar Geographics. Dark tiles © CARTO. Terrain © Mapzen / AWS.

---

Made with ❤️ by [somendra007](https://github.com/somendra007)
