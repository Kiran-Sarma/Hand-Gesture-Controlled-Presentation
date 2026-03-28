# Hand Gesture Controlled Presentation System

## 📌 Overview

This project allows you to control PowerPoint presentations using **hand gestures** through your webcam. It uses computer vision and hand tracking to navigate slides, draw on slides, and interact without a mouse or keyboard.

---

## 🚀 Features

* 👉 Next / Previous slide using gestures
* 🖊️ Draw annotations on slides
* ❌ Erase annotations
* 🎯 Pointer mode for highlighting
* 📷 Live webcam feed overlay
* 📂 File picker to select PowerPoint file

---

## 🛠️ Technologies Used

* Python
* OpenCV
* CVZone (Hand Tracking)
* MediaPipe
* Tkinter (File Dialog & Popups)
* Python-PPTX
* PyWin32 (PowerPoint Automation)

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone <your-repo-link>
cd StayNMeal
```

### 2. Create virtual environment

```bash
python -m venv venv
```

### 3. Activate virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

---

### 4. Install dependencies

```bash
pip install opencv-python cvzone mediapipe numpy pillow python-pptx pywin32 comtypes
```

---

## ▶️ How to Run

1. Navigate to project folder:

```bash
cd app/db
```

2. Run the script:

```bash
python presentation_controller.py
```

3. Select a `.pptx` file when prompted.

---

## 🎮 Gesture Controls

| Gesture           | Action         |
| ----------------- | -------------- |
| 👍 Thumb up       | Previous Slide |
| 🤙 Pinky up       | Next Slide     |
| ☝️ Index finger   | Draw           |
| ✌️ Index + Middle | Pointer        |
| 🤟 Last 3 fingers | Erase          |

---

## ⚠️ Requirements

* Microsoft PowerPoint must be installed (required for slide conversion)
* Webcam required
* Windows OS (due to PowerPoint COM usage)

---

## 🐞 Common Errors & Fixes

### ❌ No module named 'cv2'

```bash
pip install opencv-python
```

### ❌ No module named 'cvzone'

```bash
pip install cvzone mediapipe
```

### ❌ Webcam not detected

* Check camera permissions
* Close other apps using camera

### ❌ PowerPoint error

* Ensure Microsoft PowerPoint is installed

---

## 📁 Project Structure

```
StayNMeal/
│
├── app/
│   └── db/
│       └── presentation_controller.py
│
├── venv/
└── README.md
```

---

## 💡 Future Improvements

* Cross-platform support (Linux/Mac)
* Voice commands integration
* Gesture customization
* UI enhancements

---

## 👨‍💻 Author

Kiran Sharma

---

## ⭐ Acknowledgements

* OpenCV community
* CVZone library
* MediaPipe by Google

---
