<div align="center">

<img src="assets/urban-eyes-banner.svg" width="100%" alt="Urban Eyes Chennai — Smart City Pothole Monitoring for GCC" />

# 👁️ Urban Eyes Chennai

**Smart city pothole monitoring & infrastructure survey system for the Greater Chennai Corporation (GCC).**

_Potholes on Chennai's roads — detected in real time by cameras on city buses, mapped live, graded by severity, and tracked from detection to repair._

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-22c55e?style=for-the-badge" alt="Status: Active" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <br />
  <img src="https://img.shields.io/badge/Express-4-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-7-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Firebase-12-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Gemini-AI-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini AI" />
  <img src="https://img.shields.io/badge/Leaflet-1.9-199900?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet" />
  <br />
  <img src="https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3" />
  <img src="https://img.shields.io/badge/YOLO-v5-00E5FF?style=for-the-badge" alt="YOLO v5" />
  <img src="https://img.shields.io/badge/ML_Model-Jupyter-3776AB?style=for-the-badge&logo=jupyter&logoColor=white" alt="ML Model Notebook" />
  <img src="https://img.shields.io/badge/Raspberry%20Pi-Edge-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white" alt="Raspberry Pi Edge" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Made%20in-Chennai-F97316?style=for-the-badge" alt="Made in Chennai" />
  <br />
  <a href="https://urban-eyes-yk0f.onrender.com/"><img src="https://img.shields.io/badge/Live_Demo-urban-eyes--yk0f.onrender.com-46E3B7?style=for-the-badge&logo=render&logoColor=black" alt="Live Demo on Render" /></a>
</p>

---

## Card 02: Proof of Concept (PoC)

A Proof of Concept can be software or hardware, and per the marking guidance it must come with a proper README. It is optional, but a working PoC gives you an upper hand in the marking.

Submit **one project repository** with everything a reviewer needs in it, and make it accessible to the organisers — this repo is that single submission.

### What to include

- **Software:** source code, configuration, sample data, and any trained models or scripts.
- **Hardware:** design files, circuit or wiring diagrams, parts list, firmware code, and photos of the build.

### README requirements

The README below covers the following eight sections.

| # | Title | Description |
|---|-------|-------------|
| 1 | Theme and problem | Clear problem definition |
| 2 | Solution overview | What it does and who uses it |
| 3 | How it works | Approach, architecture, components or circuit |
| 4 | Setup and run | Steps to run the software or build the hardware |
| 5 | Data or components | Datasets, or a components list with cost |
| 6 | Results | Tests, conditions, numbers, and where it fails |
| 7 | Demo and pitch links | Video and deck |
| 8 | Team | Who built what |

---

## 1. Theme and problem

**Theme:** Smart-city infrastructure monitoring using low-cost on-vehicle computer vision.

**Problem:** Potholes on Chennai’s roads are detected and repaired too late. Existing reporting depends on manual complaints, is inconsistent across routes, and gives the Greater Chennai Corporation (GCC) little timely, geotagged, severity-aware signal about where road damage is happening and how bad it is.

**Target users:**
- Bus-mounted edge devices that capture and upload detections automatically.
- GCC admins and maintenance crews who triage, assign, and track potholes from detection to action.
- The public / dashboard viewers who want to see where potholes are being reported on a live map.

This PoC frames pothole monitoring as a real-timeตรวจพบ → map → grade → track pipeline built around Chennai’s bus routes.

## 2. Solution overview

**Urban Eyes Chennai** is a smart-city pothole monitoring system that:

- Detects potholes in real time from cameras on city buses using a **YOLOv5**-based detector running on a Raspberry Pi.
- Reads live GPS from a NEO-6M / NEO-8M module so each detection is geotagged.
- POSTs each detection to the Urban Eyes server (`POST /api/potholes`), which clusters nearby duplicates (~10 m) and persists them.
- Serves a React dashboard with a live Leaflet map of potholes, a GCC admin workflow, and analytics.
- Uses **Google Gemini** to analyse each new detection and assign a severity grade (SMALL / MEDIUM / LARGE).
- Keeps the ML workflow versioned in the repo by including the YOLOv5 notebook **[pothole_detection_yolov5_ML.ipynb](pothole_detection_yolov5_ML.ipynb)** alongside the app.

In short: buses detect, the server ingests and deduplicates, the dashboard shows what is happening now, and Gemini helps prioritise by severity.

