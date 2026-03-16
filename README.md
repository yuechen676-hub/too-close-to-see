# Too Close to See

## Overview
**Too Close to See** is a browser-based interactive artwork built with **p5.js**, **p5.sound**, and **ml5.js**.

The project uses a live webcam feed to detect a viewer’s face and estimate how close they are to the camera. This proximity value is then mapped to both image and sound degradation:

- at a normal viewing distance, the image and audio remain relatively clear
- as the viewer moves closer, the image becomes more pixelated and degraded
- at the same time, the audio becomes more unstable, fragmented, and harder to understand

The work explores the idea that getting physically closer does not necessarily produce greater clarity. Instead, excessive proximity leads to distortion and loss of legibility.

---

## Concept
This project is about **viewing distance**, **machine legibility**, and **failure of clear seeing**.

Rather than treating the face as a simple controller, the piece focuses on how a machine sees and mis-sees. The viewer may expect that moving closer to the camera will provide a stronger or clearer result, but the system responds in the opposite way: closeness produces breakdown.

---

## Features
- Live webcam input with p5.js
- Face detection / face proximity estimation with ml5.js
- Distance-responsive visual degradation
- Distance-responsive audio degradation
- Debug overlays for development and tuning

---

## Technologies
- **p5.js** for canvas rendering and webcam display
- **p5.sound** for audio playback and manipulation
- **ml5.js** for face detection / tracking
- Local browser-based setup using a simple local server

---

## Project Structure
```text
too-close-to-see/
  index.html
  sketch.js
  assets/
    audio/
      voice.mp3
