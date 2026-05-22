# HandSign-Driven Electrical Device Controller

Control electrical devices wirelessly using **hand gestures**, **voice commands**, or a **web portal** — powered by MediaPipe, OpenCV, Python, and Arduino.

---

## Overview

This project lets you control up to 4 home appliances without touching any switch. A webcam detects how many fingers you're holding up, maps that to a device command, and wirelessly sends the signal to a relay circuit via RF (433 MHz) communication. Voice control is also supported as an alternative input method.

Three control modes are available:

- **Hand Gesture** — raise 1–4 fingers to toggle devices
- **Voice Command** — speak a command into your microphone
- **Web Portal** — a Streamlit-based UI for manual device control

---

## How It Works

```
Webcam / Mic
     │
     ▼
Python Script (MediaPipe / SpeechRecognition)
     │  detects gesture or voice command
     ▼
Arduino Nano  ──►  HT12E Encoder  ──►  433 MHz RF Transmitter
                                              │
                                    (wireless transmission)
                                              │
                                              ▼
                                   433 MHz RF Receiver
                                              │
                                       HT12D Decoder
                                              │
                                       Relay Circuit
                                  ┌─────┬─────┬─────┐
                                Dev 1  Dev 2 Dev 3 Dev 4
```

**Gesture → Device mapping:**

| Fingers Raised | Device  |
| :------------: | :------ |
|       1        | Fan     |
|       2        | Light 1 |
|       3        | Light 3 |
|       4        | Light 4 |

Each command **toggles** the device (ON → OFF → ON).

---

## Project Structure

```
handsign-device-controller/
│
├── arduino/
│   └── device_controller.ino        # Upload this to the Arduino Nano
│
├── python/
│   ├── hand_gesture_recognition.py  # Standalone hand gesture control
│   ├── speech_control.py            # Standalone voice control
│   └── smart_home_portal.py         # Streamlit web portal (manual control)
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Hardware Required

| Component                              | Quantity |
| :------------------------------------- | :------: |
| Arduino Nano                           |    1     |
| 433 MHz RF Transmitter + Receiver pair |  1 each  |
| HT12E Encoder IC                       |    1     |
| HT12D Decoder IC                       |    1     |
| 4-Channel Relay Module                 |    1     |
| Breadboard + jumper wires              |    —     |
| Webcam (built-in or USB)               |    1     |
| Microphone                             |    1     |
| 5V Power Supply / USB                  |    1     |
| Electrical loads (bulbs, fan, etc.)    | up to 4  |

---

## Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/Akshat1508/handsign-arduino-controller.git
cd handsign-arduino-controller
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** On Windows, `PyAudio` (required by `SpeechRecognition` for microphone input) may need a separate install:
>
> ```bash
> pip install pipwin
> pipwin install pyaudio
> ```

### 4. Upload Arduino code

- Open `arduino/device_controller.ino` in the **Arduino IDE**
- Select board: **Arduino Nano**
- Select the correct COM port
- Click **Upload**

---

## Running the Project

> Before running any Python script, connect the Arduino via USB and note its COM port (e.g., `COM8` on Windows, `/dev/ttyUSB0` on Linux/Mac).

### Option A — Hand Gesture Control

```bash
python python/hand_gesture_recognition.py
```

- A webcam window opens with live hand landmark overlay
- Hold up 1–4 fingers in front of the camera
- A command is sent to the Arduino every 3 seconds
- Press `q` to quit

### Option B — Voice Control

```bash
python python/speech_control.py
```

- Speak `111`, `222`, `333`, or `444` to toggle devices 1–4 respectively
- Say `close` to exit the program

### Option C — Web Portal

```bash
streamlit run python/smart_home_portal.py
```

- Opens in your browser at `http://localhost:8501`
- Enter your Arduino COM port in the sidebar and click **Connect to Arduino**
- Use the toggle buttons to control each device manually

---

## Configuration

**COM Port:** Update the serial port in any script to match your system:

```python
# Windows
arduino = serial.Serial('COM8', 9600)

# Linux / Mac
arduino = serial.Serial('/dev/ttyUSB0', 9600)
```

**Gesture send interval:** By default a gesture command is sent every 3 seconds. Adjust in `hand_gesture_recognition.py`:

```python
if current_time - last_sent_time >= 3:  # change 3 to desired seconds
```

---

## Dependencies

| Library                 | Purpose                                            |
| :---------------------- | :------------------------------------------------- |
| `opencv-contrib-python` | Webcam capture & image display                     |
| `mediapipe`             | Real-time hand landmark detection                  |
| `pyserial`              | Serial communication with Arduino                  |
| `SpeechRecognition`     | Voice-to-text conversion                           |
| `pyttsx3`               | Text-to-speech (available for future TTS feedback) |
| `streamlit`             | Web portal UI                                      |
| `numpy`, `Pillow`       | Image processing utilities                         |

---

## License

This project is open-source and available under the [MIT License](LICENSE).
