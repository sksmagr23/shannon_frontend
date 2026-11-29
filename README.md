# AI-Powered Renewable Energy Forecasting System
 
> Built by **Team Shannon** for the **NTPC Green Energy** PS (*Hack It Out | Technex '25*).

| **Walkthrough** | [Google Drive](https://drive.google.com/file/d/1pIcWYlaXRIj1S6T_xwdqJXnZvD46Xhnr/view?usp=sharing)  |
| **Live Web App** | [shannonntpc.vercel.app](https://shannonntpc.vercel.app/) |

---

## Overview

### Problem Statement

Renewable energy sources such as **solar** and **wind** are inherently intermittent and heavily dependent on rapidly changing meteorological conditions. This unpredictability introduces major challenges in balancing power supply and demand, increasing the risk of grid instability and forcing higher reliance on fossil-fuel backup generation. Accurate, accessible energy forecasting is essential for grid stability, resource optimization, and transitioning toward sustainable power systems.

### Our Solution

A full-stack, web-based **AI-powered renewable energy forecasting platform** that predicts normalized **Solar**, **Wind**, and **Hydro** energy generation for any location selected on an interactive map. It combines:

1. **Real-time & historical meteorological data** fetched dynamically via the **Open-Meteo API**.
2. A **stacked deep learning & gradient-boosted ensemble** served over a **FastAPI** inference service.
3. **Interactive geospatial selection** powered by **Mapbox GL JS** (search autocomplete, click-to-pin, browser geolocation, and reverse geocoding).
4. **Interactive visual analytics** (Recharts trend lines and distribution donut charts) paired with **LLM-generated insights & optimization recommendations** powered by **Groq**.

---

## System Architecture

> ![SHANNON System Architecture](./architecture.png)


### End-to-End Workflow

1. **Authentication & Entry (`/`)**: Users land on the Shannon web app and authenticate securely via **Google** or **GitHub OAuth** using **NextAuth.js** (JWT sessions).
2. **Location Selection (`/map`)**: Users pick any region of interest using Mapbox search autocomplete, clicking directly on the map, or clicking **Use My Location** (browser Geolocation + Mapbox reverse geocoding).
3. **Shareable Routing (`/dashboard?lat=...&lng=...&cityName=...`)**: Clicking **Analyze Location** encodes coordinates and place name into URL query parameters so forecasts can be revisited or shared directly.
4. **Weather Fetching & Inference (`POST /predict`)**: The Next.js dashboard sends `[lat, lng, timestamp]` to the **FastAPI** backend. The backend queries **Open-Meteo** for the past 13 days and next 7 forecast days across 10 meteorological parameters, aggregates 6-hourly readings into daily values, applies Min-Max normalization, builds sliding 7-day windows (`14 × 7 × 10`), runs the **GRU** temporal feature extractor, and passes the concatenated feature vectors to three **XGBoost** models (`solar_gen`, `wind_gen`, `hydro_gen`).
5. **Visualization & AI Recommendations**: The dashboard renders a 4-slide interactive carousel (Solar, Wind, Hydro generation efficiency trends with a **Present** reference line, plus a Power Generation Distribution donut chart), an efficiency & generation-share metrics table, and calls **Groq (`llama-3.3-70b-versatile`)** to produce 4 localized key findings and 4 actionable optimization recommendations.

---

## Key Features

- **Interactive Mapbox Location Picker (`/map`)**
  - Autocomplete location search (up to 5 real-time suggestions via Mapbox Geocoding API).
  - Click-to-select pin placement with reverse geocoding to automatically resolve city names.
  - One-click **Use My Location** via browser Geolocation API with smooth `flyTo` transitions.
- **Multi-Source Renewable Forecasting (`/dashboard`)**
  - 14-day rolling window covering historical baseline and upcoming 7-day forecast for **Solar**, **Wind**, and **Hydro** generation efficiency.
  - Visual **"Present"** vertical reference line separating past trends from future forecasts.
  - **Power Generation Distribution** donut chart comparing relative contributions across sources.
  - **Energy Generation Analysis** table displaying efficiency and generation share per source.
  - Carousel navigation with smooth Framer Motion transitions and graceful fallback handling.
- **AI-Powered Insights & Recommendations (Groq LLaMA 3.3 70B)**
  - Automatically evaluates generation mix percentages and directional trends across Solar, Wind, and Hydro.
  - Generates **4 data-backed Generation Insights** and **4 Optimization Suggestions** tailored to the selected location.
- **Secure OAuth Authentication (NextAuth.js)**
  - Sign in via **Google** or **GitHub** through a clean modal workflow with JWT-based sessions and toast notifications.
- **Responsive UI**
  - Designed for desktop, tablet, and mobile viewports using Tailwind CSS, Ant Design, and Framer Motion.

---

## Machine Learning Pipeline

### Dataset & Features

- **Data Sources**:
  - **Weather Data**: 5 years of daily meteorological history collected via the **Open-Meteo API**.
  - **Generation Data**: Historical Solar, Wind, and Hydro power generation datasets sourced from **NITI Aayog** across Indian regions (including Kerala, Tamil Nadu, etc.).
- **Dataset Size**: ~5,000 daily records.
- **Input Features (10 weather features)**:
  1. `relative_humidity_2m` (%)
  2. `surface_pressure` (hPa)
  3. `cloud_cover` (%)
  4. `direct_radiation` (W/m²)
  5. `diffuse_radiation` (W/m²)
  6. `temperature_2m_max` (°C)
  7. `sunshine_duration` (s)
  8. `precipitation_sum` (mm)
  9. `wind_speed_10m_max`
  10. `shortwave_radiation_sum`
- **Target Variables (3 normalized outputs in `[0, 1]`)**: `solar_gen`, `wind_gen`, `hydro_gen`.

### Data Preprocessing

1. **Localized Outlier Removal (Binning)**: Data is partitioned into bins of 100 points; values falling outside `(-3σ, +3σ)` of each bin's local distribution are removed (~6% outliers filtered).
2. **Min-Max Normalization**: Features and targets are scaled to `[0, 1]` for uniform distributions and faster convergence. Because predictions are normalized, outputs can be scaled proportionally to any site's installed min/max generation capacity.
3. **Sliding Time Windows**: During inference (`ML_Model/main.py`), 20 daily weather records (13 past days + 7 forecast days) are unfolded into 14 sliding 7-day sequences of shape `(14, 7, 10)`.

### Stacked Ensemble Model (GRU + XGBoost)

SHANNON uses a two-stage stacked architecture where a deep recurrent network captures temporal weather dynamics and target-specific gradient-boosted trees model non-linear feature interactions:

- **Stage 1 — PyTorch GRU Feature Extractor (`GRU_MODEL` in `ML_Model/main.py`)**
  - Architecture: `nn.GRU(input_size=10, hidden_size=512, num_layers=10, dropout=0.1, bidirectional=False)` followed by `Linear(512 → 256)` and `Linear(256 → 3)`.
  - Training setup: `100` max epochs with Early Stopping (`patience = 10`), **Adam** optimizer (`lr = 0.0001`), and **Cosine Annealing** learning rate scheduler.
  - Serialized weights: `ML_Model/model_weights_gru2.pth`.
- **Stage 2 — Target-Specific XGBoost Predictors (`GridSearchCV`-tuned)**
  - Input: Horizontal concatenation of the last timestep's 10 normalized weather features and the 3-dimensional GRU output vector (`13` features per day).
  - Serialized models: `ML_Model/best_xgb_models_1.pkl` (and per-target JSON exports `best_xgb_model_*_1.json`).

| Target | `learning_rate` | `max_depth` | `n_estimators` | Saved Weights |
| :--- | :---: | :---: | :---: | :--- |
| `solar_gen` | `0.05` | `7` | `500` | `best_xgb_model_solar_gen_1.json` |
| `wind_gen` | `0.05` | `7` | `200` | `best_xgb_model_wind_gen_1.json` |
| `hydro_gen` | `0.10` | `9` | `300` | `best_xgb_model_hydro_gen_1.json` |

### Model Performance

| Metric | Value |
| :--- | :---: |
| **Mean Absolute Error (MAE)** | `0.0706` |
| **R² Score** | `0.7359` |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js (App Router), React, Tailwind CSS |
| **GeoMaps** | Mapbox GL JS, Browser Geolocation API |
| **AI & LLM Insights** | Groq SDK (`llama-3.3-70b-versatile`) |
| **ML Backend** | Python, FastAPI, Uvicorn, PyTorch, XGBoost, NumPy, Pydantic |
| **Weather Data** | Open-Meteo Forecast API |
| **Deployment** | Docker, Google Cloud Platform (GCP VM), Vercel, Firebase SDK |

---

## API Reference

### 1. ML Inference Service (`ML_Model/main.py`)

#### Health Check
```http
GET /
```
**Response (`200 OK`)**
```json
{
  "message": "API is running!"
}
```

#### Predict Renewable Generation
```http
POST /predict
Content-Type: application/json
```
**Request Body**
```json
{
  "Message": [28.6139, 77.2090, 1735689600000]
}
```
> `Message` contains `[latitude, longitude, timestamp_ms]`.

**Response (`200 OK`)**
```json
{
  "solar_gen": [0.62, 0.58, "... (14 normalized values in 0..1)"],
  "wind_gen":  [0.31, 0.29, "... (14 normalized values in 0..1)"],
  "hydro_gen": [0.44, 0.46, "... (14 normalized values in 0..1)"],
  "dates":     ["2025-05-03", "2025-05-04", "... (14 ISO dates)"]
}
```

### 2. Next.js API Routes (`shannon/src/app/api`)

| Endpoint | Method | Description |
| :--- | :---: | :--- |
| `/api/auth/[...nextauth]` | `GET`, `POST` | Handles Google and GitHub OAuth login, callback, and JWT session management. |
| `/api/analysis` | `POST` | Queries Groq (`llama-3.3-70b-versatile`) to return JSON `{ keyFindings, recommendations }`. |

---

## Getting Started

### Prerequisites

- **Node.js** `>= 18.x` and **npm** (or yarn/pnpm)
- **Python** `3.10+` (or **Docker** for running the ML backend in a container)
- API keys & credentials for:
  - [Mapbox](https://account.mapbox.com/) access token
  - [Groq](https://console.groq.com/) API key
  - [Google Cloud OAuth](https://console.cloud.google.com/) and/or [GitHub OAuth](https://github.com/settings/developers) credentials
  - *(Optional)* Firebase project credentials

### 1. Clone the Repository

```bash
git clone https://github.com/sksmagr23/shannon_frontend.git
cd shannon_frontend
```

### 2. Run the ML Inference Backend (`ML_Model`)

#### Option A: Using Docker (Recommended)

```bash
cd ML_Model
docker build -t shannon-ml-api .
docker run -p 8080:8080 shannon-ml-api
```

#### Option B: Local Python Environment

```bash
cd ML_Model
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8080 --reload
```

Verify the service is running at `http://localhost:8080/`.

### 3. Run the Next.js Frontend (`shannon`)

Open a new terminal from the repository root:

```bash
cd shannon
npm install
```

Create a `.env.local` file inside `shannon/` (see [Environment Variables](#environment-variables)), then start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Environment Variables

Create `shannon/.env.local` with the following variables:

```env
# --- ML Inference Endpoint ---
# Full URL to the FastAPI /predict endpoint (local or deployed GCP URL)
NEXT_PUBLIC_ML_API_KEY=http://localhost:8080/predict

# --- Mapbox ---
NEXT_PUBLIC_MAPBOX_TOKEN=your_mapbox_public_token

# --- Groq AI (LLaMA 3.3 70B Insights) ---
NEXT_PUBLIC_GROQ_API_KEY=your_groq_api_key

# --- NextAuth & OAuth Providers ---
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_random_nextauth_secret

NEXT_PUBLIC_GOOGLE_ID=your_google_oauth_client_id
NEXT_PUBLIC_GOOGLE_SECRET=your_google_oauth_client_secret

NEXT_PUBLIC_GITHUB_ID=your_github_oauth_client_id
NEXT_PUBLIC_GITHUB_SECRET=your_github_oauth_client_secret

# --- Firebase (Optional — used in src/firebase/firebaseConfig.js) ---
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_firebase_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_firebase_app_id
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=your_firebase_measurement_id
```

---

## Deployment

- **Frontend (Vercel)**: Connect the repository to [Vercel](https://vercel.com/), set the **Root Directory** to `shannon`, configure the environment variables above, and deploy.
- **ML Backend (Google Cloud Platform)**: Build and deploy the Docker image from `ML_Model/Dockerfile` onto a GCP VM (tested on `1 vCPU / 1 GB RAM` using **Gunicorn** with **Uvicorn** workers for concurrency and high availability) and expose port `8080` to the frontend via `NEXT_PUBLIC_ML_API_KEY`.

---
