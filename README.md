# Janu Chaudhary

**Computer Science Undergrad @ Sitare University, Lucknow**

I build practical software at the intersection of **AI**, **data engineering**, and **backend systems** — from government procurement intelligence platforms to NLP-powered mental health chatbots.

---

## 🛠 Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)

**Web & Backend**
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)

**Data & AI / ML**
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)

**Infrastructure & Tools**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

---

## 🚀 Featured Projects

### 🏛 [Chardi Contracts](https://github.com/Janu-Chaudhary/chardi-contracts) — Government Procurement Intelligence Platform

> **Live → [chardi-contracts.vercel.app](https://chardi-contracts.vercel.app)**

Built as a trial project for [Chardi.ai](https://chardi.ai) — a Bloomberg Terminal for institutional opportunities. Aggregates **135,000+ government contracts** across 15 federal, state, county, and city portals into a single normalized, searchable dashboard. Updated daily.

**What makes it non-trivial:**
- 15 async Python workers, each handling a different portal's quirks — REST APIs, Playwright browser automation, Socrata CSV feeds, CKAN + XLSX, `__NEXT_DATA__` JSON parsing
- SHA-256 deterministic IDs + `ON CONFLICT DO UPDATE` upserts — idempotent pipeline safe to run daily without duplicates
- Pre-aggregated `award_winners` table from 109k+ awarded contracts powers a **"Who has won similar?"** enrichment feature with <10ms query time
- 14 parallel GitHub Actions jobs with `continue-on-error` — one portal going down doesn't abort the rest
- Full-text search, URL-persistent filters, CSV/JSON export, mobile-first responsive UI

`Python` `asyncpg` `Playwright` `Next.js 16` `TypeScript` `Neon PostgreSQL` `GitHub Actions` `Vercel` `Tailwind` `shadcn/ui`

---

### 🏏 [Predict-11](https://github.com/Janu-Chaudhary/Predict-11) — IPL Fantasy Team Predictor
> **Live → [predict-11.netlify.app](https://predict-your-11.netlify.app)**


Built a predictive analytics engine using **Flask + Pandas** that generates optimal Dream11 squads by scoring players across three signals — head-to-head matchups, venue history, and recent form — over 15+ years of IPL data (2008–2025).

`Python` `Flask` `Pandas` `HTML/JS`

---

### 🧠 [MindSahayak](https://github.com/Janu-Chaudhary/MindSahayak) — AI Mental Health Companion

Architected a context-aware chatbot using **LangChain + Gemini 1.5** for Indian students. Built a hybrid NLP pipeline with **RoBERTa** (27-emotion classification) and **DistilBERT** (crisis scoring) achieving 100% recall on high-risk triggers.

`Python` `LangChain` `HuggingFace` `Gemini API` `NLP`

---

### 📁 [Gatekeeper](https://github.com/Janu-Chaudhary/Gatekeeper) — Automated File Triage Tool

A background Java daemon using **Java NIO WatchService** to monitor file system events in real-time, with a custom multithreaded event queue handling 500+ concurrent file operations without I/O blocking.

`Java` `Java NIO` `Multithreading` `Swing`

---

### 📊 [TagTrendz](https://github.com/Janu-Chaudhary/Tagtrendz) — StackOverflow Trend Analyzer
> **Live → [tagtrendz.netlify.app](https://tagtrendz.netlify.app)**


Scraped and indexed 27,000+ StackOverflow pages using **BeautifulSoup + Selenium**, built ETL pipelines for 45,000+ unique tags, and visualized 3 years of technology trend data.

`Python` `BeautifulSoup` `Selenium` `Pandas` `Flourish`

---

## 📈 GitHub Stats

<p align="left">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Janu-Chaudhary&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Janu-Chaudhary&layout=compact&theme=tokyonight&hide_border=true" />
</p>

---

## 📬 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-linkedin)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:su-24063@sitare.org)
