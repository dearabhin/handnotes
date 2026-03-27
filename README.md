# Hand Notes: Hand-Controlled Music Synthesizer

Hand Notes is an interactive, web-based music synthesizer that allows you to create music using just your hand gestures. Built with real-time hand tracking, this project features an arpeggiator, a drum machine, and a reactive 3D visualizer, all accessible directly from your browser.

## Features

* **Gestural Melody Control**: Map your hand movements to musical notes and volume.
* **Virtual Drum Kit**: Trigger kick, snare, hi-hat, and clap sounds using individual fingers.
* **Real-Time Visualizer**: Watch your music come to life with a dynamic, Three.js powered waveform visualizer.
* **Mobile Responsive UI**: Clean and accessible interface that works seamlessly across desktop and mobile devices.

## How to Use

Grant camera permissions when the website loads, and raise your hands to start playing. Roles are assigned based on which hand the camera detects first, not your physical left or right.

### 🎹 First Hand Detected: The Melody Maker
Controls the synthesizer arpeggio.
* **Change Pitch**: Raise or lower your hand vertically.
* **Control Volume**: Change the distance between your thumb and index finger.
* **Change Synth Sound**: Make a fist.

### 🥁 Second Hand Detected: The Drummer
Controls the drum machine.
* **Index Finger Up**: Activates the Kick Drum.
* **Middle Finger Up**: Activates the Snare Drum.
* **Ring Finger Up**: Activates the Hi-Hat.
* **Pinky Finger Up**: Activates the Clap.

## Technologies Used

* **Frontend**: HTML5, JavaScript, Tailwind CSS
* **Graphics**: Three.js (for the 3D visualizer)
* **Audio**: Web Audio API 
* **Computer Vision**: Hand tracking capabilities

## Author

Created by **Abhin Krishna**
* LinkedIn: [abhin-krishna](https://www.linkedin.com/in/abhin-krishna/)