# Ragi Disease Detection

AI-powered diagnosis of finger millet (ragi) leaf diseases from a photo, with treatment advice in **English and Kannada**. Built on research that won an **IEEE Best Paper Award**.

**Live demo:** https://ragi-plant-disease-detection-ai.vercel.app

## What it does

1. A farmer uploads a photo of a ragi leaf.
2. A fine-tuned DenseNet model, converted to TensorFlow Lite for fast CPU inference, classifies it into one of six classes: **downy mildew, mottle, seedling disease, smut, wilt or healthy**.
3. An LLM (via Groq) turns the prediction into a short advisory in English and Kannada, with a safe fallback if the LLM is unavailable.

## Architecture

```
Next.js frontend  ->  FastAPI backend  ->  TFLite DenseNet classifier
FastAPI backend   ->  Groq LLM advisory (English + Kannada)
```

- **Model:** DenseNet fine-tuned with transfer learning, exported to TFLite (see `DenseNet_Ragi_.ipynb` and `convert_to_tflite.py`)
- **Backend:** FastAPI with typed Pydantic schemas, startup validation of model assets, thread-safe model loading, structured logging and a `/health` endpoint
- **Frontend:** Next.js 15, TypeScript and Tailwind CSS, with a prediction panel and a live backend health indicator
- **Deployment:** Dockerfiles for both services and a Docker Compose setup

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Service status and whether the model is loaded |
| POST | `/predict` | Upload a leaf image (multipart `file`), get the disease, confidence and advisory |

## Run locally

With Docker:

```
docker compose up --build
```

Or run each service:

```
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

```
cd frontend
npm install
npm run dev
```

Backend runs on http://127.0.0.1:8000, frontend on http://localhost:3000.

## Configuration

Backend: `RAGI_MODEL_DIR`, `RAGI_CLASS_INDICES_PATH`, `RAGI_CORS_ORIGINS`, `RAGI_GROQ_API_KEY`

Frontend: `NEXT_PUBLIC_API_URL`

## Tech stack

TensorFlow / TFLite · DenseNet · FastAPI · Pydantic · Groq · Next.js · TypeScript · Tailwind CSS · Docker