## 3. How it works

### High-level flow

```
Raspberry Pi (on the bus)
  CSI/USB camera  ──▶  frame capture
  NEO-6M GPS      ──▶  live lat/lon
  YOLOv5 model    ──▶  pothole detections + confidence + bbox size
  main.py         ──▶  POST /api/potholes
                            │
                            ▼
                  Urban Eyes server (Express)
                  MongoDB (or in-memory fallback)
                  Firebase / Firestore · Gemini AI
                            │
                            ▼
                  React dashboard · live map · admin · stats
```

### Components

- **Edge detector (`edge/`):** `main.py` runs YOLOv5 (NCNN / ONNX / `.pt`) on a Pi, reads GPS, and uploads detections. `requirements.txt`, `setup.sh`, `edge.env.example`, and `urban-eyes-edge.service` support setup, config, and boot auto-start.
- **Server (`server.ts`):** Express API on `POST /api/potholes`, `GET /api/potholes`, `PATCH /api/potholes/:id`, and `GET /api/stats`, backed by MongoDB Atlas with an automatic in-memory fallback.
- **Frontend (`src/`):** React 19 + TypeScript + Vite + Tailwind CSS v4, with Dashboard, PotholeMap, PotholeList, and AdminPanel components, Leaflet maps, and Recharts.
- **ML model:** The pothole detection model is in **[pothole_detection_yolov5_ML.ipynb](pothole_detection_yolov5_ML.ipynb)** — a YOLOv5 notebook used to train / evaluate the detector that powers the edge device.
- **Realtime / AI:** Firebase / Firestore and Google Gemini (`@google/genai`) support live updates and severity analysis.

For a more detailed edge-device view (camera choice, GPS wiring, model export, and boot auto-start), see **[edge/README.md](edge/README.md)**.

## 4. Setup and run

### Prerequisites

- Node.js 18+
- For the edge device: a Raspberry Pi 4/5 (64-bit OS), a CSI camera or USB webcam, and optionally a NEO-6M/8M GPS module.

### Run the app (frontend + server)

```bash
# 1. Install dependencies
npm install

# 2. Configure secrets
cp .env.example .env   # add your GEMINI_API_KEY + MongoDB credentials

# 3. Run
npm run dev            # → http://localhost:3000
```

The server starts on **http://localhost:3000** and serves the API and the Vite frontend together.

### Configure environment variables

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

| Variable | Purpose |
|----------|---------|
| `GEMINI_API_KEY` | Google Gemini API key (required for AI analysis) |
| `APP_URL` | Public URL where the app is hosted |
| `DATABASE_URL` | **Preferred:** PostgreSQL connection string (e.g. Tiger Cloud free tier). When set, detections persist across restarts/redeploys. |
| `MONGODB_USER` / `MONGODB_PASSWORD` | MongoDB Atlas credentials (fallback when `DATABASE_URL` is absent) |
| `MONGODB_HOST` | Atlas cluster host (default: `cluster0.uotjzrt.mongodb.net`) |
| `MONGODB_DB` | Database name (default: `urban-eyes`) |

> [!NOTE]
> If neither PostgreSQL (`DATABASE_URL`) nor MongoDB is configured/reachable,
> the server logs `[MEMORY MODE]` and uses an in-memory store so the
> dashboard, map, and admin flows still work for demos.
> Data resets on restart.

### Run the edge detector

```bash
cd edge
chmod +x setup.sh && ./setup.sh     # one-shot Pi setup
source .venv/bin/activate
python main.py --verbose            # run the detector
```

No hardware yet? `python main.py --simulate` generates simulated detections to verify the full pipeline end-to-end.

### Deploy to Render

The app is hosted on **Render** at **https://urban-eyes-yk0f.onrender.com/** (Express API + built frontend served together on the same origin).

**Deploying to Render:**

1. Push this repo to GitHub, then in Render choose **New → Web Service** (or **Blueprint**) and connect the repo.
2. Set the build command to `npm run build` and the start command to `npm start` (the included [`render.yaml`](render.yaml) does this automatically when used as a Blueprint).
3. Add these environment variables in the Render dashboard (secrets are never stored in the repo):

   | Variable | Example |
   |----------|---------|
   | `NODE_ENV` | `production` |
   | `APP_URL` | `https://urban-eyes-yk0f.onrender.com` |
   | `GEMINI_API_KEY` | *(your Gemini key)* |
   | `MONGODB_USER` / `MONGODB_PASSWORD` | *(Atlas credentials)* |
   | `MONGODB_HOST` | `cluster0.uotjzrt.mongodb.net` |
   | `MONGODB_DB` | `urban-eyes` |

   > If MongoDB env vars are missing, the server logs `[MEMORY MODE]` and uses an in-memory store (data resets on restart).

