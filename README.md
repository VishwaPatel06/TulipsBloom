# 🌷 Tulip Bloom – Hand Gesture Controlled AR Flower Animation

## Overview

Tulip Bloom is an Augmented Reality project built using OpenCV and MediaPipe. The application detects a user's hand through a webcam and creates an interactive blooming flower effect. As the user opens their fingers, vibrant tulips bloom from the palm, creating a magical visual experience.

## Features

* Real-time hand tracking using MediaPipe
* Finger-count based gesture recognition
* Dynamic tulip bloom animation
* Transparent PNG flower overlay
* Real-time webcam interaction
* Vibrant flower enhancement using OpenCV image processing

## Technologies Used

* Python
* OpenCV
* MediaPipe
* NumPy
* Jupyter Notebook

## Project Workflow

1. Capture live webcam feed.
2. Detect hand landmarks using MediaPipe.
3. Calculate finger positions and openness.
4. Determine bloom stage based on finger spread.
5. Overlay tulip images on the palm.
6. Render blooming flowers in real time.

## Folder Structure

```text
TulipBloom/
│
├── bloom.ipynb
├── assets/
│   └── tulips/
├── screenshots/
└── README.md
```

## Installation

```bash
pip install opencv-python mediapipe numpy
```

## Run the Project

Open the Jupyter Notebook and execute all cells:

```bash
jupyter notebook
```

Then open:

```text
bloom.ipynb
```

## Future Improvements

* Particle and sparkle effects
* Animated flower growth
* Multiple flower species
* Background segmentation
* Gesture-controlled color changes

## Author

Vishwa Patel
B.Tech Computer Engineering
GCET, CVM University
