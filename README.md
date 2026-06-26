# AI Travel Agent — LangGraph Multi-Agent System

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)

![Demo](demo.png)

A production-ready AI travel planning assistant built with **LangGraph**, **FastAPI**, and **Google Gemini**. This system understands natural language travel requests, searches flights/hotels/activities in parallel, and generates personalized travel packages.

## What it does

- **Natural language understanding** — describe your trip in plain English, get structured results
- **Parallel search** — flights (Amadeus), hotels (Amadeus + Hotelbeds), activities (Amadeus) all at once
- **Smart packages** — LLM generates Budget / Balanced / Premium options based on your budget
- **Human-in-the-loop** — collects customer info mid-conversation before booking
- **CRM + SMS** — optional HubSpot integration and Twilio SMS notifications

## Architecture

```
┌──────────────────────────────────────────────────────┐
│  FastAPI server (backend/api/main.py)                │
│    POST /chat -> task_id (async, background)         │
│    GET  /chat/status/{task_id}                       │
│    POST /chat/customer-info                          │
└────────────────────────┬─────────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────────┐
│  LangGraph Workflow                                  │
│    call_model_and_tools  ──collecting_info──> END    │
│    call_model_and_tools  ──synthesizing────> synth   │
│    synthesize_results    ────────────────> END       │
└────────────────────────┬─────────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────────┐
│  Tools (parallel asyncio.gather)                     │
│    search_flights             Amadeus                │
│    search_and_compare_hotels  Amadeus + Hotelbeds    │
│    search_activities_by_city  Amadeus                │
│    send_sms_notification      Twilio                 │
│    send_to_hubspot            HubSpot                │
└──────────────────────────────────────────────────────┘
```

## Project Structure

```
backend/
  api/main.py             FastAPI application
  config/settings.py      Environment & client initialization
  models/                 FlightOption, HotelOption, ActivityOption, TravelPackage, TravelPlan
  integrations/
    amadeus_client.py     Hotel search, location conversion (airport/city/coordinates)
    hotelbeds_client.py   Hotel search with X-Signature auth
  tools/
    flights.py            search_flights tool
    hotels.py             search_and_compare_hotels tool
    activities.py         search_activities_by_city tool
    sms.py                send_sms_notification tool
    crm.py                send_to_hubspot tool
  graph/
    state.py              TravelAgentState definition
    analysis.py           enhanced_travel_analysis (request -> TravelPlan)
    nodes.py              call_model_node, synthesize_results_node, generate_travel_packages
    builder.py            Wire nodes + conditional edges + compile graph
  utils/helpers.py        Offer parsing, time sorting, sampling, default dates
frontend/travel-widget/   React chat widget (separate package)
tests/                    pytest unit & integration tests
```

## Quick Start

### Prerequisites

- Python 3.10+
- API keys: Google Gemini, Amadeus

### Setup

```bash
# Clone the repository
git clone <your-repo-url>
cd langgraph-travel-agent

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp env.example .env
# Edit .env and fill in your API keys:
#   GOOGLE_API_KEY       (required — https://aistudio.google.com/app/apikey)
#   AMADEUS_API_KEY      (required — https://developers.amadeus.com)
#   AMADEUS_API_SECRET   (required)

# Start the server
uvicorn backend.api.main:app --host 0.0.0.0 --port 8000 --reload
```

### Usage

```bash
# Send a travel request
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "4-day trip from Seoul to Paris, $3000 budget", "thread_id": "demo-001"}'

# Poll for results (use the task_id from the response)
curl http://localhost:8000/chat/status/{task_id}
```

Open **http://localhost:8000/docs** for interactive Swagger API documentation.

## API Reference

| Endpoint                   | Method | Description                  |
| -------------------------- | ------ | ---------------------------- |
| `/`                        | GET    | Health check                 |
| `/health`                  | GET    | Service status               |
| `/chat`                    | POST   | Start a travel planning task |
| `/chat/status/{task_id}`   | GET    | Poll for task completion     |
| `/chat/customer-info`      | POST   | Submit customer information  |
| `/chat/thread/{thread_id}` | DELETE | Clear conversation data      |

## Integration Matrix

| Service       | Required    | Used for                                     |
| ------------- | ----------- | -------------------------------------------- |
| Google Gemini | ✅ Yes      | LLM — analysis, package generation, response |
| Amadeus       | ✅ Yes      | Flights, hotels, activities                  |
| Hotelbeds     | ❌ Optional | Additional hotel inventory                   |
| Twilio        | ❌ Optional | SMS notifications                            |
| HubSpot       | ❌ Optional | CRM deal creation                            |

## Key Features

- **Async by design** — all external API calls run in parallel via `asyncio.gather`
- **Smart location conversion** — LLM auto-converts city names ↔ IATA airport codes ↔ Amadeus city codes
- **Customer info flow** — form triggers on first turn, stored info reused on subsequent turns
- **Package generation** — LLM creates up to 3 packages (Budget/Balanced/Premium) with cost breakdown
- **Modular architecture** — easy to swap providers (CRM, SMS, hotel data sources)

## Customization

- **Change CRM**: Update payload/endpoint in `backend/tools/crm.py`
- **Add hotel provider**: Create a new integration in `backend/integrations/` and call it from `backend/tools/hotels.py`
- **Modify graph flow**: Edit `backend/graph/builder.py` to add/remove nodes

## License

MIT
