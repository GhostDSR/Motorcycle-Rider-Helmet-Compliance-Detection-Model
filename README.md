🚀 Motorcycle Rider & Helmet Compliance Detection System

A deep learning–based multi-class object detection system built using Ultralytics YOLOv8, designed to detect:

🏍️ Motorcycles

👤 Drivers

👥 Passengers

🪖 Helmet compliance (with / without helmet)

This system can process images and traffic videos to automatically detect helmet violations in real time.
📌 Project Objective

To develop an intelligent traffic monitoring solution capable of:

Detecting two-wheeler riders

Identifying helmet usage

Detecting helmet violations

Processing real-world traffic videos

This can be used in:

Smart city surveillance

Traffic law enforcement

Road safety analytics
🧠 Model Architecture

Base Model: YOLOv8 (Nano version for lightweight GPU training)

Framework: PyTorch

Hardware Used:

GTX 1650 (4GB VRAM)

8GB RAM

Windows OS

The model was trained on a custom annotated dataset containing 7 classes:
0: driver_with_helmet  
1: bike  
2: driver  
3: passenger_with_helmet  
4: passenger  
5: driver_without_helmet  
6: passenger_without_helmet
HelmetDetection Project/
│
├── HelmetDetection Dataset/
│
├── training_results/
│     ├── weights/
│     │     ├── best.pt
│     │     └── last.pt
│     ├── results.png
│
├── predictions/
│
├── train.ipynb
└── README.md
The model supports:

Image prediction

Video prediction

Real-time webcam detection
📊 Results

Successfully detects rider helmet compliance in traffic scenes

Works on real-world YouTube traffic footage

Robust to moderate lighting variation
![helmet1](https://github.com/user-attachments/assets/52685cfc-c0b7-442a-bb48-faba9a2dfde1)
📚 Technologies Used

Python

PyTorch

Ultralytics YOLOv8

OpenCV

NumPy
