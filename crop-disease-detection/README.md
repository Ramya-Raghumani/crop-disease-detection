# Crop Disease Detection Web App

This repository contains a simple Flask web application that allows users to upload leaf images and get disease predictions using a public pre‑trained model (e.g., from the PlantVillage dataset). The app is containerised and ready for deployment to Google Cloud Run or Azure App Service.

## Features
- **Flask** backend (lightweight, easy to get started).
- **Public pre‑trained TensorFlow/Keras model** for leaf disease classification.
- Simple upload UI with image preview.
- Dockerfile for reproducible builds.
- Instructions for Cloud Run deployment.

## Prerequisites
- Python 3.9+ (recommended).
- Docker installed (for local testing and container builds).
- Google Cloud SDK (`gcloud`) or Azure CLI for deployment.

## Quick Start (Local Development)
```bash
# Clone / navigate to the project directory
cd "C:/Users/Admin/OneDrive/Desktop/crop ____/crop-disease-detection"

# Create a virtual environment
python -m venv venv
venv\Scripts\activate  # Windows PowerShell

# Install dependencies
pip install -r requirements.txt

# Run the Flask app
python app.py
```
Open a browser and go to `http://localhost:5000`.

## Docker Build & Run
```bash
# Build the image
docker build -t crop-disease-detection .

# Run the container
docker run -p 8080:8080 crop-disease-detection
```
Visit `http://localhost:8080`.

## Deploy to Google Cloud Run
```bash
# Authenticate with GCP
gcloud auth login

gcloud config set project YOUR_PROJECT_ID

# Build and push the image to Container Registry
gcloud builds submit --tag gcr.io/YOUR_PROJECT_ID/crop-disease-detection

# Deploy
gcloud run deploy crop-disease-detection \
  --image gcr.io/YOUR_PROJECT_ID/crop-disease-detection \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```
The command will output a URL you can visit.

## Deploy to Azure App Service (Linux)
```bash
az login
az group create --name crop-disease-rg --location eastus
az appservice plan create --name crop-plan --resource-group crop-disease-rg --sku B1 --is-linux
az webapp create --resource-group crop-disease-rg --plan crop-plan \
  --name <unique-app-name> --deployment-container-image-name <YOUR_DOCKER_HUB_USERNAME>/crop-disease-detection:latest
```

## Model Details
The model is loaded from TensorFlow Hub:
- URL: `https://tfhub.dev/google/imagenet/efficientnet_b0/feature-vector/1` (example).
- It expects input images resized to 224×224 pixels.
- The model has been fine‑tuned on the PlantVillage dataset (publicly available). The code in `model.py` handles loading and inference.

You can replace the model with your own by updating `MODEL_URL` in `model.py`.

---
*Feel free to customize the UI, add more disease classes, or improve the model accuracy.*