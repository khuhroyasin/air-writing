[README.md](https://github.com/user-attachments/files/35570175/README.md)
# ✍️ Air Writing

Draw in the air with your hand. **Air Writing** tracks your hand through a normal webcam and turns finger gestures into a live drawing canvas, right in the browser. Nothing to install.

### 👉 [Try the live demo](https://khuhroyasin.github.io/air-writing/)

> Best on desktop Chrome or Edge with a webcam and good lighting.



https://github.com/user-attachments/assets/39bda5a8-d235-4a30-ae51-38b174a41f78



---

## Features

- **Gesture drawing:** raise your index finger and write; the line follows your fingertip.
- **Colour palette:** 7 colours picked by hovering your fingertip over them.
- **Eraser:** removes only the part you rub over, not the whole drawing.
- **Brush thickness slider:** adjust size with a gesture, no keyboard needed.
- **Two-hand mode:** an on-screen toggle (off by default). When on, each hand draws independently with its own colour and size.
- **Clear all:** hold four fingers up for one second.
- **Save as PNG** and **privacy-friendly:** video is processed only in your browser and is never uploaded.

## Gestures

| Gesture | Action |
|---|---|
| ☝️ Index finger up | Draw (or erase, if the eraser is selected) |
| ✌️ Index + middle up | Select mode: pick a colour, change thickness, toggle 2nd hand |
| 🖐️ Four fingers up (hold 1 sec) | Clear the canvas |

## How it works

1. The webcam frame is passed to **MediaPipe Hand Landmarker**, which returns 21 landmarks per hand.
2. Finger states (up or down) are found by comparing each fingertip with its joint, and the combination is mapped to a gesture.
3. The fingertip position is smoothed with an exponential moving average to reduce jitter.
4. Strokes are drawn on a separate transparent canvas and layered over the mirrored video, so the eraser can remove ink without touching the camera image.
5. Hands are matched to "Hand 1" and "Hand 2" by position over time, because MediaPipe's Left/Right label can flip between frames and would otherwise mix up their settings.
6. In single-hand mode, only the hand that started writing is followed, so an accidental second hand does not draw stray lines.

## Tech stack

- JavaScript (ES modules), HTML5 Canvas, CSS
- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe) (Hand Landmarker)
- Hosted with GitHub Pages

## Run locally

Browsers only allow camera access on `https` or `localhost`, so serve the folder with a local server:

```bash
git clone https://github.com/khuhroyasin/air-writing.git
cd air-writing
python -m http.server 8000
```

Then open `http://localhost:8000` in Chrome.

## Possible improvements

- Recognise air-written letters and words (handwriting recognition)
- Undo / redo and shape tools
- Better performance on low-end phones

## Author

**Muhammad Yaseen Ali**
GitHub: [@khuhroyasin](https://github.com/khuhroyasin)
