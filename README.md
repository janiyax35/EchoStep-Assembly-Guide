# EchoStep Assembly Guide

Interactive 3D, step-by-step assembly guide for the EchoStep smart bag's 3D-printed enclosure.

EchoStep is a smart school bag for blind students. An ultrasonic sensor on the front strap detects obstacles, and a buzzer and a vibration motor warn the student.

This guide shows how to fit every part into the two printed boxes:

- **Main box:** push button, LED, buzzer, slide switch, ultrasonic sensor, dot board with ESP32, spacers, vibration module, back lid and velcro strap
- **Battery box:** 18650 UPS module, cable and lid

## Using the guide

- Press **Play all**, or go through the steps with **Back** and **Next** (the arrow keys work too).
- Drag to turn the model; scroll or pinch to zoom.
- Tick **See-through box** to look inside.

## Running it locally

The page loads `models.json`, so it has to be served over HTTP. Opening the file directly won't work.

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Built with

- [three.js](https://threejs.org/) r128 for the 3D view
- Part models generated in Python with manifold3d and trimesh

© 2026 Janith Deshan
