# Suit Up for Mars

Webcam spacesuit customiser. Your body is segmented and placed on a Mars backdrop, a suit is fitted to your pose, and you customise it with hand gestures.

## Run
```
cd suit-up-mars
python3 -m http.server 8000
```
Open http://localhost:8000 in Chrome, Edge or Safari. Click **Allow camera**.
(Use localhost or https; the camera is blocked on file://.)
First run downloads ~10 MB of MediaPipe models from a CDN, so you need internet once.

## Gestures
| Gesture | Action |
|---|---|
| Index finger | Pointer (cyan ring) |
| Pinch thumb + index | Select the chip under the pointer |
| Open palm, hold 1.5 s | 3-second countdown, then saves a PNG |

Mouse also works. `?demo` in the URL (or the Demo button) runs without a camera.

## Customisable
Suit fabric, trim and gloves, visor tint, helmet (bubble / visor / comms cap), backpack (tanks / solar wings / none), chest patch. Surprise randomises, Reset restores defaults.

## Tips
- Stand 1-2 m back; head and shoulders must be visible (the app tells you to step closer or back).
- Even front lighting gives the cleanest cut-out.
- Raise your hand in front of your chest to point; keep it inside the frame.

## Tuning (all in index.html)
- Pinch thresholds: `updateHand` (`pd<.32` to close, `pd<.5` to release)
- Palm hold time: `palmT>1500`
- Suit fabric tint strength: `tctx.globalAlpha=.55` in `drawPerson`
- Landmark smoothing: `.55` in `detect`
- Mask contrast: `(v-.35)*3.2` in `updateMask`

## Stack
MediaPipe Tasks Vision 0.10.14 (PoseLandmarker lite with segmentation mask, HandLandmarker), Canvas 2D, no build step.
