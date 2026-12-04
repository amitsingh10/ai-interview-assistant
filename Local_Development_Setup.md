Local Development Setup & System Architecture: AI Interview Assistant
1. System Architecture & Data Flow
The AI Interview Assistant is designed as a hybrid local microservice ecosystem. To achieve optimal real-time performance and overcome OS-level audio hardware isolation inside containerized environments, the system pairs a lightweight native Python client running directly on the host OS with three Dockerized microservices connected via a bridge network (interview_net).
End-to-End Data Pipeline
Host Audio Capture (host_audio_client): Captures dual-channel audio locally on the host OS. One stream records the candidate's microphone (tagged as interviewee), and a concurrent stream records the system loopback / stereo mix audio (tagged as interviewer). It chunks speech into WAV buffers using Voice Activity Detection (VAD) and streams HTTP POST requests to http://localhost:8001/transcribe.
Whisper Transcription Service (whisper_service - Port 8001): Dockerized FastAPI container running faster-whisper (CTranslate2 backend with C++ acceleration, quantized to int8 on CPU or CUDA on GPU). Converts speech chunks into text, filters out silence, and forwards structured transcript payloads directly to the LLM Evaluator Service.
LLM Evaluation & Answer Engine (llm_evaluator_service - Port 8002): Dockerized FastAPI service applying specialized prompts dependent on speaker identity. If an interviewer question is detected, it synthesizes a structured step-by-step answer guide for the candidate. If an interviewee answer is detected, it evaluates technical accuracy, structure, and missing details against the last recorded question. Exposes state and event REST APIs.
Live Frontend Dashboard (frontend_dashboard - Port 3000): Nginx-hosted responsive dark-mode UI. Polls the evaluator backend every 1.5 seconds to render live dual-channel transcript feeds and AI co-pilot scorecard panels in real-time.
System Architecture Diagram

+---------------------------------------------------------------------------------------+
|                                    HOST MACHINE (OS)                                  |
|                                                                                       |
|  +-------------------------------------+      +------------------------------------+  |
|  | host_audio_client (audio_streamer)  |      | Ollama Server (Port 11434)         |  |
|  | - Mic Input (Interviewee)           |      | - llama3 / mistral                 |  |
|  | - Stereo Mix / Loopback (Interviewer)|     +------------------------------------+  |
|  +------------------+------------------+                        ^                     |
+---------------------|-------------------------------------------|---------------------+
                      | HTTP POST Audio Chunks                    | HTTP / API Requests
                      v                                           v
+---------------------------------------------------------------------------------------+
|                        DOCKER CONTAINER NETWORK (interview_net)                       |
|                                                                                       |
|  +------------------------------------+      +-------------------------------------+  |
|  | whisper_transcriber (Port 8001)    |      | llm_evaluator (Port 8002)           |  |
|  | - faster-whisper int8 engine       | ----> | - Session State & Context           |  |
|  | - WAV processing & VAD             | HTTP | - Prompts Engine                    |  |
|  +------------------------------------+      +------------------+------------------+  |
|                                                                 ^                     |
|                                                                 | Poll /events (1.5s) |
|                                      +--------------------------+                     |
|                                      |                                                |
|                                      v                                                |
|                       +------------------------------------+                          |
|                       | live_dashboard (Port 3000)         |                          |
|                       | - Nginx Web Server                 |                          |
|                       | - Vanilla JS / Responsive UI       |                          |
|                       +------------------------------------+                          |
+---------------------------------------------------------------------------------------+

2. Prerequisites & Hardware Requirements
Containerization: Docker Desktop (Windows/macOS) or Docker Engine + Docker Compose plugin (Linux).
Host Python Environment: Python 3.10+ installed natively on the host OS for sounddevice hardware access.
Local LLM Runtime / API: Ollama installed on host OS (ollama pull llama3) OR an active OpenAI / Gemini API key.
Audio Loopback Configuration:
Windows: Enable "Stereo Mix" in Sound Control Panel or install VB-Audio Cable to route system audio.
macOS: Install BlackHole 2ch and configure a Multi-Output Device in Audio MIDI Setup.
Linux: Utilize PulseAudio/PipeWire monitor sources (pactl list short sources).
Hardware Specifications: Minimum 8 GB RAM (16 GB recommended for Whisper small and llama3:8b concurrent execution).

3. Project Directory Structure

AI_Interview_Evaluation_Project/
├── docker-compose.yml
├── .env
├── 01_Audio_Capture_and_Transcription/
│   ├── host_audio_client/
│   │   ├── requirements.txt
│   │   └── audio_streamer.py
│   └── whisper_service/
│       ├── Dockerfile
│       ├── requirements.txt
│       └── app.py
├── 02_LLM_Prompts_and_Evaluation/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── prompts.py
│   └── app.py
├── 03_Frontend_Live_Dashboard/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── index.html
└── 04_Documentation_and_Architecture/
    └── architecture_notes.md

