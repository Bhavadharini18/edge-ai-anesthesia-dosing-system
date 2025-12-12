# Edge-AI Powered Anesthesia Dosing System  
A deep learning–based, personalized anesthesia dosing system optimized for **real-time Edge deployment** with a **human-in-the-loop feedback mechanism**.

## 🚀 Project Overview
This project aims to assist anesthesiologists by predicting correct anesthesia dosage based on:
- Patient vitals  
- Demographic factors  
- Surgical context  
- Historical administration patterns  

An Edge device performs **real-time inference**, ensuring low latency and high reliability in clinical settings.

## 🔑 Key Features
- **Personalized Deep Learning Model** for dosage prediction  
- **Edge Deployment** optimized for low-latency inference  
- **Human-in-the-Loop Feedback** to refine model predictions  
- **Secure data handling** with anonymized inputs  
- **Modular architecture** for research & clinical extension  

## 🏗 System Architecture
- A central training pipeline builds the core DL model  
- An Edge inference module runs lightweight distilled models  
- A feedback module allows clinicians to override or annotate decisions  
- Continuous improvement loop retrains using real feedback

## 🧠 Model Details
- Hybrid architecture combining **LSTM for temporal vitals** + **MLP for static features**  
- Trained with MSE loss  
- Optional reinforcement component for feedback-based tuning  

Code available in `model/`.

## ⚙️ Technologies Used
- Python  
- PyTorch / TensorFlow  
- ONNX Runtime (Edge inference)  
- MQTT or REST (feedback communication)  
- Raspberry Pi / Jetson Nano (Edge device options)

## 📤 Edge Deployment
- Lightweight inference script
- Hardware setup instructions
- Optimization steps (quantization, pruning)

## 🧑‍⚕️ Human-in-the-Loop
Clinicians can:
- Approve or adjust predicted dosage  
- Provide confidence ratings  
- Flag unsafe predictions  

This improves safety and model robustness over time.
