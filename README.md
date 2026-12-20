# CarScan AI — Mobile Application

<p align="left">
  <img src="https://img.shields.io/badge/Mobile-Expo%20%2B%20React%20Native-000020?style=flat-square&logo=expo&logoColor=white"/>
  <img src="https://img.shields.io/badge/Language-TypeScript%20%2B%20Python-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vision-YOLOv8-00D4AA?style=flat-square"/>
  <img src="https://img.shields.io/badge/Agents-LangGraph-1C3C3C?style=flat-square"/>
</p>

**CarScan AI (Mobile)** is a mobile-first vehicle damage detection and AI repair cost estimation platform built with an **Expo / React Native** mobile app and a containerized **FastAPI** backend. It pairs **YOLOv8** computer vision with a 4-agent **LangChain + LangGraph** pipeline, real-time Server-Sent Events (SSE) streaming, and downloadable PDF reports.

> Looking for the standalone web version? See [`carscan-ai-web`](https://github.com/PradeepSomannavar/carscan-ai-web).

---

## Overview

CarScan AI automates the insurance adjustment workflow on mobile devices by combining:

- **Computer Vision (YOLOv8):** Real-time detection of 8 vehicle damage classes from camera captures or gallery uploads.
- **Multi-Agent Cost Estimation (LangChain + LangGraph):** Automated Search, Reader, Writer, and Critic agents that research live part prices and validate repair estimates.
- **Real-Time Streaming (SSE):** Live agent execution logs and pipeline progress updates streamed to the mobile client.
- **PDF Report Generation:** Professional damage assessment and itemized cost estimate PDFs.
- **Mobile-First UX:** Cross-platform Expo / React Native app with tab navigation, custom design system, and persistent local settings.

---

## Architecture

```text
┌─────────────────────────────────────────────────────┐
│                 CarScan AI (Mobile)                 │
├──────────────────────┬──────────────────────────────┤
│   Backend (FastAPI)  │  Mobile App (Expo / RN)      │
│                      │                              │
│  • YOLOv8 Detection  │  • Dashboard                 │
│  • 4-Agent LangGraph │  • Camera / Gallery Upload   │
│  • PDF Generation    │  • Annotated Damage Viewer   │
│  • SSE Streaming     │  • Live Cost Pipeline View   │
│  • Docker Ready      │  • Settings & API Config     │
└──────────┬───────────┴────────────┬─────────────────┘
           │                        │
           ▼                        ▼
   ┌──────────────┐         ┌──────────────┐
   │  Models      │         │  UI Library  │
   │  (best.pt)   │         │  • Buttons   │
   └──────────────┘         │  • Cards     │
                            │  • Badges    │
                            │  • Inputs    │
                            │  • Progress  │
                            │  • Toasts    │
                            └──────────────┘
```

---

## Features

### Damage Detection
- Capture or upload car photos via mobile camera or photo library
- YOLOv8 model detects **8 damage classes**: doors, windows, headlights, mirrors, dents, hoods, bumpers, and windshields
- Color-coded bounding box annotations with per-detection confidence scores
- Severity classification: **Minor**, **Moderate**, **Critical**
- Full-screen image viewer toggling between original and annotated views

### Multi-Agent Cost Estimation
- Upload damage report PDFs for automated repair cost analysis
- **Search Agent:** Uses Tavily API to discover real-time replacement part pricing
- **Reader Agent:** Scrapes automotive pricing sources for structured cost data
- **Writer Agent:** Compiles itemized estimates covering OEM and aftermarket options
- **Critic Agent:** Audits estimates for realism and flags outliers
- Live pipeline progress tracker with expandable agent logs over SSE

### Mobile UI & Design System
- Bottom tab navigation: **Dashboard**, **Scan**, **Estimates**, **Settings**
- Design palette: Deep Blue primary (`#1E3A5F`), Electric Teal accent (`#00D4AA`), semantic status colors
- Reusable components: `Button` (4 variants), `Card`, `InputField`, `Badge`, `ProgressBar`, `StatCard`, `ToastNotifier`
- Smooth animations with `react-native-reanimated` and persistent settings via `AsyncStorage`

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python, FastAPI, Uvicorn, Docker |
| **CV Model** | YOLOv8 (Ultralytics), OpenCV |
| **AI Agents** | LangChain, LangGraph, Groq (Llama 3.3) / Google Gemini |
| **Search & Scraping** | Tavily API, BeautifulSoup |
| **PDF** | ReportLab, pdfplumber |
| **Mobile** | Expo, React Native, TypeScript |
| **Navigation** | Expo Router (Tabs) |
| **Animations & Storage** | `react-native-reanimated`, `@react-native-async-storage` |

---

## Project Structure

```text
carscan-ai-mobile/
├── main.py                 # FastAPI backend & SSE endpoints
├── cost_agents.py          # LangChain/LangGraph agents (search, reader, writer, critic)
├── tools.py                # Tavily search and URL scraping tools
├── storage.py              # Report & artifact storage utilities
├── requirements.txt        # Python dependencies
├── Dockerfile              # Container build configuration
├── .env.example            # Environment variable template
├── models/
│   └── best.pt             # Trained YOLOv8 detection weights
└── static/                 # Fallback web assets served by FastAPI
```

---

## Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/PradeepSomannavar/carscan-ai-mobile.git
cd carscan-ai-mobile
```

### 2. Backend Setup (FastAPI)

```bash
python -m venv venv
.\venv\Scripts\activate    # Windows
# source venv/bin/activate # macOS / Linux

pip install -r requirements.txt
```

Copy `.env.example` to `.env` and add your keys:

```env
GOOGLE_API_KEY=your_gemini_api_key
TAVILY_API_KEY=your_tavily_api_key
GROQ_API_KEY=your_groq_api_key
```

Start the backend server:

```bash
python main.py
```

The API will run at `http://localhost:8000`.

### 3. Mobile Client Configuration

Point the Expo / React Native client's `BASE_URL` to your backend host:

```ts
// Physical device on local network (run ipconfig / ifconfig)
const BASE_URL = 'http://192.168.x.x:8000';
// Android Emulator
const BASE_URL = 'http://10.0.2.2:8000';
```

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/detect` | Upload image + vehicle info, return YOLOv8 detections |
| `POST` / `GET` | `/generate-report` | Generate downloadable PDF damage report |
| `POST` | `/estimate-cost` | Upload damage PDF to start multi-agent cost pipeline |
| `GET` | `/estimate-stream/{id}` | SSE stream for real-time agent pipeline progress |
| `POST` / `GET` | `/download-cost-report/{id}` | Download itemized cost estimate PDF |

---

## Detection Classes

| Class | Bounding Box Color |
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

## Author

**Pradeep Somannavar**  
[GitHub](https://github.com/PradeepSomannavar) · [carscan-ai-mobile](https://github.com/PradeepSomannavar/carscan-ai-mobile)