4. Step-by-Step Implementation & Complete Code
Step 1: Environment Configuration (.env & docker-compose.yml)
.env

WHISPER_MODEL=base
WHISPER_DEVICE=cpu
WHISPER_COMPUTE_TYPE=int8
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://host.docker.internal:11434
OLLAMA_MODEL=llama3
OPENAI_API_KEY=your_openai_api_key_here
EVALUATOR_URL=http://llm-evaluator:8002/process
docker-compose.yml

version: '3.8'

services:
  whisper-service:
    build: ./01_Audio_Capture_and_Transcription/whisper_service
    container_name: whisper_transcriber
    ports:
      - "8001:8001"
    environment:
      - WHISPER_MODEL=${WHISPER_MODEL}
      - WHISPER_DEVICE=${WHISPER_DEVICE}
      - WHISPER_COMPUTE_TYPE=${WHISPER_COMPUTE_TYPE}
      - EVALUATOR_URL=${EVALUATOR_URL}
    volumes:
      - whisper_cache:/root/.cache/huggingface
    networks:
      - interview_net

  llm-evaluator:
    build: ./02_LLM_Prompts_and_Evaluation
    container_name: llm_evaluator
    ports:
      - "8002:8002"
    env_file:
      - .env
    extra_hosts:
      - "host.docker.internal:host-gateway"
    networks:
      - interview_net

  frontend-dashboard:
    build: ./03_Frontend_Live_Dashboard
    container_name: live_dashboard
    ports:
      - "3000:80"
    depends_on:
      - whisper-service
      - llm-evaluator
    networks:
      - interview_net

volumes:
  whisper_cache:

networks:
  interview_net:
    driver: bridge
Step 2: Component 1 — Audio Capture & Transcription
01_Audio_Capture_and_Transcription/whisper_service/requirements.txt

fastapi==0.110.0
uvicorn[standard]==0.28.0
faster-whisper==1.0.1
python-multipart==0.0.9
requests==2.31.0
01_Audio_Capture_and_Transcription/whisper_service/Dockerfile

FROM python:3.10-slim
RUN apt-get update && apt-get install -y --no-install-recommends ffmpeg && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 8001
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8001"]
01_Audio_Capture_and_Transcription/whisper_service/app.py

import os
import tempfile
import requests
from fastapi import FastAPI, UploadFile, File, Form, HTTPException
from faster_whisper import WhisperModel

app = FastAPI(title="Whisper Transcription Service")

MODEL_SIZE = os.getenv("WHISPER_MODEL", "base")
DEVICE = os.getenv("WHISPER_DEVICE", "cpu")
COMPUTE_TYPE = os.getenv("WHISPER_COMPUTE_TYPE", "int8")
EVALUATOR_URL = os.getenv("EVALUATOR_URL", "http://llm-evaluator:8002/process")

print(f"Loading Whisper model '{MODEL_SIZE}' on {DEVICE} ({COMPUTE_TYPE})...")
model = WhisperModel(MODEL_SIZE, device=DEVICE, compute_type=COMPUTE_TYPE)
print("Whisper model loaded successfully.")

@app.get("/health")
def health_check():
    return {"status": "ok", "model": MODEL_SIZE, "device": DEVICE}

@app.post("/transcribe")
async def transcribe_audio(
    file: UploadFile = File(...),
    speaker: str = Form(...)
):
    if speaker not in ["interviewer", "interviewee"]:
        raise HTTPException(status_code=400, detail="Speaker must be 'interviewer' or 'interviewee'")
    
    with tempfile.NamedTemporaryFile(delete=False, suffix=".wav") as tmp:
        content = await file.read()
        tmp.write(content)
        tmp_path = tmp.name

    try:
        segments, _ = model.transcribe(tmp_path, beam_size=1, language="en")
        transcript_text = " ".join([seg.text.strip() for seg in segments]).strip()
    finally:
        if os.path.exists(tmp_path):
            os.remove(tmp_path)

    if not transcript_text:
        return {"status": "skipped", "reason": "empty transcript", "speaker": speaker}

    payload = {"speaker": speaker, "text": transcript_text}
    try:
        resp = requests.post(EVALUATOR_URL, json=payload, timeout=10)
        eval_data = resp.json() if resp.status_code == 200 else {"error": resp.text}
    except Exception as e:
        eval_data = {"error": f"Failed to reach evaluator service: {str(e)}"}

    return {
        "status": "success",
        "speaker": speaker,
        "transcript": transcript_text,
        "evaluator_response": eval_data
    }
01_Audio_Capture_and_Transcription/host_audio_client/requirements.txt


