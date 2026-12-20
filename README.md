# Live reactions

Hand gestures trigger animated reactions (balloons, confetti, hearts) over your Ecamm Live video.

- **Control page (Chrome):** open the GitHub Pages address with your link code, for example `https://missjill24.github.io/live-reactions/#lr-yourcode`. It watches your webcam with MediaPipe hand tracking.
- **Ecamm overlay:** `reactions-ecamm.html` (kept on your Mac, not in this repo) is dragged into Ecamm and plays the effects.

The two are linked through free public MQTT relays (EMQX and HiveMQ) on a channel named after the link code. Only the effect name is sent; no video leaves the computer. The link code is not stored in this repo.
