# Phase 0: Prerequisites (Data Scientists Only)

> If you're coming from software engineering or ML engineering, skip this phase entirely and start at [Week 01](../week-01/README.md).

**Timeline:** 4 weeks before starting the main course

**The gap:** You've been building in notebooks. AI engineering happens in production. The distance between a working notebook and a working service is the distance this phase covers.

---

## Pre-Week 1: FastAPI + Docker

### Why This First

> "Docker, FastAPI, CI/CD, Git branching. You already have a PhD or years of modeling experience. Learning containerization feels like a step backward. It's not. It's the step that makes everything else possible."
> — The AI Engineer Guide

### Study

- **FastAPI:** Build one endpoint that takes a JSON payload and returns a prediction
  - You need: POST routes, Pydantic models, and async. That's it.
  - Don't learn the whole framework
- **Docker:** One Dockerfile that runs your FastAPI app
  - Learn: `docker build`, `docker run`, `docker compose`
  - Skip Kubernetes entirely at this stage

### Build

A sentiment analysis API:
1. FastAPI endpoint that accepts text
2. Returns structured JSON with sentiment + confidence
3. Runs inside a Docker container on a cloud VM

### Checkpoint

Deploy a simple API endpoint inside a Docker container. If you can hit it from curl and get a response, move on. If "deploy" still means "share a notebook link," you're not done.

---

## Pre-Week 2: Git + First Deploy

### Study

- Git: Branch, PR, merge
- If you're still committing to main, fix that before anything else

### Build

- Create a repo for your FastAPI project
- Make a feature branch, open a PR, merge it
- Deploy to any cloud VM (even a free tier)

---

## Pre-Weeks 3–4: MLOps Fundamentals

### Study

- **[DataTalksClub/mlops-zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp)** (~14K stars)
  - Weeks 1 through 4 only
  - Experiment tracking, pipelines, deployment
  - Skip the Kubernetes and advanced monitoring sections until you've shipped something real

### Build

By end of pre-week 4, deploy a sentiment analysis API that:
- Takes a text payload via FastAPI
- Runs inference
- Returns structured JSON
- Runs inside a Docker container on a cloud VM

That's your proof you can ship.

### Checkpoint

> "This phase will feel slow. You already know Python. You already understand ML. Now you're learning Docker. But this is the phase that separates data scientists who build AI products from data scientists who demo them."
> — The AI Engineer Guide

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [FastAPI](https://fastapi.tiangolo.com/) | N/A | POST routes, Pydantic models, async |
| [Docker](https://docs.docker.com/get-started/) | N/A | Build, run, compose |
| [DataTalksClub/mlops-zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) | ~14K | Weeks 1–4 only: experiment tracking, pipelines, deployment |

---

*Credit: All recommendations from "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
