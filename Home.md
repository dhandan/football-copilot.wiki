# Football Copilot Wiki

Football Copilot is a personal AI, analytics and predictive modelling experiment built to deepen my practical understanding of modern AI applications.

I built the initial application from first principles rather than starting with an orchestration framework, allowing me to explore the mechanics of LLM tool calling, deterministic routing, conversational analytics and statistical prediction.

## What Football Copilot combines

- Local LLM inference using Qwen and Ollama
- Deterministic analytical tools
- Conversational football analytics
- DuckDB
- Streamlit
- Poisson-based match prediction
- Walk-forward model validation
- Historical bookmaker market benchmarking
- Live Premier League fixture ingestion
- Promoted-team cold-start modelling
- Prospective 2026/27 Gameweek predictions

## 2026/27 Live Experiment

For the 2026/27 Premier League season, Football Copilot is being run as a prospective modelling experiment.

Predictions are generated and frozen before each Gameweek.  Once matches have been completed, predictions will be evaluated against the actual results.

The objective is to create an auditable season-long record of model performance rather than retrospectively optimising predictions.

## Documentation

This Wiki documents the methodology and engineering behind the project.

- Architecture
- Prediction Model
- Model Validation
- Promoted Team Cold Start
- Live 2026/27 Experiment
- AI Architecture
- Project Roadmap

## Development Roadmap

**V1:** Prove the live 2026/27 prediction and monitoring system.

**V1.5:** Develop and validate challenger prediction models.

**V2:** Introduce LangChain and LangGraph for stateful agent orchestration.

**V3:** Containerise and deploy Football Copilot to the cloud with a replaceable LLM inference layer.

**V4:** Extend the platform with FPL Copilot for player-level prediction and Fantasy Premier League decision intelligence.

## Design Principle

The LLM is not the source of truth for football statistics or match predictions.

Football Copilot uses the LLM for natural-language interpretation and explanation, while deterministic analytical tools and statistical models perform the underlying calculations.