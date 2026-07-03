# Drowsy-Driver-
A Deep Learning-based Driver Drowsiness Detection System using CNN, TensorFlow, OpenCV, and Haar Cascade. The model classifies eye states (open/closed) and detects prolonged eye closure from video input to identify driver fatigue, improving road safety through real-time computer vision and AI.

# 🚗 Driver Drowsiness Detection System

A Deep Learning based Driver Drowsiness Detection System that detects whether a driver's eyes are **Open** or **Closed** using a Convolutional Neural Network (CNN). The system processes images and videos to identify prolonged eye closure and alerts when drowsiness is detected.

---

## 📌 Project Overview

Driver fatigue is one of the major causes of road accidents worldwide. This project aims to reduce such accidents by monitoring the driver's eye state in real time.

The project consists of two stages:

1. Training a CNN model on eye images.
2. Detecting drowsiness from uploaded video using OpenCV and the trained model.

When both eyes remain closed for a predefined number of consecutive frames, the system displays a **DROWSINESS DETECTED!** warning.

---

## ✨ Features

- Eye Open/Closed Classification
- CNN-based Deep Learning Model
- Image Preprocessing
- Face Detection
- Eye Detection
- Video Processing
- Automatic Drowsiness Detection
- Saves Processed Output Video
- High Accuracy Binary Classification

---

## 🛠 Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

---

## 📂 Dataset

The model is trained using the **Closed Eyes in the Wild (CEW)** dataset.

Dataset contains two classes:

- Open Eyes
- Closed Eyes

Each image is:

- Grayscale
- Resized to **24 × 24 pixels**
- Normalized before training

---

## 🧠 CNN Architecture

The model consists of:

- Conv2D (32 Filters)
- Batch Normalization
- Conv2D (64 Filters)
- Batch Normalization
- MaxPooling
- Flatten Layer
- Dense (128 Neurons)
- Dropout (0.5)
- Output Layer (Sigmoid)

Loss Function:

- Binary Crossentropy

Optimizer:

- Adam

---

## 📹 Drowsiness Detection Pipeline

```
Video Input
      │
      ▼
Face Detection
      │
      ▼
Eye Detection
      │
      ▼
Eye Image Preprocessing
      │
      ▼
CNN Prediction
      │
      ▼
Open / Closed Classification
      │
      ▼
Closed Eye Counter
      │
      ▼
Drowsiness Alert
```

---

## 📁 Project Structure

```
Driver-Drowsiness-Detection/
│
├── dataset/
│   ├── open/
│   └── closed/
│
├── model/
│   └── drowsy_eye_model.keras
│
├── outputs/
│   └── processed_output.mp4
│
├── notebook.ipynb
├── train.py
├── detect.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Driver-Drowsiness-Detection.git
```

Move into the project directory

```bash
cd Driver-Drowsiness-Detection
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

### Step 1

Train the model

```bash
python train.py
```

### Step 2

Run drowsiness detection

```bash
python detect.py
```

Upload a video and the processed output will be generated.

---

## 📊 Model Output

The system predicts:

- Open Eye
- Closed Eye

If both eyes remain closed for more than the threshold number of frames, the system displays:

```
DROWSINESS DETECTED!
```

---

## 📈 Future Improvements

- Real-time webcam support
- Alarm sound notification
- Eye Aspect Ratio (EAR) implementation
- MediaPipe Face Mesh integration
- YOLO-based face detection
- Mobile deployment
- Raspberry Pi implementation
- TensorFlow Lite optimization

---

## 🤝 Contributing

Contributions are welcome.

Feel free to fork the repository, open issues, or submit pull requests.

---

## 📜 License

This project is released under the MIT License.

---

## 👨‍💻 Author

**Sahil Rajain**

M.Tech (Artificial Intelligence)
