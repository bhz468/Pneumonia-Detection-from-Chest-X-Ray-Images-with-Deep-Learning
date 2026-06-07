# 🫁 Pneumonia Detection from Chest X-Ray Images

A deep learning web app that detects pneumonia from chest X-ray images using a custom CNN model, served through an interactive Streamlit interface.

## 🖥️ Demo

Upload a chest X-ray image and the app instantly predicts whether it shows **Pneumonia** or is **Normal**, along with a confidence score.

## 🧠 Model

- **Architecture:** Custom Deep Convolutional Neural Network (CNN)
- **Input size:** 150×150 RGB images
- **Output:** Binary classification — Normal vs Pneumonia
- **Accuracy:** ~89%
- **Framework:** TensorFlow / Keras

## 📊 Dataset

[Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/paultimothymooney/chest-xray-pneumonia) from Kaggle

> ⚠️ The dataset is not included in this repo due to its size (~5GB). Download it from Kaggle and place it in the `chest_xray/` directory.

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/bhz468/Pneumonia-Detection-from-Chest-X-Ray-Images-with-Deep-Learning.git
cd Pneumonia-Detection-from-Chest-X-Ray-Images-with-Deep-Learning
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the app
```bash
streamlit run app.py
```

## 🗂️ Project Structure
## 🛠️ Tech Stack

- Python
- TensorFlow / Keras
- Streamlit
- NumPy
- Pillow

## 📄 License

This project is licensed under the terms of the [LICENSE](LICENSE) file.
