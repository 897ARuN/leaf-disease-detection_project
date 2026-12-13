# GreenGuard (LeafAI) — Plant Leaf Disease Detection & Analytics Platform

### App Link : https://leafai-mw3x.onrender.com
### Model Hub : https://huggingface.co/arun8788/leaf-disease-classifier

AI-powered plant leaf disease detection web application built with **FastAPI**, **TFLite (ResNet50)**, and **MongoDB Atlas**. Upload leaf images to classify across **38 plant/disease classes**, view severity & prevention tips, and track scan analytics per user.

## Architecture

```
                    ┌──────────────────────────┐
                    │  HTML / CSS / JS Frontend │
                    │   (Jinja2 Templates)     │
                    └────────────┬─────────────┘
                                 │ REST API + JWT Cookies
                    ┌────────────▼─────────────┐
                    │      FastAPI Server      │
                    │  (Uvicorn on Render)     │
                    └──┬─────────┬──────────┬──┘
                       │         │          │
             ┌─────────┘         │          └──────────┐
             ▼                   ▼                     ▼
     ┌──────────────┐   ┌────────────────┐   ┌──────────────────┐
     │ TFLite Model │   │  MongoDB Atlas │   │   Hugging Face   │
     │  (ResNet50)  │   │ users, history │   │  Model Download  │
     │  38 Classes  │   │  & 38 diseases │   │   (on startup)   │
     └──────────────┘   └────────────────┘   └──────────────────┘
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | FastAPI + Uvicorn |
| Frontend | Jinja2 Templates + HTML/CSS/JS |
| ML Inference | TFLite Runtime (`tflite-runtime`) — Fine-tuned ResNet50 (float16) |
| Database | MongoDB Atlas (`motor` async driver) |
| Auth | JWT (`python-jose`) + `bcrypt` (`passlib`) in HttpOnly cookies |
| Model Hosting | Hugging Face Hub |
| Deployment | Docker + Render |

## Setup

### 1. Clone and install

```bash
git clone https://github.com/897ARuN/leaf-disease-detection_project.git
cd leaf-disease-detection_project
pip install -r requirements.txt
```

### 2. Environment variables

Create a `.env` file in the project root:

```env
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>/?retryWrites=true&w=majority
DB_NAME=leafai
JWT_SECRET=<your-random-secret>
HF_MODEL_URL=https://huggingface.co/arun8788/leaf-disease-classifier/resolve/main
PORT=8000
```

### 3. Seed the disease knowledge base

```bash
python seed_diseases.py
```

This upserts all 38 plant/disease descriptions, severity levels, and prevention tips from `disease_knowledge.json` into `leafai.diseases`.

### 4. Run locally

```bash
uvicorn app:app --host 0.0.0.0 --port 8000
```

Open http://localhost:8000

## Deployment (Render + Docker)

1. Push to GitHub.
2. In [Render](https://dashboard.render.com/), create a **Web Service** (or **Blueprint** using `render.yaml`) with **Docker** runtime.
3. Set the required environment variables in the Render dashboard.
4. On startup, `model_downloader.py` automatically downloads `disease_classifier_finetuned.tflite` (~47 MB) and `metadata.pkl` from `HF_MODEL_URL`.

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `MONGODB_URI` | Yes | MongoDB Atlas connection string |
| `JWT_SECRET` | Yes | Secret key for signing JWT auth cookies |
| `HF_MODEL_URL` | Yes | Base URL hosting `.tflite` model and `metadata.pkl` |
| `DB_NAME` | No | MongoDB database name (default: `leafai`) |
| `PORT` | No | Server port (default: `8000`) |

## Feature Status

| Feature | Status |
|---------|--------|
| Leaf disease classification (38 classes, TFLite ResNet50) | ✅ |
| Top-3 predictions with confidence scores | ✅ |
| Disease description, severity & prevention tips | ✅ |
| User signup / login / logout (JWT + bcrypt) | ✅ |
| Per-user scan history (`/api/history`) | ✅ |
| Scan History Analytics dashboard (`/api/history/stats`) | ✅ |
| 10 sample test images (`test_images/`) | ✅ |
| Docker + Render deployment | ✅ |

## Project Structure

```
leaf-disease-detection_project/
├── app.py                   # FastAPI app, routes, TFLite inference & MongoDB
├── auth.py                  # Password hashing (bcrypt) & JWT helpers
├── model_downloader.py      # Downloads .tflite & metadata.pkl on startup
├── seed_diseases.py         # Seeds 38 diseases into MongoDB
├── disease_knowledge.json   # Disease descriptions, severity & prevention tips
├── templates/               # Jinja2 HTML pages (index, login, signup)
├── static/                  # Frontend CSS & JS
├── test_images/             # 10 sample leaf images for testing
├── train_on_colab.ipynb     # Google Colab GPU training notebook
├── Dockerfile               # Container config for Render
├── render.yaml              # Render Blueprint config
├── requirements.txt         # Python dependencies
└── README.md
```
