# 📈 Market Rush — Portfolio Caching Engine

A production-style FinTech pipeline designed to solve the **"Thundering Herd"** problem that trading apps (like Zerodha or Groww) face exactly at 9:15 AM when the Indian stock market opens.

## 🚨 The Problem: The 9:15 AM Database Choke
At 9:15 AM, millions of retail investors open their trading apps simultaneously to check their updated portfolio values. 

If the backend attempts to calculate these portfolios in real-time by running heavy SQL queries (`SUM(buy_orders) - SUM(sell_orders)` across years of transaction history) for millions of users at the exact same second, the central database will instantly choke on I/O, max out its connections, and crash. 

**The Result:** Users face infinite loading screens, and the company loses revenue due to downtime.

## ✅ The Solution: Asynchronous Precomputation
To fix this, we must **decouple the heavy math from the live web server**. We don't need to calculate the portfolio when the user asks for it; we can calculate it *before* they ask.

1. **Precompute (Batch):** A heavy PySpark job runs locally (simulating an overnight cron job) to read raw trade data, calculate net holdings and total portfolio worth for all users.
2. **Cache (State):** The calculated portfolios are pushed to **Upstash Redis** (an in-memory database). Reads from RAM take sub-milliseconds.
3. **Serve (API):** A lightweight **FastAPI** backend is deployed to Render. It does *zero* math. It simply acts as a high-speed delivery boy, fetching the precomputed JSON from Redis and returning it.
4. **Display (UI):** A **Streamlit** dashboard provides a clean, interactive frontend for the user to query their specific portfolio.

## 🏗️ Architecture Diagram

    [ Local PySpark ] ──(Overnight Batch)──> [ Upstash Redis (Cloud) ]
                                                      │
                                                      │ (Sub-ms Reads)
                                                      ▼
    [ Streamlit Cloud ] <──(HTTP JSON)───── [ FastAPI on Render ]

<p align="center">
  <img src="architecture.png" alt="System Architecture" width="800">
</p>

## 🗂️ Project Repositories (Polyrepo)
This project is split into three repositories to simulate a real-world microservice deployment:

*   ⚡ **[Backend API Repository](https://github.com/Samanway-Pramanik/Market-Rush-Portfolio-Caching-Engine)** — FastAPI & Redis connection.
*   🎨 **[Frontend UI Repository](https://github.com/Samanway-Pramanik/Market-Rush-Portfolio-UI)** — Streamlit Dashboard.
*   📄 **Showcase Repository (Current Repo)** — Architecture, README, and local PySpark batch logic.

## 🛠️ Tech Stack
*   **Compute & Batch Processing:** Python, PySpark, Faker (Synthetic data)
*   **Database:** Redis (Upstash Cloud)
*   **Backend API:** FastAPI, Uvicorn
*   **Frontend UI:** Streamlit
*   **Cloud Deployment:** Render (API), Streamlit Community Cloud (UI)

## 🚀 How to Run Locally (The Full Pipeline)

### 1. Environment Setup
Create a `.env` file in both `batch_processing/` and `api/` and add your Upstash Redis URL:
    REDIS_URL=rediss://default:YOUR_PASSWORD@YOUR_ENDPOINT.upstash.io:6379

### 2. Generate Data & Run PySpark (Local Compute)
Run the batch pipeline to generate 100,000 synthetic trades and calculate user portfolios:
    cd data_generation
    python generate_data.py

    cd ../batch_processing
    python eod_batch.py
    python push_to_redis.py

### 3. Start the API & Frontend
Run these in two separate terminals:

**Terminal 1 (FastAPI Backend):**
    cd api
    uvicorn main:app --reload

**Terminal 2 (Streamlit Frontend):**
    cd frontend
    # Update API_URL in app.py to http://localhost:8000 (for running locally)
    streamlit run app.py

## 🔗 Live Demo
* 🚀 **[Live Streamlit Dashboard](https://market-rush-portfolio-samanway.streamlit.app/)**
* ⚡ **[Live FastAPI Endpoint (User 105)](https://market-rush-portfolio-caching-engine.onrender.com/portfolio/105)**
* 📖 **[Swagger API Docs](https://market-rush-portfolio-caching-engine.onrender.com/docs)**