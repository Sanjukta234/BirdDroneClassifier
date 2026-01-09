🦅🚁 Bird vs Drone Classifier (YOLOv8)

This project implements a real-time Bird vs Drone classification system using YOLOv8.
The goal is to detect and classify birds and drones in images or video streams, which is useful for airspace monitoring, security, and wildlife protection.

🚀 Features

YOLOv8-based object detection

Custom-trained model for Bird and Drone classes

Image and video inference

Pretrained weights included

Modular project structure

Ready for real-time deployment

🛠️ Tech Stack

Python 3

YOLOv8 (Ultralytics)

PyTorch

OpenCV

NumPy

Flask / Streamlit (optional app layer)

📂 Project Structure
BirdDroneClassifier/
│
├── data/                    # Dataset (images & labels)
├── notebooks/               # Experiments & training notebooks
├── runs/detect/             # YOLOv8 inference outputs
├── src/                     # Source utilities (if any)
│
├── app.py                   # Inference / application entry point
├── yolo.py                  # YOLO model loading & inference
├── yolotest.py              # Model testing script
├── data.yaml                # Dataset configuration
│
├── bird_drone_best.pth      # Trained model weights
├── yolov8n.pt               # YOLOv8 pretrained weights
├── requirements.txt         # Dependencies
└── README.md

🧠 Model Details

Architecture: YOLOv8

Classes:

0 → Bird

1 → Drone

Framework: Ultralytics YOLOv8 (PyTorch)

Training Config: data.yaml

Best Model: bird_drone_best.pth

📊 Dataset Configuration (data.yaml)
train: data/train/images
val: data/val/images

nc: 2
names: ['bird', 'drone']

▶️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/Sanjukta234/BirdDroneClassifier.git
cd BirdDroneClassifier

2️⃣ Create Virtual Environment (Recommended)
python -m venv venv
source venv/bin/activate    # Linux / Mac
venv\Scripts\activate       # Windows

3️⃣ Install Dependencies
pip install -r requirements.txt

🔍 Run Inference
🔹 Image Detection
python yolo.py --source data/test/image.jpg

🔹 Video Detection
python yolo.py --source data/test/video.mp4

🔹 Test Script
python yolotest.py

🌐 Run Application
python app.py


Then open:

http://127.0.0.1:5000/

📈 Output

Bounding boxes with class labels (Bird / Drone)

Confidence scores

Saved detection results in:

runs/detect/

🔮 Future Enhancements

Live CCTV / RTSP stream support

Deployment on edge devices (Jetson, Raspberry Pi)

Model optimization (TensorRT / ONNX)

Sound-based drone detection integration

Cloud deployment

👩‍💻 Author

Sanjukta Bag
GitHub: Sanjukta234

