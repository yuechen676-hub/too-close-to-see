# Too Close to See

## Overview
**Too Close to See** is a browser-based interactive artwork built with **p5.js**, **p5.sound**, and **ml5.js**.

The project uses a live webcam feed to detect a viewer’s face and estimate how close they are to the camera. This proximity value is mapped to both image and sound degradation:

- at a normal viewing distance, the image and audio remain relatively clear
- as the viewer moves closer, the image becomes more pixelated and degraded
- at the same time, the audio becomes more unstable, fragmented, pitched, and harder to understand

The work explores the relationship between proximity, viewing, and legibility. Instead of rewarding closeness with clarity, the system produces breakdown.

---

## Concept
This project was inspired by a personal experience at an exhibition. I noticed that many viewers moved extremely close to the artworks, sometimes in ways that felt intrusive or not very considerate, as if being physically closer would automatically allow them to see more and understand more.

That experience made me think about a **possessive mode of looking**: when viewing becomes an act of moving closer and closer in order to claim, inspect, or dominate the artwork, does that impulse actually damage the act of seeing?

**Too Close to See** responds to this question by reversing the expected relationship between distance and clarity. In this piece, moving closer does not reveal more. Instead, excessive proximity causes the image and sound to degrade. The closer the viewer gets, the less clearly the system returns the image and audio to them.

The work also reflects on machine vision itself. A machine does not truly “understand” a body more simply because it is closer. It only measures, estimates, and translates visual data under technical conditions and limitations.

---

## Artistic Intention
The project critiques the assumption that nearness always produces better perception.

In museum and gallery contexts, viewers often move closer in order to inspect the work more intensely, but this behavior can also become a form of possessive viewing. Here, that impulse is reversed: closeness no longer grants control or clarity. Instead, it produces distortion, instability, and loss of intelligibility.

The artwork also frames machine seeing as conditional and fragile. The face is not simply recognized as a whole person; it is interpreted through scale, position, and technical thresholds.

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
