# Hand → LEDs

### LED control by computer vision with an Arduino UNO R4 WiFi

**English** · [Español](README.es.md)

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-UNO%20R4%20WiFi-00878F?logo=arduino&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Landmarker-0097A7)
![OpenCV](https://img.shields.io/badge/OpenCV-computer%20vision-5C3EE8?logo=opencv&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

The laptop webcam tracks your hand in real time and **each finger you raise turns on one LED** on a breadboard wired to an Arduino UNO R4 WiFi. A Python script does the computer vision and sends the result over USB. The Arduino only reads the message and drives the electronics.

<p align="center">
  <img src="media/demo.gif" alt="Demo: each raised finger turns on one LED" width="520">
</p>

## Contents

1. [What it does](#what-it-does)
2. [Architecture](#architecture)
3. [Hardware](#hardware)
4. [Wiring](#wiring)
5. [Serial protocol](#serial-protocol)
6. [Finger detection](#finger-detection)
7. [Setup and use](#setup-and-use)
8. [Tuning](#tuning)
9. [Tests](#tests)
10. [Problems and fixes](#problems-and-fixes)
11. [Current per pin](#current-per-pin)
12. [Possible improvements](#possible-improvements)
13. [Repository layout](#repository-layout)

## What it does

- Detects one hand with the webcam and locates **21 landmarks** (wrist, knuckles, joints and fingertips).
- Decides which fingers are raised, whatever the distance to the camera or the orientation of the hand.
- Sends that state over USB to the board, which switches **one LED per finger**.
- Measures the distance between thumb and index finger (a pinch) to move a **servo**. The code supports this, but the servo is not connected in the demo.

## Architecture

![System architecture](media/arquitectura.svg)

| Stage | Where it runs | What it does |
|---|---|---|
| Capture | Computer (OpenCV) | Reads the webcam video frame by frame |
| Detection | Computer (MediaPipe) | Gets the 21 hand points with the *Hand Landmarker* model |
| Gesture logic | Computer (Python) | Turns the points into "raised / folded" and filters noise |
| Communication | USB cable | One line of text each time the state changes, at 115200 baud |
| Output | Arduino UNO R4 WiFi | Reads the line, switches the LEDs and moves the servo if there is one |

The split is deliberate. The heavy work (images) stays on the computer, and the microcontroller does what it is good at: driving pins.

## Hardware

| Qty | Part | Notes |
|---|---|---|
| 1 | Arduino UNO R4 WiFi | 5 V logic |
| 1 | USB-C cable **with data lines** | Charge-only cables do not work (see [problems](#problems-and-fixes)) |
| 1 | Breadboard | |
| 5 | LEDs | One per finger |
| 5 | 220 Ω resistors | See [current per pin](#current-per-pin) |
| — | Male-to-male jumper wires | |
| 1 | Laptop with a webcam | |
| 1 | *Optional:* 9 g servo | For pinch control |

## Wiring

![Wiring diagram](media/esquema.svg)

| Finger | Arduino pin |
|---|---|
| Thumb | D2 |
| Index | D3 |
| Middle | D4 |
| Ring | D5 |
| Little | D6 |
| *Servo (signal, optional)* | D9 |

Each LED is wired like this: **digital pin → resistor → LED (long leg, the anode, towards the resistor) → GND**. The optional servo takes its signal from D9, with the red wire to 5 V and the brown or black wire to GND.

<p align="center">
  <img src="media/montaje.jpg" alt="Breadboard assembly" width="420">
  <img src="media/leds-encendidos.jpg" alt="LEDs on" width="420">
</p>

## Serial protocol

Python sends one line of text each time the fingers or the servo change (not on every frame), at **115200 baud**:

```
10110,87\n
```

| Position | Content | Values |
|---|---|---|
| Characters 0–4 | State of each finger, thumb → little | `1` = raised, `0` = folded |
| Character 5 | Separator | `,` |
| From character 6 | Servo angle | Integer from 0 to 180 |

Here `10110,87` means: thumb, middle and ring raised, index and little folded, servo at 87°. When the program closes, Python sends `00000,90` to turn the LEDs off and park the servo.

Using text instead of binary bytes makes it easy to debug by eye from the IDE's Serial Monitor.

## Finger detection

All distances are normalised by the **size of the hand** (from the wrist to the base of the middle finger, MediaPipe points 0 and 9). The result does not depend on how close the hand is to the camera or how it is rotated.

| Element | Rule |
|---|---|
| Index, middle, ring, little | Raised if the tip is **further from the wrist** than the middle joint (PIP). When the finger folds, the tip comes back towards the palm |
| Thumb | Raised if the distance from its tip (4) to the base of the index finger (5), divided by the hand size, is above `UMBRAL_PULGAR` (0.55) |
| Pinch (servo) | Distance from thumb tip (4) to index tip (8) divided by the hand size, mapped linearly from 0.15 → 0° to 1.00 → 180° |
| LED filter | Majority vote over the last 3 frames, to avoid flicker |
| Servo filter | Exponential smoothing (factor 0.3) |

## Setup and use

### 1. Board

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and, from the Boards Manager, the **Arduino UNO R4 Boards** package.
2. Open `mano_leds.ino`, select *Arduino UNO R4 WiFi* and its port, and upload it.
3. On start-up the LEDs light one by one. This is a wiring check.

### 2. Computer

Requires Python 3.9 or later.

```bash
git clone https://github.com/antonionzdev/mano-leds-arduino.git
cd mano-leds-arduino
pip install -r requirements.txt
```

### 3. Run

Close the IDE's Serial Monitor (only one program can use the port at a time) and run:

```bash
python mano_leds.py --puerto COM4
```

Replace `COM4` with your board's port (on Linux, something like `/dev/ttyACM0`). Options:

| Option | Description |
|---|---|
| `--puerto` | Serial port of the board |
| `--camara` | Camera index (0 by default; try `1` if it does not open) |
| `--sin-placa` | Camera and detection only, without the Arduino, to test the vision part |

The first run downloads Google's `hand_landmarker.task` model (a few MB). Press **q** or **Esc** with the camera window selected to quit.

The code, comments and option names are in Spanish.

## Tuning

The constants at the top of `mano_leds.py` can be changed if a gesture does not respond well. The camera window shows live values to help calibrate them.

| Constant | What it controls |
|---|---|
| `UMBRAL_PULGAR` | Distance from which the thumb counts as raised |
| `PELLIZCO_CERRADO` | Pinch value with the fingers together (servo at 0°) |
| `PELLIZCO_ABIERTO` | Pinch value with the fingers apart (servo at 180°) |
| `SUAVIZADO` | How much the servo movement is smoothed |

## Tests

| Item | Detail |
|---|---|
| Operating system | Windows |
| Python | 3.14 |
| MediaPipe | 1.2.2 |
| Board | Arduino UNO R4 WiFi (port COM4) |
| Camera | Built-in laptop webcam |
| Result | The 5 LEDs respond to each finger independently |

The servo is supported in the code but **has not been tested on hardware**.

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| The board does not show up as a port in the IDE | The USB cable only charged and carried no data | Use a data cable (of four cables tried, only one worked) |
| Error opening the port from Python | The IDE's Serial Monitor was holding the port | Close the Serial Monitor before running the script |
| MediaPipe examples do not work (`mp.solutions`) | That old API no longer exists in current versions | Use the new `HandLandmarker` API, which needs the `.task` model file (the script downloads it) |
| LEDs behave oddly before the sketch is uploaded | The board was still running an earlier program | Upload `mano_leds.ino`. If the IDE does not detect the board, press RESET twice to enter the *bootloader* |

## Current per pin

Each digital pin of the UNO R4 WiFi is rated for **8 mA** at most. With a single 220 Ω resistor, each LED draws a little more than that. With typical forward voltages (≈2 V red and yellow, ≈3 V blue and white):

`I = (5 V − Vf) / R`

| LED | Calculation with 220 Ω | Current |
|---|---|---|
| Red (≈2.0 V) | (5 − 2.0) / 220 | ≈ 13.6 mA |
| Yellow (≈2.1 V) | (5 − 2.1) / 220 | ≈ 13.2 mA |
| Blue / white (≈3.0 V) | (5 − 3.0) / 220 | ≈ 9.1 mA |

This build uses **one 220 Ω resistor per LED**, so it runs above the specification. To stay within it, use **two 220 Ω resistors in series per LED** (440 Ω), which lowers the current to about 6.8 / 6.6 / 4.5 mA. Driving the LEDs through transistors is another option.

The Vf values are typical datasheet figures, not measured on these LEDs. Everything worked in the demo, but a design meant to last should respect the limit.

## Possible improvements

- Fit the servo and control it with the pinch (the code already supports it).
- Recognise specific gestures (fist, peace, "ok") instead of counting fingers.
- Move from LEDs to other outputs, such as a relay or a robotic arm.
- Handle Ctrl+C cleanly.
- Add a second hand and map its fingers to other outputs.

## Repository layout

```
mano-leds-arduino/
├── mano_leds.py        Python script: camera, hand detection and serial output
├── mano_leds.ino       Arduino sketch: reads the message and drives LEDs and servo
├── requirements.txt    Python dependencies
├── LICENSE             MIT license
└── media/              Demo, photos and diagrams
```

## Author

**Antonio Navarro** · Electronics technician in training, Málaga, Spain
[github.com/antonionzdev](https://github.com/antonionzdev)

## License

Released under the MIT license. See [LICENSE](LICENSE).
