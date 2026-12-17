# anime-demo

A real-time computer vision project that brings anime-inspired visual effects (like Madara's crow-and-fog vanish effect) to live video calls using Python, OpenCV, and MediaPipe.

## Features
- **Real-time Body & Gesture Tracking:** Uses MediaPipe to detect hand gestures and body movements accurately.
- **Dynamic Visual Effects:** Triggers a custom crow-and-fog vanish animation seamlessly over the webcam feed.
- **Virtual Camera Integration:** Works with OBS Virtual Camera to stream the effects directly into platforms like Google Meet.
- **Gesture Automation:** Automatically closes or executes meeting actions based on specific hand gestures.

## Tech Stack
- **Language:** Python
- **Computer Vision:** OpenCV, MediaPipe
- **Web Framework:** Flask
- **Streaming:** OBS Virtual Camera

## Prerequisites
- Python 3.8 or higher
- OBS Studio (with Virtual Camera enabled)
- Webcam

## Installation

1. Clone the repository:
   git clone https://github.com/Nagasankar77/Anime-demo.git
   cd anime-demo

2. Install the required dependencies:
   pip install opencv-python mediapipe flask

## Usage

1. Run the main Python script:
   python app.py

2. Open **OBS Studio** and start the **Virtual Camera**.
3. Open **Google Meet** (or any video conferencing app) and select **OBS Virtual Camera** as your video source.
4. Perform the trigger hand gesture to activate the vanish effect.

## Future Enhancements
- Adding multiple anime-inspired gesture effects.
- Improving frame rate and rendering latency on integrated graphics.
- Building a simple UI dashboard to toggle effects on the fly.

## Author
- **Naga Sankar** — [GitHub](https://github.com/Nagasankar77)
-