4. Deploy — the server binds to Render's `PORT` automatically.

Point your edge devices at `https://urban-eyes-yk0f.onrender.com/api/potholes`.

## 5. Data or components

### Datasets / ML data

The trained pothole detector lives in **[pothole_detection_yolov5_ML.ipynb](pothole_detection_yolov5_ML.ipynb)**. It is the YOLOv5 model notebook for the on-bus detector and is kept in the repo so the ML workflow is versioned alongside the app. The notebook is included as-is so a reviewer can see the model research and outputs in context.

For the edge runtime that actually ships the model to the Raspberry Pi, see **[edge/README.md](edge/README.md)** — it covers model export formats (NCNN / ONNX / `.pt`), the `MODEL_PATH` config, and boot auto-start.

### Hardware components (edge device)

| Item | Notes |
|------|-------|
| Raspberry Pi 4 or 5 (64-bit OS) | Pi 5 is ~2–3× faster; Pi 5 + NCNN ≈ 14–15 FPS |
| Raspberry Pi Camera Module 3 / v2 (CSI) **or** a USB webcam | `main.py` auto-detects: picamera2 first, OpenCV fallback |
| NEO-6M / NEO-8M GPS module (optional) | Wired to GPIO UART (`/dev/serial0`) — see [edge/README.md](edge/README.md) for wiring |

No parts cost list is included yet because this PoC targets software-first validation and simulated detections when hardware is unavailable.

## 6. Results

### What is validated today

- **Detection upload:** Edge devices (or `--simulate`) can POST detections to `/api/potholes` with lat/lon, confidence, bus route/ID, and bbox size.
- **Duplicate clustering:** Nearby detections within ~10 m are deduplicated on the server, keeping the map clean.
- **Status workflow:** GCC admin updates move detections through `DETECTED → SENT_TO_GCC → VIEWED → ACTION_TAKEN`.
- **Analytics:** `GET /api/stats` returns totals, per-route, and per-severity counts.
- **Severity grading:** Gemini analysis is wired in for AI-based SMALL / MEDIUM / LARGE grading.
- **ML model availability:** The YOLOv5 notebook `[pothole_detection_yolov5_ML.ipynb](pothole_detection_yolov5_ML.ipynb)` is committed in the repo so the ML side is present and reviewable.

### Where it can fail / known limits

- The PoC currently relies on simulated or manually fed detections unless a trained pothole model and Pi hardware are attached.
- GPS fixes require a clear sky view; the edge device falls back to Wi-Fi-based location or a `COORDS_OVERRIDE` when there is no GPS.
- Generic COCO models (e.g. `yolo11n.pt`) cannot detect potholes; the edge device needs a **pothole-trained** model, built from the YOLOv5 notebook.
- Firebase config is public by design for Firebase Web apps; access is enforced by Firestore rules.
- No full production auth is applied to `POST /api/potholes` yet — see the Security section.

## 7. Demo and pitch links

- **Live demo:** https://urban-eyes-yk0f.onrender.com/
- **API endpoint for edge uploads:** `https://urban-eyes-yk0f.onrender.com/api/potholes`

Pitch video / deck links are placeholders for the reviewer-facing submission. Replace them here when available:

- **Pitch deck:** *(link to be added)*
- **Demo video:** *(link to be added)*

## 8. Team

- **SteveGodwin-007** — built the Urban Eyes Chennai PoC: the React frontend, Express server, Firebase/Gemini integration, edge-device YOLO detector scaffolding, and the YOLOv5 pothole detection notebook.

---

## ✨ Features

