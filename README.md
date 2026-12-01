# Le Canal, de mémoire

Canal Saint-Martin, the way I remember it.

Quai de Valmy and the canal in Paris's 10th arrondissement, in real-time 3D. Walk the street and go inside its shops, or take a bike from Place de la République to 101 Quai de Valmy.

Play it here: https://sophiamyang.github.io/le-canal-de-memoire/

## Controls

- Arrow keys to walk or ride
- Click a shop's name above its door to go in, or press Enter at a door
- Drag to look around
- On a phone, tap a shop's name to go in

The whole game is a single HTML file that runs in the browser.

## Make one for your own street

The process behind this game is written up as an agent skill: [`skills/recreate-city-view`](skills/recreate-city-view/SKILL.md). Give it to an AI coding agent along with an address or a route. It covers map data, checking each shop's door and interior against dated photos, matching the look, keeping it fast, testing, and shipping.

## Credits

- Canal geometry: © OpenStreetMap contributors
- Footbridge profiles: Ville de Paris, Service des canaux / Atlas Belgrand
- Plaza surfaces: TVK renovation dossier
- Roof profiles: IGN LiDAR HD (Licence Ouverte 2.0)
- Buildings and trees: Ville de Paris
- Materials: Poly Haven
- Street light: Potsdamer Platz HDRI, Poly Haven (CC0), via pmndrs/assets
- Bridge photographs: GFreihalter / Wikimedia Commons (CC BY-SA 4.0)
- Type: Barlow and Cormorant Garamond (SIL Open Font License)
- People: Microsoft Rocketbox avatars (MIT)
- Built with three.js (MIT) and fflate (MIT)
