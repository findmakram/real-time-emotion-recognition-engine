# Real-Time Emotion Recognition

A browser demo that detects faces in your webcam feed and labels each one with its facial expression (happy, sad, angry, surprised, and so on) in real time. It uses [face-api.js](https://github.com/justadudewhohacks/face-api.js), which runs on TensorFlow.js entirely in the browser. No video leaves your machine.

**Live demo:** https://findmakram.github.io/real-time-emotion-recognition-engine/ (allow camera access when prompted)

## How it works

1. `script.js` loads four pre-trained models from `models/`: tiny face detector, 68-point face landmarks, face recognition and face expression.
2. It starts the webcam with `getUserMedia`.
3. Every 100 ms it detects faces, then draws boxes, landmarks and the expression scores on a canvas over the video.

## Running locally

No install or build step is needed. Serve the folder over HTTP, because browsers block model loading from `file://` and only allow the camera on `localhost` or HTTPS:

```bash
git clone https://github.com/findmakram/real-time-emotion-recognition-engine.git
cd real-time-emotion-recognition-engine
python3 -m http.server 8000   # then open http://localhost:8000
```

## Project structure

```
index.html       Video element and page layout
script.js        Model loading, webcam and detection loop
face-api-min.js  Bundled face-api.js library
models/          Pre-trained model weights
```

## Limitations

- Accuracy drops with poor lighting, side angles or partly covered faces.
- Expression scores are model estimates, not a reliable read of how someone feels.

## Author

Makram Ibrahim: [findmak.com](https://www.findmak.com) · [GitHub](https://github.com/findmakram) · [LinkedIn](https://www.linkedin.com/in/mak-ibrahim/)
