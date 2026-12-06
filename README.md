# Smart Waste Monitoring (AIoT)
 
Real-time waste detection and classification using **YOLO** (Ultralytics) and **OpenCV**. Detection counts are sent every 20 seconds to a **ThingSpeak** channel (simulated cloud dashboard). The IoT side (smart bin with ESP32 and sensors) is simulated on Wokwi.
 
## Resources
 
| Resource | Description | Link |
|---|---|---|
| Circuit diagram | Wokwi simulation of the smart bin (ESP32 + sensors) | [Open in Wokwi](https://wokwi.com/projects/482603340616457217) |
| Cloud dashboard | ThingSpeak channel (simulated cloud) | [View channel](https://thingspeak.mathworks.com/channels/3610925) |
| Image dataset | Waste images for training the detection model | [Download dataset.zip](https://sortwaste.di.ubi.pt/datasets/dataset.zip) |
| Video dataset | Original videos for testing the detection pipeline | [Download original_videos.zip](https://sortwaste.di.ubi.pt/datasets/original_videos.zip) |
 
## How it works
 
```
Video / RTSP camera  ->  YOLO detection  ->  Count per class  ->  ThingSpeak (every 20 s)
```
 
1. `detection.py` reads frames from an MP4 file (simulation mode) or an RTSP camera.
2. The trained model (`models/best.pt`) detects waste items in each frame (confidence threshold 0.5).
3. Detections are counted per class and displayed live with bounding boxes.
4. Every 20 seconds, the counts are posted to ThingSpeak (one field per class).
 
## Detected classes
 
| ThingSpeak field | Class |
|---|---|
| field1 | PET |
| field2 | HDPE |
| field3 | Mixed Soft Plastic |
| field4 | ECAL |
| field5 | Metal |
| field6 | Cardboard |
| field7 | Mixed Rigid Plastic |
| field8 | PET Oil |
 
## Project structure
 
```
.
├── detection.py                 # Real-time detection + ThingSpeak upload
├── yolo train.ipynb             # Model training notebook
├── models/
│   └── best.pt                  # Trained YOLO weights
├── iot_diagram_cloud_part.md    # IoT / cloud resources
├── requirements.txt
├── .env.example                 # Environment variables template
└── .gitignore
```
 
## Installation
 
```bash
git clone https://github.com/mounder10-Se/aiot-smart-waste-detection.git
cd aiot-smart-waste-detection
 
python -m venv venv
# Windows: venv\Scripts\activate
# Linux/macOS: source venv/bin/activate
 
pip install -r requirements.txt
```
 
## Configuration
 
Copy `.env.example` to `.env` and fill in your values:
 
```
RTSP_URL=rtsp://your-camera-address
THINGSPEAK_API_KEY=your_write_api_key
VIDEO_PATH=path/to/video.mp4
```
 
> The `.env` file contains your API key and is excluded from Git. Never publish it.
 
## Usage
 
1. Download the test videos from the **Video dataset** link above and set `VIDEO_PATH` in `.env`.
2. In `detection.py`, choose the source:
   - `simulate = True` for the MP4 video
   - `simulate = False` for the RTSP camera
3. Run:
 
```bash
python detection.py
```
 
Press **q** in the video window to quit.
 
## Model training
 
The model was trained in `yolo train.ipynb` with the following setup:
 
| Parameter | Value |
|---|---|
| Base model | `yolo26n.pt` (Ultralytics) |
| Epochs | 100 (early stopping, patience 25) |
| Image size | 640 |
| Batch size | 16 |
| Mixed precision (AMP) | Enabled |
| Seed | 42 |
| Dataset split | train / val / test (YOLO format) |
 
To retrain, download the **Image dataset** above, extract it in the project folder, and run the notebook (a GPU is recommended).
 
## Tech stack
 
- Python
- Ultralytics YOLO
- OpenCV
- ThingSpeak (cloud dashboard)
- ESP32 and Wokwi (IoT simulation)
- python-dotenv
 
## Author
 
**Moundir Semroune**
Master 2 student in Data Science and Artificial Intelligence, Université Abdelhamid Mehri Constantine 2.
 
GitHub: [mounder10-Se](https://github.com/mounder10-Se)
 
