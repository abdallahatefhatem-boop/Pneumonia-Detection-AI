---
title: Chest-X Ray-classfication
emoji: 🔥
colorFrom: indigo
colorTo: blue
sdk: docker
pinned: false
---

# 🏥 Pneumonia Detection AI — Chest X-Ray Diagnostic Service

[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)](https://www.tensorflow.org/)
[![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

A production-ready medical diagnostic service that leverages Deep Learning (CNN) to detect Pneumonia from Chest X-Ray images, built with a modular **FastAPI** backend, **OpenCV** preprocessing, **Glassmorphic** web interface, and **Docker** containerization.

---

## ✨ Key Features

- **CNN Classification Engine:** Custom Convolutional Neural Network (`TensorFlow / Keras`) for automated Chest X-Ray screening.
- **Modular FastAPI Architecture:** Separation of concerns across `controller` (`POST /upload/image`), `components` (`data_transformation.py`, `model_prediction.py`, `structure_model.py`), and `templates/static`.
- **Interactive Web UI:** Drag-and-drop X-ray upload with real-time probability visualization.
- **Containerized:** Non-root Docker image configured for port `7860` (Hugging Face Spaces compatible).

---

## 📂 Project Architecture

```text
Pneumonia-Detection-AI/
└── project_nti/
    ├── src/
    │   ├── components/
    │   │   ├── data_transformation.py # Image preprocessing & normalization
    │   │   ├── model_prediction.py    # Prediction engine
    │   │   └── structure_model.py     # Keras CNN architecture
    │   └── controller/
    │       └── image_controller.py    # POST /upload/image router
    ├── static/                        # CSS & client-side JS
    ├── templates/index.html           # Web UI
    ├── notebooks/                     # Training notebooks & saved model
    ├── main.py                        # FastAPI entry point
    ├── Dockerfile                     # Docker container (port 7860)
    └── requirements.txt               # Dependencies
```

---

## 🚀 Getting Started

```bash
cd project_nti
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 7860
```

### Docker

```bash
cd project_nti
docker build -t pneumonia-detection-ai .
docker run -p 7860:7860 pneumonia-detection-ai
```
