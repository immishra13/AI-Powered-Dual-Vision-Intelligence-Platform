🚀 Dual AI Vision Platform
Real-Time Sign Language + Object Detection System

An integrated AI-powered web platform that combines Sign Language Recognition and YOLO-based Object Detection into a unified real-time experience.

This project demonstrates practical implementation of Computer Vision, Deep Learning, and Interactive AI Systems inside a browser-based environment.

🧠 Overview

The Dual AI Vision Platform bridges accessibility and visual intelligence by merging gesture detection and object recognition into one scalable architecture.

It enables users to:

Practice and detect sign language in real time

Detect surrounding objects via webcam or media upload

View confidence scores and detection logs

Track performance through an analytics dashboard

🔥 Key Features

✅ Real-Time Sign Language Detection (CNN + MediaPipe)

✅ YOLO-Based Object Detection

✅ Live Webcam Streaming

✅ Confidence Score Visualization

✅ Sentence Builder (Sign AI)

✅ User Dashboard & Analytics

✅ Time Tracking System

✅ Detection History Logs

✅ Leaderboard (Top Users)

✅ Fully Browser-Based (No Installation Required)

🏗️ Tech Stack
Frontend

React.js

Custom CSS (Dark Theme UI)

AI & Computer Vision

MediaPipe (Hand Tracking)

CNN Model (Gesture Classification)

YOLO (Object Detection)

OpenCV

Backend / Integration

Python (Model Inference APIs)

Firebase / Database Integration

📊 Dashboard Features

Time Spent Analytics

Most Practiced Signs

Confidence Level Meter

Recent Detection Logs

User Ranking System

🧩 System Architecture

The platform follows a modular AI architecture:

Sign AI Module → Hand landmark detection → Gesture classification → Confidence scoring

Object AI Module → YOLO inference → Bounding box rendering → Label prediction

User Analytics Layer → Session tracking → Performance logging → Ranking logic

This modular structure allows future expansion into multimodal contextual AI systems.

🎯 Purpose

This project was built to explore:

Real-time AI inference

Human-computer interaction

Accessibility-focused technology

AI system integration in production-like environments

🚀 Future Scope

Multilingual sign support

Context-aware gesture + object fusion

AI-based correction feedback

API integration for third-party platforms

👨‍💻 Developed By

Ankur Kumar Mishra
AI & ML Engineering Student
Mumbai, India

## What's in this repo

| File | What it is |
| --- | --- |
| `scripts/best.pt` (~5.5 MB) | Trained YOLO model weights (Ultralytics format) |
| `scripts/best.onnx` (~11 MB) | The same trained model exported to ONNX for in-browser inference (onnxruntime-web is a listed frontend dependency) |
| `package.json` | Frontend manifest: React 18.2 with react-scripts 5.0.1; MediaPipe hand tracking, TensorFlow.js, onnxruntime-web, Firebase, react-webcam, Chart.js. Scripts: `start`, `build`, `test`, `eject` |
| `requirements.txt` | Python manifest: Flask 3.0.3, OpenCV, Ultralytics 8.2.81 (YOLO), Torch, NumPy |
| `firebase.json` | Firebase Hosting config: serves the `build/` folder with a single-page-app rewrite to `/index.html` |
| `storage.rules` | Firebase Storage rules: public read, no public write |

## Getting started

Install the dependencies:

```bash
npm install
pip install -r requirements.txt
```

Note: the app source code (the React frontend `src/` and the Python API) is not committed in this repo yet, so `npm start` cannot run from this checkout until that code is added. What is here today is the trained model, the dependency manifests, and the Firebase hosting config.
