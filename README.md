# 🚦 Corner Stone — Traffic Violation Detection System

An ML-powered traffic surveillance system that automatically detects and records speed violations, red light running, and helmet non-compliance using computer vision.

---

## Overview

Corner Stone processes live or recorded traffic footage and uses YOLO-based object detection combined with OpenCV to identify traffic violations in real time. When a violation is detected, the system captures and saves image or video evidence for further review or enforcement.

---

## Features

- **Speed violation detection** — estimates vehicle speed from video frames and flags vehicles exceeding the limit
- **Red light violation detection** — tracks vehicles crossing intersections during red signals
- **Helmet violation detection** — identifies motorcyclists not wearing helmets
- **Evidence capture** — automatically saves annotated images or video clips of each detected violation
- **Real-time processing** — works on live camera feeds as well as pre-recorded footage

---

## Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3.x |
| Object Detection | YOLOv8 / YOLOv5 |
| Computer Vision | OpenCV |
| ML Framework | PyTorch / Ultralytics |
| Evidence Storage | Local filesystem (images / video clips) |

---

## Project Structure

```
corner_stone_project/
├── models/               # YOLO model weights
├── data/                 # Sample input videos and images
├── output/               # Saved violation evidence
├── src/
│   ├── detect.py         # Main detection pipeline
│   ├── speed.py          # Speed estimation module
│   ├── red_light.py      # Red light violation logic
│   ├── helmet.py         # Helmet detection module
│   └── utils.py          # Helper functions
├── requirements.txt
└── README.md
```

---

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/corner_stone_project.git
   cd corner_stone_project
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download model weights**
   Place your YOLO `.pt` weight files inside the `models/` directory.

---

## Usage

Run detection on a video file:
```bash
python src/detect.py --source data/sample_traffic.mp4
```

Run on a live camera feed:
```bash
python src/detect.py --source 0
```

Specify violation types to detect:
```bash
python src/detect.py --source data/sample.mp4 --detect speed redlight helmet
```

Saved evidence will appear in the `output/` folder, organized by violation type and timestamp.

---

## Output

For each detected violation the system saves:
- An annotated image or video clip with bounding boxes and labels
- Timestamp and violation type metadata
- Vehicle location within the frame

Example output filenames:
```
output/speed/2024-03-15_14-32-01_speed.jpg
output/redlight/2024-03-15_14-35-44_redlight.mp4
output/helmet/2024-03-15_14-41-09_helmet.jpg
```

---

## Requirements

- Python 3.8+
- OpenCV 4.x
- Ultralytics (YOLOv8) or YOLOv5
- PyTorch
- NumPy

Install all at once:
```bash
pip install ultralytics opencv-python numpy torch
```

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

## License

[MIT](LICENSE)
