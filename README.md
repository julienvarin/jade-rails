# Jade Rails

A train route-building board game across East Asia, Germany, France, Africa, the Middle East, the whole World, Île-de-France or Berlin, for 1 player against 1–3 bots (Easy, Medium, Hard).

**Play online: https://julienvarin.github.io/jade-rails/** (the Pop version).

Open `jade-rails.html` in any browser. No install, no server, works offline.

- Draw train cards, claim routes between cities, and connect your destination tickets.
- The game autosaves in your browser; reopen the file to resume.
- Zoom with trackpad scroll or pinch, drag to move the map.

## Fun mode (Pop version)

Tick **Fun mode** in the menu before starting:

- **Express lines**: 6 busy routes per map take two colors, half the cards in each (wilds fill gaps).
- **Ferries** (⚓): routes over water look like a boat wake and need at least one wild.
- **Golden lines** (★) and **lucky lines** (♣): 2 of each per map. The first player to claim a golden line gets +5 points, and a lucky line gives a free card.
- **TNT cards** (🧨): 3 in the deck. Spend 2 on your turn to blow up someone else's route. They keep the points and get their trains back, and anyone can claim it again.

## Play online with friends

One player clicks **Host a room** and shares the 4-letter code (or the link). Friends type their name, enter the code and click **Join**. The host can fill empty seats with bots, up to 4 players.

- The host's browser runs the game: if the host closes the tab, the game ends.
- A friend who drops out can rejoin with the same name and room code.
- Browsers connect directly via [PeerJS](https://peerjs.com); its free public server only introduces them. Online play needs internet; solo play still works offline.
- To share a link, the file must be served from a web address (e.g. GitHub Pages), not opened from disk.

Bot self-check: open the browser console and run `simulate()`.

Map geography (coastlines, borders, rivers, lakes) comes from [Natural Earth](https://www.naturalearthdata.com), public domain. Île-de-France and Berlin stations, rivers and lakes come from [OpenStreetMap](https://www.openstreetmap.org/copyright) (© OpenStreetMap contributors, ODbL); département and district outlines from [france-geojson](https://github.com/gregoiredavid/france-geojson), [Berlin-Geodaten](https://github.com/funkeinteraktiv/Berlin-Geodaten) and [deutschlandGeoJSON](https://github.com/isellsoap/deutschlandGeoJSON). Shaded relief is baked from [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) elevation data (SRTM, ETOPO1 and others).
