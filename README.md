# YOLO Real-Time Object Detection

A real-time object detection system using YOLO and OpenCV that can detect objects through images and live webcam feed with bounding boxes, labels, and confidence scores.

---

## 🚀 Overview

This project demonstrates how to use a pre-trained YOLO model to perform object detection in real time using a webcam or on static images. The system identifies objects, draws bounding boxes, and displays labels with confidence scores.

---

## 📷 Project Preview

### Image Detection
![Image Detection](images/image1.png)

### Real-Time Webcam Detection
![Webcam Detection](images/image2.png)

## 🧰 Requirements

Before running the project, make sure you have the following installed:

- Python (3.8 or above)
- Pip (Python package manager)
- Webcam (for real-time detection)

---

## 📦 Installation Steps

Follow these steps to set up the project:

1. Install Python on your system if not already installed.

2. Create a virtual environment (recommended for clean setup).

3. Install required dependencies:
   - Ultralytics (YOLO implementation)
   - OpenCV (for image and video processing)

4. Verify installation by checking that all libraries are successfully installed without errors.

---

## ⚙️ How to Run the Project

### 1. Image Detection
- Place your image in the project folder or a data directory.
- Run the image detection script.
- The system will process the image and display detected objects with bounding boxes.

---

### 2. Real-Time Webcam Detection
- Connect your webcam.
- Run the webcam detection script.
- The system will open a live camera window.
- It will continuously detect objects in real time.

---

## 🎯 Controls

- Press **Q** to exit the webcam window.
- Ensure proper lighting for better detection accuracy.
- Use correct camera index if multiple cameras are available.

---

## 📁 Project Features

- Real-time object detection
- Image-based detection support
- Bounding box visualization
- Confidence score display
- Lightweight and fast processing

---

## 📌 Notes

- First run may take time due to model download.
- Ensure stable Python environment to avoid dependency issues.
- GPU support (optional) can improve performance.

---

## 🧠 Tech Stack

- YOLO (Ultralytics)
- OpenCV
- Python
- PyTorch (backend engine)

---

## 📷 Output

The system detects objects such as people, vehicles, animals, and more, and highlights them with labels and confidence scores in real time.

---

## 👨‍💻 Author

Developed as a computer vision project for learning and real-time object detection using deep learning.