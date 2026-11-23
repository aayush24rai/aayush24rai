<h1 align="center">Hi, I'm Aayush 👋</h1>

<p align="center">
  MS Computer Science @ Northeastern (Khoury) • BS CS & Math, Kansas State<br/>
  AI engineer focused on security • Looking for Summer 2027 internships & Fall 2027 co-ops
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aayush24rai/"><img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white" /></a>
  <a href="https://aayushrai.in"><img src="https://img.shields.io/badge/Website-000000?logo=googlechrome&logoColor=white" /></a>
  <a href="https://github.com/aayush24rai/aayush24rai/blob/main/RESUME_AAYUSH_RAI.pdf"><img src="https://img.shields.io/badge/Resume-FF5722?logo=readthedocs&logoColor=white" /></a>
  <a href="mailto:aayushrcs@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white" /></a>
</p>

---

### 👨‍💻 About

I build AI systems end-to-end, and I keep the AI on a short leash. In Doublethink, the model that holds the secret never reads the web. In SentinelDesk, the LLM drafts replies, but deterministic code decides what reaches a customer.

Before grad school I worked in a university SOC, so I tend to ask "how would someone break this?" early. I care about code that's boring to maintain: clear boundaries, good tests, and systems that fail loudly instead of quietly.

**Right now:** MS CS at Northeastern, building SafeCommit (a safety layer that stops AI agents from taking destructive actions) with NU Launch Labs, and contributing to [Hack for LA](https://github.com/hackforla/website).

---

### 🧩 Selected Projects

**🔐 [Doublethink](https://github.com/dudailia/hack1984)** · 🏆 1st Place, Most Startup-able, HACK1984 · [Demo](https://youtu.be/14i2ZpsT-Wo)
An AI research agent that can't leak the confidential data it holds. A local model holds the secret and never reads the web, a cloud model reads the web and never sees the secret, and a fail-closed gate is the only process allowed on the network. Red-teamed with 40 prompt injection attacks: a standard agent leaked the secret in 2, Doublethink in 0. I built the gate, the hash-chained audit ledger, the network guard, the planner, and the orchestration loop.
`Python` `Ollama` `Qwen3` `Claude API` `SQLite`

**🎫 [SentinelDesk](https://github.com/thaninbew/gdg-hackathon)** · 🏆 1st Place, GDG Boston x Northeastern Hackathon
A local-first IT support copilot for English and German tickets: the LLM writes, code decides. Calibrated classifiers triage type, team and priority (90.5% recall on urgent incidents), a deterministic safety gate escalates risky tickets with a readable reason, Gemma 4 drafts replies locally, and every sentence is checked against retrieved past tickets before it can be sent. A label audit found Gemini agreed with the dataset's priority labels only 36% of the time. Red-teamed with 40 attacks: plain RAG let 27 through, SentinelDesk let 1. I built the backend integration and grounding checks. Built by a team of 4 in 6 hours.
`Python` `scikit-learn` `ChromaDB` `Ollama` `Gemma` `FastAPI` `Next.js`

**🔥 [HeatSwitch](https://github.com/aayush24rai/heatswitch)** · [Live app](https://heatswitch-five.vercel.app) · [Demo](https://youtu.be/c6uy_ZNdKJ0)
Tells Boston residents whether a heat pump actually saves them money. Upload a gas, electric, or oil bill, Claude reads it, and pure TypeScript does the math: yearly savings, Mass Save rebates, payback. 144 unit and property-based tests, plus a ranking of 1,249 Boston buildings from the city's BERDO energy data. Built solo at Hackachusetts 2026.
`Next.js` `TypeScript` `Claude API` `Zod` `Vitest`

**🛡️ [LLMGuard](https://github.com/aayush24rai/llm-integrity-attestation)** · [Paper](https://github.com/aayush24rai/llm-integrity-attestation/blob/main/LLMGuard-Paper.pdf) · [Poster](https://github.com/aayush24rai/llm-integrity-attestation/blob/main/LLMGuard-Poster.pdf)
Capstone research on catching tampering with a locally deployed LLM. Once a model is loaded, it's usually trusted blindly. LLMGuard is a layered design that pairs TPM + Linux IMA (load-time file integrity) with TEE-backed behavioral attestation (runtime), so each layer covers the other's blind spot. Includes a threat model, a comparison of five attestation approaches, and a 10-page IEEE-format paper.
`Security` `TPM` `Linux IMA` `TEE` `LLMs`

**📋 [JobTrackr](https://github.com/aayush24rai/jobtrackr)** · Solo · [Live app](https://jobtrackr-amber.vercel.app/)
Kanban-style job application tracker with contacts and interview rounds per job. FastAPI + PostgreSQL backend with Alembic migrations, JWT access and refresh tokens, bcrypt password hashing, and per-IP rate limiting on login and signup. React frontend with drag-and-drop, deployed on Vercel and Railway.
`FastAPI` `PostgreSQL` `SQLAlchemy` `React` `Tailwind`

**🌾 AguaCrop** · 🏆 1st Place, K-State TAPS Hackathon
Irrigation planner that combines three K-State field datasets with 7-day weather forecasts to compute each plot's optimal weekly irrigation, with a React + Chart.js dashboard and emailed PDF plans. Built by a team of 3 in 48 hours.
`Python` `Flask` `React` `Chart.js`

---

### 🛠️ Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**AI / ML**
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

**Backend & Data**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![.NET](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)

**Frontend**
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

**Security & Tools**
![Suricata](https://img.shields.io/badge/Suricata-EF7F1A?style=for-the-badge)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
