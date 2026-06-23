# 🌍 AQI Analysis Agent

Get personalized health recommendations based on real-time air quality conditions for your location.

## Overview

This app fetches live AQI (Air Quality Index) data from [aqi.in](https://www.aqi.in) using Firecrawl, then generates tailored health recommendations via Groq's LLM (Llama 3.3 70B). It considers your medical conditions and planned outdoor activities to advise on safety.

## Features

- **Live AQI Data** — Scrapes real-time AQI, PM2.5, PM10, CO, temperature, humidity, and wind speed
- **LLM-Powered Recommendations** — Personalized health advice using Groq's LLama 3.3 70B model
- **Context-Aware** — Takes into account medical conditions (e.g., asthma, allergies) and planned activities
- **Two Interfaces** — Choose between Streamlit or Gradio

## Prerequisites

- Python 3.10+
- API keys for:
  - [Firecrawl](https://www.firecrawl.dev) — for scraping AQI data
  - [Groq](https://console.groq.com) — for LLM inference (free tier available)

## Installation

```bash
# Clone the repo
cd awesome-llm-apps

# Install dependencies
pip install -r requirements.txt
```

## Usage

### Streamlit

```bash
streamlit run aqi_analysis_streamlit.py
```

Open [http://localhost:8501](http://localhost:8501) in your browser. Enter your Firecrawl and Groq API keys in the sidebar, then fill in location and activity details.

### Gradio

```bash
python aqi_analysis_gradio.py
```

Open the local URL shown in the terminal. Enter your API keys in the accordion panel, then fill in the form.

## How It Works

1. **Input** — You provide city, state, country, optional medical conditions, and planned activity
2. **Scrape** — `AQIAnalyzer` uses Firecrawl to extract AQI data from aqi.in
3. **Analyze** — `HealthRecommendationAgent` sends the data to Groq's LLM with a structured prompt
4. **Output** — You receive personalized recommendations on activity safety, precautions, and timing

## Files

| File | Description |
|------|-------------|
| `aqi_analysis_streamlit.py` | Streamlit UI |
| `aqi_analysis_gradio.py` | Gradio UI |
| `requirements.txt` | Python dependencies |

## Dependencies

- `agno` — Agent framework
- `groq` — LLM inference
- `firecrawl-py` — Web scraping
- `gradio` / `streamlit` — UI frameworks
- `pydantic` — Data validation
