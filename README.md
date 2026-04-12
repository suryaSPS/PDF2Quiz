# PDF2Quiz

Converts any PDF into an interactive multiple-choice quiz using OpenAI LLMs. Upload a document, get a quiz — no configuration needed.

## Tech Stack

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-412991?logo=openai&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)

## What it does

- Parses uploaded PDFs and extracts text content
- Sends chunks to OpenAI GPT to generate multiple-choice questions
- Serves an interactive quiz UI where users answer and get instant feedback
- Generates questions covering the full document, not just the intro

**Hero metric:** Generates a 10-question quiz from a 20-page PDF in under 15 seconds.

## Demo

[![Demo Video](https://github.com/CorruptEntity0982/PDF2Quiz/blob/main/Frontend/public/Thumbnail.png)](https://youtu.be/fk9oTbGQaKE)

## Setup

### Prerequisites
- Python 3.10+
- Node.js 18+
- OpenAI API key

### Backend

```bash
cd backend
pip install -r requirements.txt
```

Create a `.env` file in the root:
```env
OPENAI_API_KEY=your-openai-api-key-here
```

```bash
python3 server.py
```

### Frontend

```bash
cd Frontend
npm install
npm start
```

Frontend runs on `http://localhost:3000`, backend on `http://localhost:5000`.

## Screenshot

> Add a screenshot of the quiz interface here.
