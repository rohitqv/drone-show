# Drone Portrait

Upload a photo and watch a swarm of light drones take off over a night-time city skyline, gather into a spinning globe, then fly into formation to draw your portrait in the sky. An ASCII version of the portrait is available too.

Everything runs in the browser from a single `index.html`. The photo never leaves your device.

## Run it

Open `index.html` in a recent browser, or serve the folder:

```sh
python3 -m http.server 8765
# then open http://localhost:8765
```

On first load the page downloads Google's MediaPipe selfie-segmentation model from public CDNs (a few hundred KB) to cut the person out of the photo. Without network access it falls back to removing plain backdrops.

## Controls

| Key | Action |
|---|---|
| U | Upload a photo (drag-and-drop and paste also work) |
| V or 1–4 | Switch style: Classic, Spectrum, Ice, Ember |
| N | Fly a name under the portrait |
| A | Show the ASCII portrait (copy or save as .txt) |
| R | Replay the show |
| S | Save a PNG |

## URL parameters

- `?demo` starts the built-in demo.
- `?style=0–3` picks the starting style.
- `?src=path` loads a same-origin image.
- `?t=9` pins the show clock to a given second, for screenshots.
