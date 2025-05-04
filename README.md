# 🔍 Vision Stick – A Smart Support System for Fearless Steps

### Empowering Visually Impaired Individuals with AI and Computer Vision

---

## 📌 Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Hardware Requirements](#hardware-requirements)
- [Software Requirements](#software-requirements)
- [Installation](#installation)
- [Usage Instructions](#usage-instructions)
- [Project Architecture](#project-architecture)
- [Results](#results)
- [Future Work](#future-work)
- [Contributors](#contributors)
- [References](#references)

---

## 📖 Project Overview

**Vision Stick** is an intelligent assistive device built for the visually impaired. It utilizes **YOLOv8 Nano object detection**, voice feedback to enhance independent mobility and environmental awareness.

Traditional aids like white canes or guide dogs are helpful but come with limitations such as tactile-only sensing or high cost and accessibility. Vision Stick addresses these gaps by combining **Computer Vision**, **AI**, and **IoT** in a lightweight, affordable, and portable form factor.

---

## 🚀 Features

- ✅ Real-time **object detection** using YOLOv8 Nano   
- 🔊 **Text-to-Speech** feedback for identified objects  
- 📷 Camera-based visual recognition  
- 🔋 Low power consumption (Edge AI optimized)  
- 🦼 Lightweight and **portable** design  
- 🔁 Expandable for GPS navigation and obstacle classification  

---

## 🛠️ Tech Stack

| Technology         | Usage                          |
|--------------------|--------------------------------|
| Python             | Core programming language      |
| OpenCV             | Camera and image processing    |
| YOLOv8 Nano        | Object detection model         |
| PyTorch / Ultralytics | Deep learning framework   |
| gTTS / pyttsx3     | Voice feedback (TTS)           |
| SpeechRecognition  | Voice command input            |
| Raspberry Pi / Jetson Nano | Edge device (hardware) |
| Arduino (optional) | Obstacle sensing and control   |

---

## 🔌 Hardware Requirements

- Raspberry Pi 5 / Jetson Nano / Edge AI Device  
- USB Camera or Pi Camera  
- Microphone   
- Power Bank or Battery Pack  
- Optional: Ultrasonic sensors, Arduino, GPS module  

---

## 💻 Software Requirements

- Python 3.8+  
- OpenCV  
- PyTorch  
- YOLOv8 (`ultralytics` library)  
- gTTS or pyttsx3  
- SpeechRecognition  
- NumPy, pandas  
- Flask (optional for GUI/app control)  

---

## ⚙️ Installation

```bash
# Clone the repository
git clone https://github.com/Dhanush0213/Vision_Stick.git
cd Vision_Stick

# Create virtual environment
python -m venv venv
source venv/bin/activate   # Linux/macOS
venv\Scripts\activate      # Windows

# Install dependencies
pip install -r requirements.txt

# Download YOLOv8 weights (Nano version)
wget https://github.com/ultralytics/assets/releases/download/v0.0.0/yolov8n.pt
```

---

## 🧭 Usage Instructions

1. **Connect Camera and Microphone** to your device.  
2. Run the main detection file:
   ```bash
   python main.py
   ```
3. Speak voice commands like “detect object”, “what’s ahead”, or use wake phrases.  
4. Listen to voice feedback describing detected objects and directions.  

---

## 🧠 Project Architecture

```
Camera Input
     ↓
YOLOv8 Nano Model (Real-time Object Detection)
     ↓
Speech Feedback Module (gTTS or pyttsx3)
     ↓
Voice Command Module → Command Recogniti
Action Output: Voice reply or assistive response
```

Optional Modules:
- GPS + Navigation API  
- Obstacle sensor via Arduino  
- Multilingual voice support  

---

## 📊 Results

- Achieved an average **object detection accuracy of 85%** in real-time conditions  
- **Response latency**: ~0.5 seconds on Raspberry Pi 4  
- Successfully tested with **10+ real-world object categories** (vehicles, humans, animals, poles, benches, etc.)   
- Designed for **daily use** with an ergonomic and lightweight build  

---

## 🌱 Future Work

- 🔭 Integration of **GPS & route guidance**  
- 🧠 Advanced **obstacle classification** (e.g., moving vs static)  
- 🌐 **Multilingual voice support** for wider accessibility  
- ⚡ Further optimize Edge AI performance  
- 🎨 Better **design and casing** for water resistance and portability  
- 📱 Companion **mobile app** for tracking and configuration  

---

## 👥 Contributors

- **D.DHANUSH** – Project Lead, ML Developer  
- **U.PavanKumar**,**A.J.JafferSiddque** – Hardware Integration, Voice Interface, Documentation  

---

## 📚 References

Below are the research papers and articles that inspired and supported the development of the **Vision Stick – A Smart Walking Stick for the Visually Impaired**:

1. **Smart Walking Stick Using Ultrasonic Sensors and Arduino**  
   [ResearchGate](https://www.researchgate.net/publication/320836040_Smart_Walking_Stick_for_Visually_Impaired_People_Using_Ultrasonic_Sensors_and_Arduino)

2. **Review of Navigation Assistive Tools for the Visually Impaired**  
   [PubMed Central (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9606951/)

3. **Raspberry Pi-Powered IoT Device for Blind Navigation Using MobileNetV3-SSD Image Processing**  
   [IEEE Xplore](https://ieeexplore.ieee.org/document/10303636)

4. **Smart Assistive System for Visually Impaired People: Obstruction Avoidance Through Object Detection and Classification**  
   [IEEE Xplore](https://ieeexplore.ieee.org/document/9691323)

5. **Voice Helper: A Mobile Assistive System for Visually Impaired Persons**  
   [IEEE Xplore](https://ieeexplore.ieee.org/document/7363253)

6. **Intelligent Walking Stick for Blind People Using Arduino**  
   [IJERA](https://www.ijera.com/papers/vol10no3/Series-1/I1003014245.pdf)

7. **A Smart Walking Stick With Ultrasonic Sensor for Supporting the Visually Impaired People**  
   [African Journal of Biomedical Research](https://africanjournalofbiomedicalresearch.com/index.php/AJBR/article/view/3356)

8. **A Project-Based Lab Report on Smart Blind Stick Using Arduino**  
   [Academia.edu](https://www.academia.edu/42661755/A_Project_Based_Lab_Report_On_SMART_BLIND_STICK_USING_AURDINO_SUBMITTED_BY)

9. **A Research Paper on Smart Blind Stick**  
   [IJRASET](https://www.ijraset.com/research-paper/a-research-paper-on-smart-blind-stick)

10. **Design and Development of Smart Blind Stick for Visually Impaired People**  
    [IOP Science](https://iopscience.iop.org/article/10.1088/1757-899X/1305/1/012032)

---

## 📝 License

This project is open-source under the **MIT License**.  
Feel free to use, modify, and distribute with credit.

