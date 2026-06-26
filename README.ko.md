# AI Travel Agent — LangGraph Multi-Agent System

[English](./README.md)

This is the documentation for the AI Travel Agent project. Please refer to the [English README](./README.md) for full details.

## Overview

A production-ready AI travel planning assistant built with **LangGraph**, **FastAPI**, and **Google Gemini**. The system understands natural language travel requests, searches flights/hotels/activities in parallel, and generates personalized travel packages.

## Quick Links

- **[Main README (English)](./README.md)** — complete documentation, setup guide, API reference
- **Live API Docs** — http://localhost:8000/docs (when server is running)

## Key Capabilities

- Natural-language travel request → structured `TravelPlan`
- Parallel search across flights (Amadeus), hotels (Amadeus + Hotelbeds), activities (Amadeus)
- LLM-driven package generation (Budget / Balanced / Premium)
- Human-in-the-loop: customer-info form mid-conversation
- CRM (HubSpot) + SMS (Twilio) integration

## License

MIT
