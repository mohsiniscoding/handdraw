# HandDraw ✍️

Draw in the air with your hand — webcam hand-tracking, right in the browser.

**[▶ Live demo](https://experiments.mohsin.io/handdraw?utm_source=github&utm_medium=referral&utm_campaign=handdraw&utm_content=readme)**

![HandDraw demo](assets/demo.gif)

Point your index finger at the screen and sketch on a wall-mounted "TV" — no mouse, no touchscreen, no install. Just your webcam and a free hand.

## Gestures

| Gesture | Action |
|---------|--------|
| ☝️ Point (index finger) | Draw — a hollow ring shows where the pen will land |
| ✊ Fist | Erase |
| 🖐️ Move off the screen | Pen lifts automatically |

## How it works

- **[MediaPipe Hands](https://developers.google.com/mediapipe)** tracks 21 hand landmarks from your webcam feed in real time.
- **[Three.js](https://threejs.org/)** / WebGL renders the scene, the 3D hand, and the ink strokes.
- Simple finger-extension heuristics on the landmarks classify *point* vs. *fist* gestures.
- Everything is a single `index.html` — no build step, no backend.

**Privacy:** all processing happens on your device. The camera stream never leaves your browser — nothing is recorded or uploaded.

## Run locally

The camera API requires a secure context, so serve the folder instead of opening the file directly:

```bash
npx serve
# or
python3 -m http.server
```

Then open `http://localhost:3000` (or `:8000`) in your browser and allow camera access.

## Tips

- A good webcam and decent lighting make tracking noticeably better.
- Keep your palm toward the camera with fingers slightly apart — it tracks far better than a tight, side-on point.
- Lines feeling jittery? Raise **Smoothness** in Settings.
- Built for laptops and desktops — it needs a webcam and a free hand.

## License

[MIT](LICENSE)
