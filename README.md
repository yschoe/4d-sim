# Fourth Axis

Edited by ChatGPT Codex (GPT-6).

Fourth Axis is a browser simulator for exploring a four-dimensional neighborhood. The main view shows a three-dimensional slice through your viewpoint. The minimap shows your position in the X–Z plane and marks landmarks on nearby W layers.

Start a local server from this directory and open `http://localhost:8000` in a browser with WebGL enabled.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Click the scene to capture the mouse, then use W/S to move forward and backward and A/D to strafe. Scroll up to turn toward +W or down to turn toward −W. Hold Shift while moving, looking, or scrolling to control the detached camera. Press `<` or `>` to zoom and Escape to return to first person and release the mouse.
