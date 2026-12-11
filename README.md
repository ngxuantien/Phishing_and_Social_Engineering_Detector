Phishing & Social Engineering Detection System

**Graduation Thesis:** Applying Large Language Models (LLMs) to Detect Phishing and Social Engineering Attacks

🔗 **Live Demo:** [phishing-and-social-engineering-det-two.vercel.app](https://phishing-and-social-engineering-det-two.vercel.app/)

## Overview

This project is an integrated cybersecurity solution that helps users detect threats in text messages (SMS, email, chat) and malicious URLs. The system uses a specialized deep learning model (fine-tuned XLM-R) to achieve high accuracy and minimize false positives.

## Key Features

- **Fast classification:** Uses an XLM-R model fine-tuned for Vietnamese to classify text with low latency.
- **Clear results:** Quickly returns a "Malicious / Safe" label with a confidence score.
- **Storage & Analytics:** Integrates Supabase to store detection history for lookup and future model retraining.
- **Modern Deployment:** Decoupled architecture, with the backend running in Docker on Hugging Face Spaces and the frontend on Vercel.

## How It Works

1. **Input:** The user enters a text message or URL.
2. **Preprocessor:** Detects the input type (text or URL).
3. **XLM-R:** Performs semantic analysis of the text.
4. **Output:** Returns the final classification result.

## Model Performance

- **Base model:** XLM-RoBERTa
- **Dataset:** 6,000+ Vietnamese samples (balanced, ~45% malicious / 55% safe), compiled from public datasets on Hugging Face and published research
- **Accuracy:** 0.96
- **Model on Hugging Face:** [nxtcute/xlm-r-finetuned-vi](https://huggingface.co/nxtcute/xlm-r-finetuned-vi)

## Tech Stack

### Backend (API & AI Core)
- **Language:** Python 3.10
- **Framework:** FastAPI (high-performance async API)
- **AI/ML:** Hugging Face `transformers`, PyTorch (CPU-optimized for deployment)
- **Database:** Supabase (PostgreSQL)
- **Containerization:** Docker

### Frontend (Client)
- **Core:** HTML5, CSS3, JavaScript
- **Features:** Loading effects, CSS animations, mobile-first design

### Deployment (DevOps)
- **Backend:** Hugging Face Spaces (Docker SDK)
- **Frontend:** Vercel
- **Source Control:** GitHub

## Installation & Running Locally

### 1. Clone the repository

```bash
git clone https://github.com/ngxuantien/Phishing_and_Social_Engineering_Detector.git
cd Phishing_and_Social_Engineering_Detector
```

### 2. Set up the backend

Go to the `backend` folder and create a virtual environment:

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file and configure the environment variables:

```env
MODEL_ID=nxtcute/xlm-r-finetuned-vi   # Hugging Face model repo
DEEPSEEK_API_KEY=sk-xxxxxxxxxxxx      # DeepSeek API key
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_KEY=eyJh...
```

Start the server:

```bash
uvicorn main:app --reload
```

The server will run at `http://127.0.0.1:8000`.

### 3. Set up the frontend

Open `frontend/app.js` and update the API endpoint:

```javascript
const API_URL = "http://127.0.0.1:8000/api/detect"; // For local development
```

Then open `frontend/index.html` in your browser.

## Docker Deployment

The Dockerfile is optimized for resource-limited platforms such as the Hugging Face Spaces free tier.

```bash
# Build the Docker image
docker build -t phishing-api .

# Run the container
docker run -p 7860:7860 --env-file .env phishing-api
```

## API Documentation

### `POST /api/detect`

**Request body:**

```json
{
  "text": "Tài khoản của bạn bị khóa. Truy cập bank-verify-vn.com để mở lại."
}
```

> Example input (Vietnamese): *"Your account has been locked. Visit bank-verify-vn.com to unlock it."*

**Response:**

```json
{
  "status": "success",
  "label": "ĐỘC HẠI (PHISHING)",
  "score": 0.98,
  "message": "phát hiện mối đe dọa kỹ thuật/lừa đảo."
}
```

> The API returns labels and messages in Vietnamese. `"ĐỘC HẠI"` means *"Malicious"*.
