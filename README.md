<div align="center">

# 🧠 Sage

**AI-Powered Scheduling Assistant with Zero-UI**

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Telegram_Mini_App-2CA5E0?style=flat-square&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL + PG vector-2CA5E0?style=flat-square&logo=postgresql&logoColor=white" />
</p>

[Architecture](#-architecture) • [Key Features](#-key-features) • [Performance & Economics](#-performance--economics) • [Tech Stack](#-tech-stack)

</div>

---

## 📌 Overview

**Sage** is an intelligent AI assistant that automates time management and schedule planning. Built as a Telegram-first application, it eliminates the "planning paralysis" caused by managing tasks across multiple platforms. 

Forget manual calendar entry — just tell Sage what you need to do (via text or voice), and it will use LLMs to extract your intent and a Constraint Satisfaction Problem (CSP) solver to automatically find the perfect slot in your Google Calendar.

> **Note:** The live bot is currently offline. See the screenshots below for the interface showcase.

<br>

<div align="center">
  <img src="screenshots/1.png" width="100%" alt="Sage App Interface - Part 1" />
  <br><br>
  <img src="screenshots/2.png" width="100%" alt="Sage App Interface - Part 2" />
</div>

<br>

## 🚀 The Problem & Solution

Modern productivity tools (like Notion AI or Motion) either lack automated time-blocking or are too complex for daily use.

**Sage solves this by introducing:**
- **Zero-UI Input:** Add tasks on the go using natural language or voice messages.
- **Algorithmic Planning:** Unlike simple reminders, Sage actively resolves schedule conflicts and optimizes task placement.
- **Contextual Memory:** The AI remembers your habits, constraints, and past tasks using vector embeddings.

## ✨ Key Features

- **🗣️ Natural Language Processing:** Translates casual messages into strict JSON structures.
- **🗂️ CSP Scheduling Solver:** Uses Google OR-Tools to fit tasks into your existing schedule based on priority, deadlines, and available time slots.
- **📅 Google Calendar Sync:** Seamless two-way integration. Changes in Sage reflect in Google Calendar, and vice versa.
- **📱 Telegram Mini App:** A responsive React-based interface embedded directly inside Telegram for schedule overview and settings.
- **🧠 Persistent Memory:** RAG-based context retrieval ensures the assistant doesn't ask the same questions twice.

## 🏗 Architecture

The system is built on a modern microservices-inspired architecture:

1. **Input Layer:** Telegram Bot receives text/voice message.
2. **Intent Extraction:** Gemini LLM processes the message and generates tool calls (CREATE, UPDATE, DELETE).
3. **Solver Layer:** The scheduling engine (Google OR-Tools) checks Google Calendar availability and finds the optimal time slot using CSP logic.
4. **Data Layer:** Task and memory data are saved in PostgreSQL (with pgvector for embeddings).
5. **UI Layer:** Users can manage the generated schedule via the integrated Next.js Telegram Mini App.

## 📊 Performance & Economics

Sage was designed with strict unit economics and scalability in mind. By utilizing lightweight models (Gemini Flash-Lite), the infrastructure costs remain extremely low while maintaining high generation speed (100+ tps).

| Metric | Cost / Value |
|--------|--------------|
| Average cost per request | `$0.0008` |
| Avg. user requests per day | `~20` |
| **Total cost per user / month** | **`< $0.60`** |

This cost efficiency allows the product to be highly scalable and profitable even at a low subscription tier.

## 🛠 Tech Stack

### Backend & Data
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/pgvector-316192?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_OR--Tools-4285F4?style=flat-square&logo=google&logoColor=white" />
</p>

### Frontend (Mini App)
<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" />
</p>

### AI & Integrations
<p>
  <img src="https://img.shields.io/badge/OpenRouter_API-111111?style=flat-square&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Telegram_Bot_API-2CA5E0?style=flat-square&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_Calendar_API-4285F4?style=flat-square&logo=googlecalendar&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
</p>

---

<div align="center">
  <i>Designed and built by Daniil Terentev</i>
</div>
