# CarScan AI — Mobile Platform & Cloud Backend

![Expo](https://img.shields.io/badge/Mobile-Expo%20%2B%20React%20Native-000020?style=flat-square&logo=expo&logoColor=white)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI%20%2B%20SSE-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![YOLOv8](https://img.shields.io/badge/Vision-YOLOv8-111827?style=flat-square)
![LangGraph](https://img.shields.io/badge/Agents-LangGraph%204--Agent-1C3C3C?style=flat-square)
![Supabase](https://img.shields.io/badge/Storage-Supabase%20%2B%20Cloudinary-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

**CarScan AI (Mobile)** is a containerized, mobile-first vehicle damage detection and AI repair cost estimation platform. It combines a **YOLOv8** computer vision backend, a **4-agent LangChain / LangGraph** estimation pipeline with **Groq (Llama 3.3) / Google Gemini** automatic provider fallback, real-time **SSE streaming**, and cloud persistence via **Cloudinary** and **Supabase** — built to power an **Expo / React Native** mobile client.

> Looking for the lightweight standalone web application? See [`carscan-ai-web`](https://github.com/PradeepSomannavar/carscan-ai-web).

---

## System Architecture

```mermaid
flowchart LR
    subgraph Mobile["Mobile Client (Expo / React Native)"]
        CAM["Camera / Gallery Capture"]
        VIEW["Annotated Damage Viewer"]
        LIVE["Live Pipeline Tracker (SSE)"]
        DL["PDF Report Download"]
    end

    subgraph Backend["Containerized FastAPI Service (Docker)"]
        DET["POST /detect<br/>YOLOv8 + Severity Engine"]
        REP["GET/POST /generate-report<br/>ReportLab A4 PDF"]
        EST["POST /estimate-cost<br/>pdfplumber Ingestion"]
        SSE["GET /estimate-stream/{task_id}<br/>SSE Event Stream"]
        CDL["GET/POST /download-cost-report/{task_id}"]
    end

    subgraph Agents["4-Agent LangGraph Pipeline (cost_agents.py)"]
        A1["Search Agent<br/>(Tavily API)"]
        A2["Reader Agent<br/>(BeautifulSoup)"]
        A3["Writer Agent<br/>(Itemized Estimate)"]
        A4["Critic Agent<br/>(Realism Audit)"]
        LLM["LLM Router (get_llm)<br/>Groq Llama 3.3 -> Gemini Fallback"]

        A1 --> A2 --> A3 --> A4
        LLM -.-> A1
        LLM -.-> A2
        LLM -.-> A3
        LLM -.-> A4
    end

    subgraph Cloud["Cloud Persistence (storage.py)"]
        CLD["Cloudinary<br/>(Images and PDFs)"]
        SUP["Supabase<br/>(Scan Records DB)"]
    end

    CAM -->|"Multipart Upload"| DET --> VIEW
    DET --> CLD
    DET --> SUP
    VIEW --> REP --> DL
    EST --> A1
    A4 -->|"Progress and Result"| SSE --> LIVE
    LIVE --> CDL --> DL
```

---

## Key Engineering Highlights

| Capability | Implementation |
|---|---|
| **YOLOv8 8-Class Detection** | Detects doors, windows, headlights, mirrors, dents, hoods, bumpers, and windshields (`models/best.pt`, `conf_thresh=0.25`) with severity scoring (`Minor`, `Moderate`, `Critical`). |
| **Dual-Provider LLM Routing** | `get_llm()` in [`cost_agents.py`](cost_agents.py) routes inference to **Groq (Llama 3.3)** for low latency and automatically falls back to **Google Gemini** when `GROQ_API_KEY` is unset. |
| **4-Stage Agent Pipeline** | **Search** (Tavily live pricing) → **Reader** (URL scraping via `tools.py`) → **Writer** (OEM + aftermarket itemized breakdown) → **Critic** (outlier & realism validation). |
| **Cloud Storage & Audit Trail** | [`storage.py`](storage.py) persists annotated images and generated PDFs to **Cloudinary** (`upload_to_cloudinary`) and logs structured scan metadata to **Supabase** (`insert_car_scan`). |
| **Mobile-Friendly Downloads** | Both `/generate-report` and `/download-cost-report/{task_id}` support `GET` and `POST` to simplify native file downloads in Expo / React Native. |
| **Production Container** | Ships with a `python:3.10-slim` [`Dockerfile`](Dockerfile) pre-configured with OpenCV/ReportLab system libraries (`libgl1-mesa-glx`, `libglib2.0-0`). |

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend & Container** | Python 3.10, FastAPI, Uvicorn, Docker, Server-Sent Events (SSE) |
| **Computer Vision** | YOLOv8 (`best.pt`), OpenCV, NumPy, Pillow |
| **AI Agents & LLMs** | LangChain, LangGraph, `langchain-groq` (Llama 3.3), `langchain-google-genai` (Gemini) |
| **Search & Scraping** | Tavily API, BeautifulSoup4, Requests, lxml |
| **Cloud Persistence** | Cloudinary (media/PDF storage), Supabase (PostgreSQL scan records) |
| **PDF Engine** | ReportLab (A4 report generation), pdfplumber (multi-PDF parsing) |
| **Mobile Client** | Expo, React Native, TypeScript, Expo Router, `react-native-reanimated`, `AsyncStorage` |

---

## Repository Structure

```text
carscan-ai-mobile/
├── main.py             # FastAPI server, YOLOv8 detection, SSE streaming, PDF endpoints
├── cost_agents.py      # 4-agent LangGraph pipeline + Groq/Gemini LLM router
├── tools.py            # Tavily web search and BeautifulSoup URL scraping tools
├── storage.py          # Cloudinary media upload and Supabase scan record persistence
├── models/
│   └── best.pt         # Trained YOLOv8 detection model
├── static/             # Fallback web UI served by FastAPI
├── Dockerfile          # Production container image (python:3.10-slim + OpenCV deps)
├── .env.example        # Environment variable template
└── requirements.txt    # Python dependencies
```

---

## Setup & Deployment

### Prerequisites

- Python 3.10+ (or Docker)
- **Tavily API key** (`TAVILY_API_KEY`)
- **LLM key:** `GROQ_API_KEY` (primary) and/or `GOOGLE_API_KEY` (fallback)
- **Cloud persistence:** Cloudinary credentials + Supabase project URL & key

### 1. Clone & Configure Environment

```bash
git clone https://github.com/PradeepSomannavar/carscan-ai-mobile.git
cd carscan-ai-mobile
cp .env.example .env
```

Populate `.env`:

```env
# Cloudinary (image & PDF storage)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Supabase (scan records database)
SUPABASE_URL=https://your_project.supabase.co
SUPABASE_KEY=your_supabase_anon_key

# Tavily (live parts pricing search)
TAVILY_API_KEY=your_tavily_api_key

# LLM Provider (Groq primary, Gemini fallback)
GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_gemini_api_key
```

### 2. Run Locally (Python)

```bash
python -m venv .venv
.\.venv\Scripts\activate      # Windows
# source .venv/bin/activate   # macOS / Linux

pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### 3. Run with Docker

```bash
docker build -t carscan-ai-mobile .
docker run --rm -p 8000:8000 --env-file .env carscan-ai-mobile
```

### 4. Connect the Mobile Client

Point the Expo / React Native app's API base URL to the running backend:

```ts
// Physical device on local Wi-Fi
const BASE_URL = 'http://<YOUR_LAN_IP>:8000';
// Android Emulator
const BASE_URL = 'http://10.0.2.2:8000';
```

---

## API Contract

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/detect` | Runs YOLOv8 detection, annotates image, persists scan via Cloudinary/Supabase |
| `GET` / `POST` | `/generate-report` | Generates and downloads an A4 ReportLab damage report PDF |
| `POST` | `/estimate-cost` | Uploads damage PDF(s) and dispatches the 4-agent estimation job |
| `GET` | `/estimate-stream/{task_id}` | Streams real-time agent pipeline logs and completion events (SSE) |
| `GET` / `POST` | `/download-cost-report/{task_id}` | Downloads the finalized itemized repair cost PDF |

---

## Detection Classes

| Class | Annotation Color |
|---|---|
| Damaged Door | Red |
| Damaged Window | Blue |
| Damaged Headlight | Orange |
| Damaged Mirror | Cyan |
| Dent | Green |
| Damaged Hood | Purple |
| Damaged Bumper | Yellow |
| Damaged Windshield | Purple |

---

## Operational Notes

- **Provider Resilience:** Configuring both `GROQ_API_KEY` and `GOOGLE_API_KEY` ensures automatic fallback if the primary provider is unavailable.
- **Container Runtime:** The Dockerfile installs minimal headless OpenCV libraries (`libgl1-mesa-glx`, `libglib2.0-0`) to keep image size lean while supporting image annotation and ReportLab rendering.
- **Concurrency:** Long-running agent pipelines execute inside a `ThreadPoolExecutor` so detection and SSE streaming endpoints remain responsive under load.

---

## Author

**Pradeep Somannavar** — [GitHub](https://github.com/PradeepSomannavar)
