# 🩺 DermaVision AI

### Multilingual AI-Powered Skin Disease Detection & Healthcare Assistance

DermaVision AI is an AI-powered dermatology assistance system that analyzes uploaded skin images using **deep learning** to classify possible skin conditions. It provides disease predictions, confidence scores, multilingual explanations, home-care guidance, urgency levels, and downloadable PDF reports.

The system is designed as a **healthcare triage and assistance tool, not a replacement for professional medical diagnosis**.

---

## ✨ Features

* 🔍 **Skin Disease Detection** using deep learning
* 🧠 **EfficientNet-B0** with Transfer Learning
* 📊 **Confidence Score** for predictions
* 🌐 **Multilingual Support** — English, Hindi, and Telugu
* 🏠 **Home-Care Guidance**
* 🚨 **Urgency Level Assessment**
* 👨‍⚕️ **Specialist Recommendation**
* 📄 **PDF Report Generation**
* ⚡ **Fast Inference** with average prediction time under 3 seconds
* 💻 **Lightweight Browser-Based Application**

The system currently classifies six skin conditions:

1. Acne
2. Carcinoma
3. Eczema
4. Keratosis
5. Milia
6. Rosacea

---

## 🧠 Machine Learning Model

DermaVision AI uses **EfficientNet-B0** with transfer learning.

### Model Pipeline

```text
Input Skin Image
       ↓
Image Preprocessing
       ↓
EfficientNet-B0
       ↓
Feature Extraction
       ↓
Pooling Layer
       ↓
Dense Layer
       ↓
Softmax Output
       ↓
Disease Prediction
```

### Training Configuration

* **Model:** EfficientNet-B0
* **Input Size:** 224 × 224 pixels
* **Transfer Learning:** ImageNet pretrained model
* **Phase 1:** Frozen backbone + classification head
* **Phase 2:** Fine-tuning of upper layers
* **Total Training:** 50 epochs
* **Validation Accuracy:** 93.25%
* **Validation Loss:** 0.24
* **Average Inference Time:** < 3 seconds

---

## 📊 Dataset

The project uses a dataset containing **2,391 images**.

| Dataset    | Images |
| ---------- | -----: |
| Training   | ~1,913 |
| Validation |   ~478 |
| Total      |  2,391 |

### Supported Conditions

* Acne
* Carcinoma
* Eczema
* Keratosis
* Milia
* Rosacea

---

## 🔄 Data Augmentation

To improve model generalization and reduce overfitting, the training pipeline uses:

* Rotation
* Image shifting
* Zoom
* Horizontal flipping
* Brightness adjustment
* Shear transformation

These techniques improve robustness to differences in lighting, skin tones, camera quality, and image angles.

---

## 🛠️ Tech Stack

### Frontend

* HTML
* CSS
* JavaScript

### Backend

* Python
* Flask

### Machine Learning

* TensorFlow
* Keras
* EfficientNet-B0

### Image Processing

* NumPy
* OpenCV
* PIL

### PDF Generation

* ReportLab
* pdfmetrics
* TTFont

---

## 🌐 Multilingual Support

DermaVision AI supports:

* 🇬🇧 English
* 🇮🇳 Hindi
* 🇮🇳 Telugu

Users can select their preferred language to view disease information and guidance.

The project uses `translations.csv` and `translation_loader.py` to manage multilingual content.

---

## 📄 PDF Report Generation

Users can generate and download a PDF report after analyzing a skin image.

The report contains:

* 📅 Date and time
* 🔍 Predicted disease
* 📊 Confidence score
* 📖 Disease description
* 🏠 Home-care guidance
* 🚨 Urgency level
* 👨‍⚕️ Recommended specialist

The system also supports Unicode fonts for multilingual PDF generation, including Devanagari and Telugu.

---

## 🔬 Training Safeguards

### EarlyStopping

Stops training when validation performance worsens to help prevent overfitting.

### ModelCheckpoint

Saves the best-performing model weights during training.

### ReduceLROnPlateau

Reduces the learning rate when model improvement stalls.

---

## 🔄 User Workflow

```text
1. Open DermaVision AI
        ↓
2. Upload Skin Image
        ↓
3. Select Language
        ↓
4. Analyze Image
        ↓
5. View Disease Prediction
        ↓
6. View Confidence & Guidance
        ↓
7. Download PDF Report
```

The application does not require login, account creation, or persistent user data storage.

---

## 📁 Project Structure

```text
DermaVision-AI/
│
├── app.py
├── model/
│   └── skin_disease_model.h5
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── templates/
│   └── index.html
│
├── translations.csv
├── translation_loader.py
├── requirements.txt
├── README.md
└── LICENSE
```

> Update the structure according to the actual files in your repository.

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/DermaVision-AI.git
cd DermaVision-AI
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python app.py
```

Open the local Flask URL in your browser.

---

## 📈 Performance

| Metric                 |          Result |
| ---------------------- | --------------: |
| Validation Accuracy    |      **93.25%** |
| Validation Loss        |        **0.24** |
| Validation Images      |         **478** |
| Average Inference Time | **< 3 seconds** |
| Disease Classes        |           **6** |

The performance values are based on the documented validation results.

---

## ⚠️ Medical Disclaimer

**DermaVision AI is an AI-assisted healthcare triage tool and is not a substitute for professional medical diagnosis or treatment.**

AI-based predictions may be incorrect. Users should consult a qualified dermatologist or healthcare professional for proper evaluation, particularly when the system indicates a high urgency level.

---

## 🔮 Future Scope

* 📱 Mobile application deployment
* 🔬 Support for additional skin diseases
* 🧠 Explainable AI visualizations
* 👨‍⚕️ Doctor consultation integration
* ☁️ Cloud deployment
* 🌍 More diverse datasets
* 📷 Real-time camera-based detection

---

## 🎯 Project Objective

DermaVision AI aims to improve accessibility to dermatology assistance by combining **deep learning, medical image classification, multilingual accessibility, real-time inference, and automated reporting** into a lightweight web application.

---

## 👨‍💻 Author

**B. Mukesh Kumar**

B.Tech — Computer Science & Engineering (AI & ML)

---

⭐ **If you found DermaVision AI useful, consider giving this repository a star!**

**Built with Python, TensorFlow, Keras, Flask, and EfficientNet-B0.**
