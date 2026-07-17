# 🚨 Human Scream Detection for Controlling Crime Rate

## 📌 Overview

Human Scream Detection is a Machine Learning project that identifies human screams from audio recordings to support crime prevention and improve public safety. By analyzing audio signals, the system classifies whether an audio clip contains a human scream or not.

This project extracts meaningful audio features and trains a Support Vector Machine (SVM) model for accurate scream detection. Such a system can be integrated into surveillance or emergency response applications to provide timely alerts.

---

## 🎯 Objectives

- Detect human screams from audio recordings.
- Differentiate screams from non-scream sounds.
- Improve public safety through early emergency detection.
- Support future integration with alert systems such as SMS or mobile notifications.

---

## 🛠️ Technologies Used

- Python
- Machine Learning
- Scikit-learn
- Librosa
- NumPy
- Pandas
- Matplotlib
- SciPy

---

## 🔍 Methodology

The project follows these steps:

1. Load the audio dataset.
2. Preprocess audio files.
3. Extract audio features such as:
   - MFCC (Mel-Frequency Cepstral Coefficients)
   - Zero Crossing Rate
   - RMS Energy
   - Spectral Centroid
   - Spectral Bandwidth
   - Spectral Rolloff
4. Prepare the feature dataset.
5. Train a Support Vector Machine (SVM) classifier.
6. Evaluate the model performance.
7. Predict whether an audio clip contains a human scream.

---

## 📂 Dataset

The dataset contains two classes:

- Screaming
- Non-Screaming

The dataset links are provided in the **DATASET LINK.pdf** file included in this repository.

---

## 📁 Repository Contents

- `ML CODE.ipynb` – Complete implementation of the Human Scream Detection model.
- `abstract.pdf` – Project abstract and methodology.
- `DATASET LINK.pdf` – Dataset source links.

---

## ▶️ How to Run

1. Clone this repository.

```bash
git clone https://github.com/yourusername/Human-Scream-Detection.git
```

2. Install the required libraries.

```bash
pip install numpy pandas librosa scipy matplotlib scikit-learn
```

3. Open the notebook.

```bash
jupyter notebook
```

4. Run **ML CODE.ipynb**.

---

## 🚀 Future Enhancements

- Real-time microphone detection
- Deep Learning models (CNN/LSTM)
- Mobile application integration
- Automatic emergency alert system
- IoT-based smart surveillance

---

## 👨‍💻 Team Members

- Yenneti Venu Madhuri
- Soumya Channal
- Tadavarthi Jigeesha
- Pedamallu Akhil

---

## 📄 License

This project is intended for academic and educational purposes.
