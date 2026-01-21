This project demonstrates real-time face detection using OpenCV and Haar Cascade classifiers. It captures live video from a webcam, processes each frame, and detects human faces by drawing bounding boxes around them.

This is a beginner-friendly computer vision project suitable for learning OpenCV fundamentals.

Features

Real-time webcam face detection

Uses Haar Cascade pre-trained model

Lightweight and fast

Beginner-friendly Python code

Works on most webcams

Technologies Used

Python 3

OpenCV (cv2)

Haar Cascade Classifier

Project Structure

face-detection-opencv/
│── face_detector.py
│── README.md
│── .gitignore

Installation
git clone https://github.com/YOUR_USERNAME/face-detection-opencv.git
cd face-detection-opencv

Install dependencies
pip install opencv-python

How to Run the Project
python face_detector.py

Exit the program
Press the ESC key to stop the program and close the webcam window.

How It Works
The webcam captures live video frames

Each frame is converted to grayscale

Histogram equalization improves contrast

Haar Cascade detects faces

Rectangles are drawn around detected faces


Future Improvements

Add eye detection

Save detected faces as images

Use deep learning models (DNN / MediaPipe)

Convert to a GUI application