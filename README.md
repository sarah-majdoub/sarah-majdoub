### Hi, I'm Sarra 👋

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/typing-dark.svg">
  <img src="assets/typing-light.svg" alt="I work on computer vision, applied machine learning, data engineering, and retrieval & RAG">
</picture>

Final-year software engineering student at **INSAT** (Tunis), working in **computer vision, applied ML and data engineering**.

**Looking for a 6-month end-of-study internship starting February 2027.** Remote or on-site.
→ [Portfolio](https://sarra-majdoub.vercel.app) · [LinkedIn](https://www.linkedin.com/in/sarra-majdoub/) · majdoubsarah7@gmail.com

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/numbers-dark.svg">
  <img src="assets/numbers-light.svg" alt="R² 0.84 on fruit weight from RGB · ~40M records through a Spark pipeline · 2,719 companies collected by an async scraper · 4 internships since 2024">
</picture>

---

#### Experience

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/timeline-dark.svg">
  <img src="assets/timeline-light.svg" alt="Timeline: Colocqui (frontend) Nov 2024–Jan 2025, TUNIDEV (full-stack) Jul–Sep 2025, Datalia (full-stack) Mar–Apr 2026, vGreens (data science / CV) Jul–Sep 2026, next: end-of-study internship from Feb 2027">
</picture>

- **Data Science / CV intern @ vGreens** (Jul–Sep 2026): replaced a hand-tuned yield forecaster with a TabPFN pipeline shipped as a drop-in production API. Built strawberry weight estimation from plain RGB cameras: **R² 0.84, 1.48 g MAE** on 184 hand-weighed fruits.
- **Full-stack intern @ Datalia** (Mar–Apr 2026): owned a Partner Directory module end to end in a hexagonal architecture (TypeScript, Drizzle, PostGIS).

#### Projects

| | |
|---|---|
| 🧠 [**MindRAG**](https://github.com/Maher-Wali/Mental-Health-Companion) (team) | Mental-health chatbot grounded in clinical sources. Hybrid BM25 + dense retrieval, RRF fusion, cross-encoder reranking, local inference through Ollama. |
| 🚕 [**NYC Taxi pipeline**](https://github.com/Maher-Wali/projet-bigdata/tree/bigdata-pipeline) (team) | ~40M taxi + weather records through a Medallion architecture on HDFS, with Kafka + Spark Structured Streaming. One `docker compose up`. |
| 👁️ [**SmartRestaurantService**](https://github.com/sarah-majdoub/SmartRestaurantService) | Table occupancy and service timing from video: YOLO11, pose estimation, centroid tracking. |
| 🔎 [**thehub-nordic-scraper**](https://github.com/sarah-majdoub/thehub-nordic-scraper) | Async CLI that collects 2,700+ Nordic IT companies from a JSON API, with rate limiting, retries and GDPR-aware email discovery. |
| 🤖 [**PFE Match**](https://github.com/tarek-gritli/pfe-match) (team) | Semantic matching between student CVs and internship offers. FastAPI, Angular, embeddings. |

**How MindRAG answers a question:**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" alt="MindRAG retrieval pipeline: query rewrite → keyword routing → BM25 + dense retrieval (65/35) → RRF fusion → cross-encoder rerank → local LLM via Ollama">
</picture>

#### Recently active

<!-- RECENT:START -->
| Repo | What it is | Language | Last update |
|---|---|---|---|
| [**rentigo** (team)](https://github.com/meliuos/rentigo) |  | JavaScript | 7 Dec 2026 |
| [**thehub-nordic-scraper**](https://github.com/sarah-majdoub/thehub-nordic-scraper) | Async Python CLI that pulls 2,700+ Nordic IT companies from thehub.io's JSON API, with rate limiting, retries and GDPR-aware email discovery | Python | 20 Oct 2026 |
| [**SmartRestaurantService**](https://github.com/sarah-majdoub/SmartRestaurantService) | Restaurant table occupancy and service timing from video: YOLO11 detection, pose estimation to spot seated customers, centroid tracking | Python | 18 Oct 2026 |
| [**Mental-Health-Companion** (team)](https://github.com/Maher-Wali/Mental-Health-Companion) | RAG mental-health companion with hybrid retrieval and crisis detection | Python | 26 May 2026 |
| [**house-pricing** (team)](https://github.com/tarek-gritli/house-pricing) | House price prediction on scraped Tunisian listings | Jupyter Notebook | 16 Feb 2026 |
| [**pfe-match** (team)](https://github.com/tarek-gritli/pfe-match) | Web and mobile application to match students with companies for end of studies internship | Dart | 4 Feb 2026 |
<!-- RECENT:END -->

#### Stack

**ML & CV:** PyTorch · scikit-learn · OpenCV · YOLO · TabPFN
**Data:** PySpark · Spark Streaming · HDFS · Kafka · SQL · pandas · polars
**Retrieval:** RAG · Pinecone · BM25 · cross-encoders · Ollama
**Serving:** FastAPI · Docker · PostgreSQL / PostGIS · GitHub Actions
