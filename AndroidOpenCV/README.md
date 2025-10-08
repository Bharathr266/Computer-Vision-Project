# Computer Vision Project with OpenCV

## Overview
This project demonstrates the use of **OpenCV** for image processing in an **Android application**. OpenCV (Open Source Computer Vision Library) is an open-source library for **computer vision and machine learning**, supporting platforms like **Windows, Linux, Android, and iOS**.

The project was developed as part of a university course, using **OpenCV version 3.4.7** due to compatibility considerations with Android.

---

## Project Structure
Computer-Vision-Project/
│
├── android/ # Android Studio project with OpenCV
├── web/ # Web demo using OpenCV.js + TypeScript
├── screenshots/ # Screenshots or GIFs of app functionality
├── README.md # This file
└── LICENSE

---

## Features

### 1. Camera Integration
- **JavaCameraView** is used to display the live camera feed.  
- **SetOnTouchListener** detects user interaction to switch between filters.

### 2. Image Processing Filters
All processing is performed on **Mat objects**, which are n-dimensional dense arrays representing frames.

#### **Color Space Conversion**
- Function: `Imgproc.cvtColor()`  
- Converts images between different color spaces.  
- Parameters: source Mat, destination Mat, conversion type constant.

#### **Edge Detection**
- Function: `Imgproc.Canny()`  
- Detects edges in images.  
- Parameters: source Mat, destination Mat, lower and upper threshold values.

#### **Color Mapping**
- Function: `Imgproc.applyColorMap()`  
- Applies different color maps to the image.  
- Parameters: source Mat, destination Mat, color map constant.

---

## Screenshots

![Screenshot](https://i.ibb.co/1R8gYW1/1.jpg)  
![Screenshot](https://i.ibb.co/c8Mcdpd/2.jpg)  
![Screenshot](https://i.ibb.co/J3B74D0/3.jpg)  
![Screenshot](https://i.ibb.co/xHhMKrL/4.png)

---

## Setup Instructions

### Android App
1. Open the `android/` folder in **Android Studio**.  
2. Ensure **NDK and OpenCV SDK** are installed.  
3. Sync Gradle and build the project.  
4. Run on an Android device or emulator.

### Web Demo
1. Open the `web/` folder in a browser.  
2. Ensure `opencv.js` is included in the project.  
3. Open `index.html` to see the live demo.

---

## Architecture Overview
- **Android**: Uses JNI to interface with native C++ OpenCV functions.  
- **Web**: Uses OpenCV.js with TypeScript for image processing.  
- Frame flow: Camera → Mat object → Filter processing → Display output.

---

## License
This project is created for educational purposes.

