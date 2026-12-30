# 🍽️ Smart Mess Management System

### AI-Powered Food Waste Detection and Monitoring System

## 📌 Overview

The **Smart Mess Management System** is an AI-based project designed to reduce food wastage in college mess facilities. It uses computer vision and artificial intelligence to detect leftover food on plates and identify students through a camera-based monitoring system.

The system aims to encourage responsible food consumption, minimize unnecessary food waste, and make mess management smarter and more efficient.

## 🎯 Objectives

- Detect leftover food on plates using AI.
- Monitor food wastage in the college mess.
- Identify students using a face detection system.
- Promote awareness about food wastage.
- Develop a smart and automated mess monitoring solution.

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| Raspberry Pi 3 | Main processing unit |
| USB Webcam w100 | Capturing plate images |
| USB Webcam w100 | Student face detection |
| Dustbin | Collecting leftover food |
| Mechanical Trapdoor | Temporary plate holding and release mechanism |
| LED | Visual indication |
| Buzzer | Alert notification |

## 💻 Software & Technologies

- **Python** – Programming language
- **MobileNetV2** – AI-based object detection
- **OpenCV** – Image processing and computer vision
- **Raspberry Pi OS** – Operating system
- **Face Detection** – Student identification module

## ⚙️ Working Principle

1. A student places their plate at the designated monitoring station.
2. The USB Webcam w100 captures an image of the leftover food.
3. The MobileNetV2 AI model processes the image and detects food waste.
4. The USB webcam w100 captures the student's face for identification.
5. The system evaluates the amount of leftover food against a predefined threshold.
6. If excessive food waste is detected, the system can generate an alert using an LED or buzzer.
7. The collected information can be used for monitoring and improving food-waste management.

## 🔄 System Architecture

```text
       Student
          |
          v
     Plate Monitoring
          |
          v
  USB Webcam w100
          |
          v
    Raspberry Pi 5
          |
          v
   MobileNetV2 Food Detection
          |
          v
  Food Waste Analysis
          |
          +----------------+
          |                |
          v                v
    USB Webcam       Threshold Check
          |                |
          v                v
    Face Detection    Waste Evaluation
          |                |
          +--------+-------+
                   |
                   v
              Alert System
             (LED / Buzzer)
                   |
                   v
           Waste Monitoring
```

## 📂 Project Structure

```text
Smart-Mess-Management-System/
│
├── README.md
├── hardware/
│   └── circuit_diagram/
│
├── software/
│   ├── food_detection/
│   ├── face_detection/
│   └── main.py
│
├── models/
│   └── MobileNetV2_model.pt
│
├── images/
│   └── project_setup.jpg
│
└── documentation/
    └── project_report.pdf
```

*Note: The folder structure is a suggested organization. Update it according to the actual files in your repository.*

## 🌱 Expected Outcomes

- Reduction in food wastage.
- Improved awareness among students.
- Automated food-waste monitoring.
- Better management of college mess facilities.
- Contribution towards sustainable food consumption.

## 🚀 Future Scope

- Development of a real-time food-waste analytics dashboard.
- Integration with a student database.
- Generation of individual and overall waste reports.
- Improved AI accuracy for different food items.
- Integration with a cloud-based monitoring platform.

## 👨‍💻 Project Team

**Project Name:** Smart Mess Management System

**Domain:** Artificial Intelligence | IoT | Computer Vision | Automation

**Platform:** Raspberry Pi 3

## 📄 License

This project is developed for educational and research purposes. You are welcome to explore and improve the implementation.

---

⭐ **Our Mission:** Reduce Food Waste, Promote Smart Consumption, and Build a Sustainable Future!
