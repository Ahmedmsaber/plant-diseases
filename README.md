# Plant Disease Detection

A web service that classifies plant leaf diseases from an uploaded photo, using a TensorFlow/Keras convolutional neural network served with FastAPI.

## Overview

Upload an image of a plant leaf and the service returns the predicted class — one of **38 PlantVillage classes** covering healthy and diseased leaves for apple, blueberry, cherry, corn, grape, orange, peach, bell pepper, potato, raspberry, soybean, squash, strawberry, and tomato (e.g. `Tomato___Late_blight`, `Apple___Apple_scab`, `Potato___healthy`).

The repository is configured as a Hugging Face Space (Docker SDK), so it can be deployed there directly or run locally with Python.

## How it works

1. `model.py` loads the trained Keras model (`model.h5`) and exposes `prediction()`, which resizes the uploaded image to 128×128, converts it to an array, and returns the highest-probability class label.
2. `app.py` serves a small web UI (Jinja2 template) at `/` and a `POST /predict` endpoint that accepts an image upload and responds with JSON: `{"prediction": "<class name>"}`.

## Tech stack

- Python 3, TensorFlow / Keras 2.15 — model training format and inference
- FastAPI + Uvicorn — HTTP API and web UI
- Pillow, NumPy — image preprocessing

## Project structure

```
├── app.py               # FastAPI app: home page + /predict endpoint
├── model.py             # Model loading, class list, prediction logic
├── model.h5             # Trained Keras model
├── templates/
│   └── index.html       # Upload page
└── requirements.txt
```

## Run locally

```bash
git clone https://github.com/Ahmedmsaber/plant-diseases.git
cd plant-diseases
pip install -r requirements.txt
uvicorn app:app --reload
```

Then open http://127.0.0.1:8000/ to upload a leaf image, or call the API directly:

```bash
curl -X POST -F "file=@leaf.jpg" http://127.0.0.1:8000/predict
```
