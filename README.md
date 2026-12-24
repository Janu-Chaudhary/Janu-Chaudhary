# Janu Chaudhary

Founding-team engineering intern at chardi.ai, an opportunity-intelligence startup, working across the data-acquisition pipeline, the API gateway, database layer, and job-scheduling infrastructure, with parts of the frontend. Since June 2026: 1,400+ commits (993 root-caused bug fixes, not new features) and 189 merged pull requests, filed through my company GitHub account ([janu-droid](https://github.com/janu-droid)), same work.

Alongside the internship, contributing to [1ERP](https://1erp.solutions/) (pilot stage, invite-only), an offline-first ERP for small manufacturing units built with two friends. My own part there has been infrastructure and security rather than the core product: found and fixed a live rate-limit bypass (the login limiter trusted a client-spoofable X-Forwarded-For header, caught via 14 failed admin logins in a row with no 429), stood up the free-tier public demo on Render and Neon including handling Neon's idle-connection drops so the server doesn't crash mid-request, and did the engineering for the rebrand from industry-specific branding to the neutral identity it shows pre-login now.

**Highlights**

- **50+ countries** of live connector coverage: Indian state portals, EU TED, Gulf and Southeast Asian procurement boards, shipped across 66 pull requests against REST APIs, Playwright-driven SPAs, OCDS archives, and captcha-gated document downloads.
- **Security**: closed issues spanning authentication, request validation, and resource-exhaustion classes, each root-caused and patched at the source rather than filtered downstream.
- **AI and infrastructure cost control**: spend caps, circuit breakers, and a dedicated cost-guardrail suite across the AI extraction pipeline, a database query fixed back under its runtime budget, and paid-proxy spend eliminated entirely on Indian sources.
- **Self-healing pipeline**: connectors recover automatically from halted or stale states instead of a manual restart, via halt-reason persistence, staleness detection, and canonical-ID dedup.
- **Cross-platform integrations**: vault sync to OneDrive and SharePoint, calendar sync to Google Calendar and Outlook, and a per-document citation system.

## Stack

Python, TypeScript, C++, Next.js, Express, Fastify, FastAPI, PostgreSQL, Prisma, Supabase, Docker, GCP Cloud Run, Vercel, Render, PyTorch, LightGBM, LangChain, HuggingFace Transformers, Vertex AI, Gemini, Groq

## Projects

**[health-transcriber](https://github.com/Janu-Chaudhary/health-transcriber)** — clinical AI scribe

Turns a recorded consultation into a SOAP note a doctor will actually sign, not just a transcript. Speaker-labeled across Indian English, Hindi, and Hinglish, with note generation on Gemini sitting behind a provider-agnostic ASR layer, so the transcription engine can change without rewriting the pipeline. Next.js, Express, Supabase.

**[OpenTune](https://github.com/Janu-Chaudhary/OPEN-TUNE)** — real-time pitch-correction engine

Built because the free mobile autotune tools ship 2010-era DSP: presets instead of control, flattened formants, a result that sounds like cheap autotune. A portable C++17 engine designed for under 20ms round-trip latency with formants preserved, written from scratch instead of wrapped around an existing library. Early-stage: offline pitch detection and correction are working; real-time processing and the Indian-music-specific model aren't built yet.

**[PolypHunter](https://github.com/Janu-Chaudhary/PolypHunter)** — polyp segmentation in colonoscopy video

Four segmentation architectures (U-Net, ResNet/MobileNet U-Net, Attention U-Net, SegFormer), one real question: which one holds up on the polyps that are easy to miss. Scored on Dice/IoU and inference speed on Kvasir-SEG, with a specific breakdown of failures on small and flat polyps, the cases a single aggregate score hides.

**[Predict-11](https://github.com/Janu-Chaudhary/Predict-11)** — IPL fantasy squad optimiser

Most fantasy-squad tools rank players; this one optimises the XI. A LightGBM model scores players on head-to-head matchups, venue history, and recent form across 19 seasons of IPL data (2008-2026), outputs a quantile range per player instead of a point estimate, and an exact-XI optimiser turns that into an actual squad. Next.js, FastAPI, Postgres, with a Model Lab for comparing runs.

A few other things live in the repos tab: a government-contracts dashboard pulling 130,000+ records across 15 portals (chardi-contracts), a two-stage NLP crisis-detection chatbot built solo within a group project (MindSahayak), a file-watching daemon in Java (Gatekeeper), a from-scratch Myers diff implementation, and a StackOverflow trend scraper.

## How I work

I debug by symptom, diagnosis, fix, why-it-worked, in that order, and I write it down: a log I keep of every real defect hit during a course, each entry naming the exact command that gave away the cause, like a memory benchmark that measured a forked child from the moment it still held a full copy of its parent's memory, not what the program itself actually used, rather than the first guess that seemed to fix it. Before code, a spec and a decision log that records what I rejected and why, not just what I picked, so a choice from three months ago is still defensible, not just remembered.

Led a 4-person team building a multi-tenant hiring platform: merged and integrated features built by every teammate, not just my own, into one working release under a hard deadline.

Claude Code is my primary pair programmer. Every project it works in gets its own written rules first: what it can touch, what needs my sign-off before it ships, not just a prompt and a hope. The agent drafts; the root cause, verified against the real system, is mine before anything ships.

## Reach me

[LinkedIn](https://www.linkedin.com/in/janu-chaudhary-7063242a6) · [januchaudhary2004@gmail.com](mailto:januchaudhary2004@gmail.com)
