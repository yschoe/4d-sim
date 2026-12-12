# 4D interactive simulator

Updated by ChatGPT Codex (GPT-6).

The purpose of this simple app is to allow the exploration of a simple 4D world using keyboard and mouse interaction.

1. The 4D world would have some kind of map, analogous to a neighborhood map in 3D world.
2. The interaction would be WSAD + mouse, similar to a typical 3D game. WSAD would control movement (mostly WS, for forward and backward motion), while mouse will adjust heading direction. On top of this, the mouse wheel will allow direction adjustment in the 4th direction.
3. There will be simple objects analogous to spheres and cubes of various kinds.
4. Similar color cues will be used. Gray for road, green for lawn. As for objects, use vivid colors.
5. Support wireframe mode and solid rendering mode. Make this selectable in the UI.
6. Other keys: "<" to zoom in, ">" to zoom out. [shift]-WSAD and [shift]-mouse, [shift]-wheel to change view point. "ESC" to reset to 1st-person view.

## Updates

- Add a GPS-style minimap that shows the player's position and heading, roads on the current W layer, and landmarks on nearby ±W layers. Keep it centered on the player in free view.
- Give the slice adjustable thickness by overlaying nearby parallel 3D hyperplanes within a limited distance. Keep the reference slice strongest and reduce opacity and color saturation with distance. Include a single-slice setting for comparison.
- Add screenshots to the README showing the first-person neighborhood, an elevated wireframe view, and a hypersphere viewed while heading toward +W.
