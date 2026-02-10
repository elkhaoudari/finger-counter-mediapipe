# Finger Counter using MediaPipe ✋

This project detects a hand using MediaPipe and counts raised fingers in real time using a webcam.

## Features
- Real-time hand detection
- Finger counting (0–5)
- Uses MediaPipe Hands landmarks

## Requirements
- Python 3.10
- OpenCV
- MediaPipe

## How to run
```bash
python -m venv hands_env
hands_env\Scripts\activate
pip install -r requirements.txt
python test.py