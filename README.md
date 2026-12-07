# 🚀 LaunchUp Enhanced

![LaunchUp Enhanced Banner](https://capsule-render.vercel.app/api?type=waving&color=0:0B0F17,100:38BDF8&height=300&section=header&text=LaunchUp%20Enhanced&fontSize=62&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI%20Startup-Readiness%20Evaluation%20%C2%B7%20Grounded%2C%20Calibrated%2C%20Multimodal&descAlignY=53&descSize=19)

<div align="center">

[![SvelteKit](https://img.shields.io/badge/SvelteKit-2-FF3E00.svg?logo=svelte&logoColor=white)](https://kit.svelte.dev/)
[![NestJS](https://img.shields.io/badge/NestJS-11-E0234E.svg?logo=nestjs&logoColor=white)](https://nestjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1.svg?logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![Gemini](https://img.shields.io/badge/Gemini-RAG_+_Vision-8E75B2.svg?logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Capstone](https://img.shields.io/badge/CIT--U-IT332_Team_07-38BDF8.svg)](#-academic-context)

**[Live Demo](https://launchup-enhanced.vercel.app) • [Architecture](docs/ARCHITECTURE.md) • [Report Bug](https://github.com/l9rins/launchup/issues)**

</div>

---

## 🚀 Overview

**LaunchUp Enhanced** evaluates early-stage startups across six readiness dimensions and generates Recommended Next Actions (RNA) and Steps (RNS) with Google Gemini. It rebuilds the original LaunchUp platform's four weakest paths:

| Problem in the original | What LaunchUp Enhanced does |
|---|---|
| AI recommendations could hallucinate | **RAG grounding** in a provenance-tagged readiness corpus, plus output validation |
| Scores were inflated by leniency bias | **Adversarial prompting** and **score normalization**, with leniency flags a manager must acknowledge |
| Scores were too similar to prioritize | **Tiered classification**, sector-aware weighted scoring and **gap analysis** |
| Only typed PDFs were accepted | **OCR intake** for handwritten, photographed and scanned documents |

> "The AI drafts, the mentor decides."

Every AI call is recorded with the exact pipeline configuration that produced it, so any result can be traced to a baseline or enhanced arm.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📊 **Six Readiness Dimensions** | Technology, Market, Regulatory, Acceptance, Organizational and Investment (TRL → IRL) |
| 🧠 **Grounded AI** | RAG over 54 readiness-rubric rows and 10 business-framework rows, plus pgvector peer retrieval |
| ⚖️ **Bias Correction** | Adversarial pre-analysis surfaces unmet criteria first; scores are normalized against a baseline |
| 🏷️ **Tiers & Gap Analysis** | Numerical tier thresholds, weighted composites and dimension-specific priorities |
| 📄 **Multimodal Intake** | Typed PDFs, photographed handwriting and scans; OCR output is treated like typed input |
| 🧭 **Full Workflow** | Application wizard, qualification pipeline, mentor assignment, cohorts and analytics |
| 🧾 **Provenance** | `ai_generation_runs` stores config, timing and status for every generation |

---

## 🎓 Academic Context

| | |
|---|---|
| **Institution** | Cebu Institute of Technology – University, College of Computer Studies |
| **Course** | IT332 Capstone / Software Engineering Project, BS Information Technology |
| **Team** | `2526-sem2-it332-07` (Team 07), A.Y. 2025–2026, Second Semester |
| **Adviser** | Ms. Leah V. Barbaso |

**Team members:** Lance Lemmor B. Chan · John Anthony S. Besañez · Liezel A. Ybañez · Patrick James A. Cantero · Mark Lorenz L. Barangan

### 🙋 My Contributions (Mark Lorenz L. Barangan)

| Area | What I did |
|---|---|
| 🔒 **Access control** | Found and fixed an unauthenticated endpoint that exposed the system's internal map (source files, database tables, DB status). Added server-side `JwtGuard` + `AdminGuard`, and non-managers now get a `404` so the route isn't advertised. |
| 👁️ **OCR intake** | Moved image OCR to Gemini Vision (multimodal), added the OCR review UI with a Vision fallback, and improved field inference from partial proposals |
| 🏷️ **Readiness scoring** | Database-driven tier configurations and weighted readiness scoring |
| 🧠 **AI guardrails** | Anti-hallucination guardrails; fixes to the bias-audit review flow (field mapping, override action) |
| 🧯 **Safe errors** | AI quota failures now show a clear message instead of a raw provider JSON dump |
| 🎨 **Frontend** | Redesigned the interface: design system, motion, landing, auth and legal pages |

---

## 🚀 Quick Start

### Prerequisites
- Node.js 22.x
- pnpm 10.7.1
- PostgreSQL 15+ (Neon works)
- A Gemini API key

### Build & Run

```bash
# Clone the repository
git clone https://github.com/l9rins/launchup.git
cd launchup

# Backend: configure, install, run
cd backend
cp .env.example .env        # fill in DB_*, JWT_SECRET, GEMINI_API_KEY
pnpm install && pnpm dev

# Frontend (new terminal)
cd frontend
cp .env.example .env        # JWT_SECRET must match the backend; PUBLIC_API_URL=http://localhost:3000
pnpm install && pnpm dev

# Seed the RAG corpus once, after the backend's first boot (idempotent)
cd backend && node seed-rag-corpus.js
```

The backend syncs the schema and seeds demo data on boot. Demo accounts for **local development** are defined in `backend/src/main.ts`.

---

## 👥 Roles

| Role | Signs in at | Can do |
|---|---|---|
| **Startup (founder)** | `/login` | Apply through the wizard, upload proposals, work the readiness workspace |
| **Mentor** | `/login` | Review assigned startups, generate RNA/RNS, revise and approve before founders see them |
| **Manager** | `/manager-login` | Qualify applications, acknowledge leniency flags, assign mentors, run the admin console |

---

## 🏗️ Architecture

```text
┌──────────────────────┐        ┌──────────────────────┐
│   SvelteKit (BFF)    │        │      NestJS API      │
│                      │        │                      │
│  hooks.server.ts     │        │  JwtGuard/AdminGuard │
│  verifies JWT via    │──────▶ │  feature modules     │
│  jose, no round-trip │  /api  │  (assessment,        │
│                      │  proxy │   readiness, rna,    │
│  +page.server.ts     │        │   rns, ocr, ai …)    │
│  actions call API    │        │                      │
└──────────────────────┘        └──────────┬───────────┘
                                           │
                        ┌──────────────────┼──────────────────┐
                        ▼                  ▼                  ▼
                 ┌────────────┐    ┌──────────────┐   ┌──────────────┐
                 │  Postgres  │    │  Gemini API  │   │  S3 storage  │
                 │ + pgvector │    │ gen + embed  │   │  (Supabase)  │
                 └────────────┘    └──────────────┘   └──────────────┘
```

### Key Components

| Component | Responsibility |
|-----------|----------------|
| `hooks.server.ts` | Verifies JWTs locally with `jose` before proxying to the API |
| `JwtGuard` / `AdminGuard` | Server-side authentication and Manager-role authorization |
| RAG pipeline | Rubric lookup + pgvector peer retrieval to ground every Gemini call |
| Adversarial summary | Forces unmet criteria and critical risks ahead of any positive framing |
| Score normalization | Adjusts AI scores against a distribution baseline |
| OCR module | Gemini Vision for photos and scans, Tesseract.js as fallback, `pdf-parse` for typed PDFs |
| `ai_generation_runs` | Per-generation provenance: config, timing, status |

Full reference: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · Features and limitations: [docs/FEATURE_MATRIX.md](docs/FEATURE_MATRIX.md)

---

## 🔒 Security

| Control | Where |
|---|---|
| Password hashing with **Argon2** | Backend auth |
| JWTs verified **twice**: in the SvelteKit BFF and by NestJS guards | `hooks.server.ts`, `JwtGuard` |
| Role checks enforced **server-side**, not just hidden in the UI | `AdminGuard` on manager-only routes |
| Manager-only routes return `404` to everyone else | Avoids advertising internal endpoints |
| Leniency-flagged approvals require a recorded acknowledgement | Activity log, tied to the manager's identity |
| Secrets live in environment variables, never in the repo | `.env.example` templates only |

---

## 🔧 Configuration

Every AI enhancement is a flag in `backend/.env`, so a baseline arm is a config change, not a code change:

| Flag | Turns off |
|------|-----------|
| `AI_RAG_CORPUS_ENABLED=false` | Grounding in the verified rubric corpus |
| `AI_ADVERSARIAL_SUMMARY_ENABLED=false` | Adversarial pre-analysis (restores the original prompt) |
| `AI_BIAS_REVIEW_ENABLED=false` | Leniency bias review |
| `AI_SCORE_NORMALIZATION_ENABLED=false` | Score normalization |

---

## 🎓 Learning Highlights

This project demonstrates:

- **Grounded generation**: RAG with provenance-tagged sources, so AI output can be traced and checked
- **Bias-aware evaluation**: adversarial prompting and normalization against measured leniency
- **Defense in depth for auth**: JWT verification at the edge *and* in the API, with server-side role guards
- **Experiment-ready design**: feature flags plus per-run provenance for baseline-vs-enhanced comparison
- **Multimodal intake**: OCR paths that feed the same pipeline as typed documents

---

<div align="center">

**Built with SvelteKit · NestJS · PostgreSQL + pgvector · Gemini**

**IT332 Capstone · Team 07 · Cebu Institute of Technology – University**

Fork maintained by [l9rins](https://github.com/l9rins)

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:0B0F17,100:38BDF8&height=120&section=footer)

</div>