|  |  |  |
|---|---|---|
| 🎥 **Real-time detection**<br/><sub>YOLOv5 on Raspberry Pi buses with live GPS</sub> | 🗺️ **Live Chennai map**<br/><sub>Interactive Leaflet map of every pothole</sub> | 🤖 **AI severity grading**<br/><sub>SMALL / MEDIUM / LARGE via Gemini analysis</sub> |
| 🏛️ **GCC admin workflow**<br/><sub>DETECTED → SENT_TO_GCC → VIEWED → ACTION_TAKEN</sub> | 📊 **Analytics dashboard**<br/><sub>Per-route & per-severity stats with charts</sub> | 🔁 **Duplicate clustering**<br/><sub>10 m spatial dedupe keeps the map clean</sub> |

## 🏗️ Architecture

```
┌───────────────────────────┐         ┌───────────────────────────────────────────┐
│ Raspberry Pi (on the bus) │  HTTP   │ Urban Eyes server                         │
│                           │ ──────▶ │  Express API  (MongoDB / memory)         │
│  CSI/USB camera           │         │  React dashboard · map · admin · stats   │
│  NEO-6M GPS → main.py     │         │  Firebase / Firestore · Gemini AI        │
└───────────────────────────┘         └───────────────────────────────────────────┘
```

## 🧰 Tech Stack

| Layer | Technology |
|-------|------------|
| 🖥️ Frontend | React 19 · TypeScript · Vite · Tailwind CSS v4 |
| 🗺️ Maps | Leaflet + react-leaflet |
| 📈 Charts | Recharts |
| ⚙️ Server | Express (`server.ts`) |
| 🗄️ Database | MongoDB Atlas (with automatic in-memory fallback) |
| ⚡ Realtime | Firebase Firestore |
| 🤖 AI | Google Gemini (`@google/genai`) |
| 🤖 ML Model | YOLOv5 pothole detector (`pothole_detection_yolov5_ML.ipynb`) |
| 📡 Edge device | Python · YOLO (`edge/main.py`) |

## 🤖 ML Model

The pothole detection model lives in **[pothole_detection_yolov5_ML.ipynb](pothole_detection_yolov5_ML.ipynb)**.

- YOLOv5-based pothole detection notebook for the on-bus detector
- Used to train / evaluate the model that powers the edge device
- Kept in the repo so the ML workflow is versioned alongside the app

For the edge runtime that actually ships the model to the Raspberry Pi, see **[edge/README.md](edge/README.md)** — it covers model export formats (NCNN / ONNX / `.pt`), Model path config, and boot auto-start.

## 🔌 API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/potholes` | Report a pothole detection from an edge device (10 m duplicate clustering) |
| `GET` | `/api/potholes` | List all potholes, newest first |
| `PATCH` | `/api/potholes/:id` | Update status / remarks (GCC admin action, appends to history) |
| `GET` | `/api/stats` | Analytics: totals, per-route and per-severity counts |

### Example — report a detection

```bash
curl -X POST http://localhost:3000/api/potholes \
  -H "Content-Type: application/json" \
  -d '{
    "latitude": 13.0827,
    "longitude": 80.2707,
    "confidence": 0.87,
    "busRouteId": "21G",
    "busId": "CHN-BUS-7822",
    "bboxSize": 18240
  }'
```

## 📁 Project Structure

```
├── server.ts                  # Express API + Vite middleware
├── assets/                    # README banner & media
├── src/
│   ├── components/            # Dashboard, PotholeMap, PotholeList, AdminPanel
│   ├── lib/                   # Firebase / Firestore setup & helpers
│   ├── services/              # Gemini AI integration
│   └── types.ts               # Pothole, status, severity, stats models
├── edge/                      # Raspberry Pi YOLO detector (Python)
├── pothole_detection_yolov5_ML.ipynb   # YOLOv5 pothole ML model notebook
├── firestore.rules            # Firestore security rules
├── security_spec.md           # Security spec + "Dirty Dozen" test payloads
└── public/                    # Sample pothole photos
```

## 🛡️ Security

- 🔐 Secrets (`GEMINI_API_KEY`, MongoDB credentials) are read from environment variables and are **not** committed.
- 🧩 Firebase client config is public by design (Firebase Web apps); access is enforced by `firestore.rules`.
- 🧪 Server-side validation and update restrictions are specified in **[security_spec.md](security_spec.md)**, including the "Dirty Dozen" test payloads.
- 🔓 `POST /api/potholes` is designed for public edge writes; for production, protect it with a shared secret or API key in both `server.ts` and `edge.env`.

---

<p align="center">
  <sub>Built with ❤️ in Chennai · Urban Eyes Chennai · Greater Chennai Corporation</sub>
</p>
