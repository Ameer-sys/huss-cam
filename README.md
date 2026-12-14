# HUSS CAM 🏃💨

A browser webcam toy built around the viral **"huss huss huss"** meme. Pump your arms like you're running for your life, and every pump puts **HUSS** on screen and plays a panting *huh-sss* sound. Chain pumps together and the screen starts shaking.

**Live demo:** https://ameer-sys.github.io/huss-cam/

## How it works

| Trigger | How it's detected |
| --- | --- |
| **Arm pumping** (camera) | [MediaPipe Pose Landmarker](https://developers.google.com/mediapipe/solutions/vision/pose_landmarker) tracks your shoulders and wrists. The app measures how far apart your wrists are vertically, scaled by shoulder width. Each time the higher wrist switches sides past a threshold, that's one pump = one HUSS. |
| **Saying "huss"** (mic) | A Web Audio `AnalyserNode` watches the 3.5–9.5 kHz band, where the "sss" hiss lives. When that band rises above your threshold, it counts one HUSS. It then has to drop back down before it can fire again, so one long "sssss" doesn't count as several. |
| **Spacebar** | Manual trigger, for testing. |

Combo system: HUSSes less than 0.9 s apart chain together. At 3 you get screen shake and a red flash, and banners appear at 3, 10, 20 and 40.

**Sound:** the default "huss" is synthesized live with Web Audio. It's a band-passed noise breath plus a short voiced "u", followed by a high-passed hiss, with a little random pitch on each one. You can also load your own audio clip in the sidebar. There's an optional bass kick ("Remix mode") too.

Everything runs in the browser. There's no backend, no build step and no install, and no video or audio leaves your machine.

## Run it locally

Camera access needs a secure context, and `localhost` counts as one.

```bash
git clone https://github.com/Ameer-sys/huss-cam.git
cd huss-cam
python3 -m http.server 8000
# open http://localhost:8000 in Chrome or Edge
```

The first time it runs, it needs internet to fetch the MediaPipe model from a CDN.

## Tips

- **Step back** so both shoulders and both hands are in frame. Tracking pauses when they aren't.
- **Missing pumps?** Raise *Pump sensitivity*. **Firing on its own?** Lower it.
- **Mic calibration:** say "hussss" and watch the meter. Set the white line just under your "ss" peaks.
- **Use headphones** if the mic trigger is on. Otherwise the mic can hear the app's own sound. The app ignores the mic briefly after each sound, but headphones are the real fix.

## Tech

- HTML, CSS and vanilla JS (ES modules), all in one file: `index.html`
- `@mediapipe/tasks-vision` 0.10.14, Pose Landmarker *lite* model (GPU delegate, with CPU fallback)
- Web Audio API for sound synthesis and mic analysis

## License

MIT. See [LICENSE](LICENSE).
