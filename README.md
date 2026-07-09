# AI Face Analysis Studio

A browser-based facial analysis tool built with face-api.js. It runs entirely client-side — no server calls, no stored data — using pre-trained TensorFlow.js models to detect and analyze faces from a live webcam feed in real time.

## Features

- Real-time face detection with bounding boxes for multiple faces at once
- 68-point facial landmark mapping
- Expression recognition across 7 categories (happy, sad, angry, disgusted, fearful, neutral, surprised)
- Age and gender estimation with confidence scores
- Live FPS counter for monitoring processing performance
- Snapshot gallery to capture and review analysis results
- Toggleable detection features, with a dual-canvas view showing the raw feed alongside the AI overlay

## How It Works

On load, the app fetches face-api.js's pre-trained models, then runs detection on each webcam frame using TensorFlow.js in the browser. All processing, including video capture and snapshots, stays local — nothing is uploaded or persisted server-side.

## Usage

1. Open the app and click "Start Camera" (camera permission required)
2. Detection begins automatically once the models finish loading
3. Toggle individual features (landmarks, emotion, age/gender) on or off
4. Click "Take Snapshot" to capture a frame along with its analysis overlay

## Tech Stack

face-api.js, TensorFlow.js, HTML5 Canvas, vanilla JavaScript

## Notes

Detection speed and model load time depend on hardware and lighting, and results are most reliable with good lighting and 1-3 faces in frame. This was built as a personal computer-vision exploration project rather than a production system, so I haven't included accuracy numbers here since I haven't run a formal benchmark to back them up.
