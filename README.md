# TOONMORPH: Human-to-Cartoon Conversion with Emotion & Pose Detection

## 📖 Abstract

ToonMorph is an AI-powered web application that converts human images into expressive cartoon avatars while preserving facial emotions and body posture. The system integrates cartoonization, emotion detection, and pose estimation to generate personalized cartoon representations.

Using deep learning and computer vision techniques, ToonMorph supports multiple artistic styles including Comic, Anime, and Sketch transformations. The project enhances avatar expressiveness by incorporating emotion recognition and pose analysis, making the generated outputs more meaningful and context-aware.

The application is deployed through a user-friendly Streamlit interface that allows users to upload images and receive real-time cartoonized outputs along with emotion and pose analysis.

---

## 🎯 Objectives

* Develop a lightweight cartoonization engine supporting multiple artistic styles.
* Detect and preserve facial emotions during cartoon generation.
* Integrate pose estimation to retain body posture and gestures.
* Create a seamless web-based interface for image upload and processing.
* Ensure efficient deployment using optimized AI models.
* Provide applications in education, storytelling, entertainment, and digital media.

---

## ✨ Features

### 🎨 Cartoonization

Convert real human images into:

* Comic Style
* Anime Style
* Sketch Style

### 😊 Emotion Detection

Recognizes emotions such as:

* Happy
* Sad
* Angry
* Fear
* Surprise
* Neutral
* Disgust

### 🕺 Pose Detection

Classifies human poses including:

* Standing
* Sitting
* Walking
* Sleeping

### 🌐 Interactive Web Interface

* Image Upload
* Real-Time Processing
* Output Visualization
* Download Results

---

## 🏗️ System Architecture

The ToonMorph architecture consists of three major AI modules:

### 1. Image-to-Cartoon Conversion

* Comic Style using TensorFlow Lite
* Anime Style using AnimeGAN2
* Sketch Style using Computer Vision techniques

### 2. Emotion Detection

* DeepFace-based emotion recognition
* FER2013 dataset support
* Emotion annotation and visualization

### 3. Pose Detection

* MoveNet pose estimation model
* Human keypoint detection
* Rule-based pose classification

All modules are integrated into a Streamlit application that manages image upload, transformation processing, and result visualization.

---

## 🛠️ Technologies Used

| Category          | Technology                 |
| ----------------- | -------------------------- |
| Language          | Python                     |
| Frontend          | Streamlit, HTML, CSS       |
| Computer Vision   | OpenCV                     |
| Deep Learning     | TensorFlow, PyTorch        |
| Cartoonization    | TensorFlow Lite, AnimeGAN2 |
| Emotion Detection | DeepFace                   |
| Pose Detection    | MoveNet                    |
| Version Control   | Git & GitHub               |

---

## 📂 Project Structure

```text
ToonMorph/
│
├── app.py
├── requirements.txt
├── README.md
│
├── cartoonization/
│   ├── comic_style/
│   ├── anime_style/
│   └── sketch_style/
│
├── emotion_detection/
│
├── pose_detection/
│
├── outputs/
│
├── report/
│   └── ToonMorph_Report.pdf
│
└── poster/
    └── ToonMorph_Poster.png
```

---

## 📸 Output Results

### Comic Style Conversion

<img width="1049" height="800" alt="output1" src="https://github.com/user-attachments/assets/9555d248-eeb9-410e-80ee-20074567dad1" />

### Anime Style Conversion

<img width="1069" height="836" alt="output3" src="https://github.com/user-attachments/assets/e74dca92-eeb2-4b51-8593-57aae6e32d91" />

### Sketch Style Conversion

<img width="1031" height="852" alt="output2" src="https://github.com/user-attachments/assets/596a6b3c-94a4-4fa7-90d4-440f2a7290ce" />

### Emotion Detection

<img width="553" height="237" alt="image" src="https://github.com/user-attachments/assets/576dbb50-741d-44da-beb5-d5a9118bf072" />

### Pose Detection

<img width="1052" height="763" alt="output 4" src="https://github.com/user-attachments/assets/d35d57b2-a3d3-46b1-8994-3cb05af587ff" />


---

## 📌 Project Poster

<img width="2245" height="1587" alt="“ToonMorph” Human-to-Cartoon Conversion with Emotion   Pose Detection In-House Project" src="https://github.com/user-attachments/assets/a06e5454-e527-40ba-8931-087d42c5b785" />

---

## 📄 Project Report

The detailed project report can be accessed below:

📄 **[ToonMorph Project Report](report/ToonMorph_Report.pdf)**

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/ToonMorph.git
cd ToonMorph
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

---

## 🚀 Workflow

1. Upload a human image.
2. Select the desired cartoon style.
3. Detect facial emotions.
4. Estimate body pose.
5. Generate the cartoonized output.
6. View and download results.

---

## 🎯 Applications

* Digital Avatar Generation
* Storytelling & Animation
* Education
* Human-Computer Interaction
* Mental Health Support
* Entertainment & Social Media

---

## 👨‍💻 Team Members

* Sadhika Jain
* Vaishnavi Kshirsagar
* Yukta Shah
* Shefali Jaiswal

### Project Guide

**Prof. Madhura Phatak**

---

## 🔮 Future Enhancements

* Real-time webcam support
* Video cartoonization
* Additional cartoon styles
* Mobile application deployment
* 3D avatar generation
* Improved emotion and pose recognition

---

## 📜 License

This project was developed as part of a Bachelor's Engineering Capstone Project and is intended for academic and research purposes.
