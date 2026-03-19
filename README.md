# AI Meeting Intelligence System

## Overview

This project is a production-style AI system that processes meeting recordings into structured, searchable knowledge.

It converts raw meeting audio into:

* Transcripts
* Summaries
* Action items
* Semantic search capabilities

---

## Problem Statement

Meetings generate large amounts of unstructured conversational data, making it difficult to extract decisions, action items, and insights efficiently.

---

## Solution

An event-driven, distributed AI pipeline that:

1. Transcribes meeting audio using ASR (Whisper)
2. Extracts summaries and action items using LLMs
3. Stores embeddings for semantic search using vector databases

---

## Architecture (Phase 1 - Batch Processing)

User Upload
→ API (FastAPI)
→ Object Storage (Audio)
→ Queue (Redis/Kafka)
→ Chunking Service
→ Transcription Workers (GPU)
→ LLM Processing
→ Embedding Generation
→ Vector Database + PostgreSQL

---

## Tech Stack

* **Backend**: FastAPI
* **Queue**: Redis / Kafka
* **ML Models**: Whisper, LLMs (HF/OpenAI)
* **Vector DB**: ChromaDB / FAISS
* **Database**: PostgreSQL
* **Infra**: Docker

---

## Current Status

🚧 Initial project structure setup (Phase 1)

---

## Next Steps

* Implement API service
* Build audio chunking pipeline
* Add transcription worker
* Integrate queue system

---

## Future Improvements

* Real-time meeting processing
* Advanced retrieval (hybrid search)
* Speaker diarization
* UI dashboard
