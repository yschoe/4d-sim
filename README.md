# Fourth Axis

Edited by ChatGPT Codex (GPT-6).

Fourth Axis is a browser simulator for exploring a four-dimensional neighborhood. The main view combines a three-dimensional slice through your viewpoint with four parallel slices. The minimap shows your position in the X–Z plane and marks landmarks on nearby W layers.

![First-person view down a road between a violet box and an orange sphere, with faint neighboring slices around both shapes](docs/screenshots/first-person.png)

*First-person solid view with a ±3-unit slice range.*

Use **Slice range** to set the farthest distance on either side of the reference slice. The default is ±3 units and the maximum is ±6. Two slices on each side sample the midpoint and the edge of that range. Farther slices contribute less opacity and color. Set the slider to **Single** to see just the reference slice. The slices follow the camera as it turns in 4D.

## Run locally

Start a local server from this directory and open `http://localhost:8000` in a browser with WebGL enabled.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Click the scene to capture the mouse, then use W/S to move forward and backward and A/D to strafe. Scroll up to turn toward +W or down to turn toward −W. Hold Shift while moving, looking, or scrolling to control the detached camera. Press `<` or `>` to zoom and Escape to return to first person and release the mouse.

## More views

![Elevated wireframe view showing the road grid and the edges of boxes and spheres](docs/screenshots/wireframe.png)

*Wireframe mode from the detached camera.*

![A large golden hypersphere with overlapping slices and the fourth-axis heading meter at +61 percent](docs/screenshots/toward-positive-w.png)

*Heading toward +W reveals Halo, a hypersphere on a nearby layer.*
