# AI Solution Engineering Portfolio — Karthik Karka

**AI Solution Engineer & AI Automation Engineer**

Welcome to my central **AI Solution Engineering Portfolio**. This repository organizes every production web application, AI agent, n8n workflow automation, and automated proposal-engineering pipeline I have built—structured for technical recruiters, hiring managers, and beginner explorers alike.

> **Sample Data Note:** Client case studies, store/clinic records, and contact placeholders across these projects are **sample demonstration datasets** built to validate real-world workflows end to end.

---

## Portfolio Map at a Glance

### 1. AI Products & Full-Stack Web Applications
*Production web apps deployed on Vercel with mobile-first (`375px`) design and automated verification.*

| Project | What It Solves | Tech Stack | Verified Proof | Links |
| :--- | :--- | :--- | :--- | :--- |
| **FrontDesk AI** | Multilingual dental clinic AI receptionist with **server-side `/api/chat` proxy** (zero browser keys), post-LLM safety guardrails, multi-topic deterministic fallback, & real-time `/staff` triage portal | React 19, TypeScript, Vite, Tailwind, Vercel Serverless (`/api/chat`), `BroadcastChannel` | **30/30** audit checks, **23/23** E2E tests, **13/13** mentor checks, **0px** mobile scroll | [GitHub](https://github.com/karthikkarka/frontdesk-ai) · [Live App](https://frontdesk-ai-dental.vercel.app) |
| **Hisaab** | Offline-first *kirana* credit ledger (*khata*) with in-browser receipt OCR, 1-tap trilingual WhatsApp + UPI reminders, OS theme auto-detect, & PDF/Excel/CSV/TXT statements | React 18, TypeScript, Vite, Tailwind, Dexie.js, Tesseract.js, jsPDF, SheetJS | **15/15 (100%)** OCR at **921ms** avg, **100/100** evaluation score | [GitHub](https://github.com/karthikkarka/hisaab) · [Live App](https://hisaab-app-sand.vercel.app/?today=2026-11-15) |
| **Menu Photo Board** | Single-screen 4-stage pipeline (*No Photo → Photo Taken → Edited → Live*) with live deficit counter for Zomato/Swiggy/Instagram | Next.js 15, React 19, TypeScript, Tailwind, Supabase (PostgreSQL) | Production Next.js build & live Supabase CRUD | [GitHub](https://github.com/karthikkarka/menu-photo-board) · [Live App](https://menu-photo-board.vercel.app) |
| **PlateAndPost** | Restaurant food-photography & content service platform showcasing before/after lifts and agency workflow | React 19, Vite, TypeScript, Tailwind CSS v4, Motion | Live responsive Vercel deployment | [GitHub](https://github.com/karthikkarka/PlateAndPost) · [Live App](https://plate-and-post.vercel.app) |

---

### 2. AI Agents & Scheduled Automations
*Autonomous scripts that monitor, reason, summarize, and deliver intelligence without manual intervention.*

| Project | What It Does | Tech Stack | Links |
| :--- | :--- | :--- | :--- |
| **Daily Newsletter Automation** | Python automation pipeline that gathers daily AI updates, verifies live HTTP citations & deep links (`validate_citations.py` + `verify_urls.py`), sends HTML issues via Gmail SMTP, tracks `sent_history.json`, and monitors IMAP unsubscribes | Python, Gmail SMTP/IMAP, HTTP Link Verification, AI Research | [GitHub](https://github.com/karthikkarka/daily-newsletter-automation) |
| **Cafe News Digest Agent** | Scheduled daily (8:00 AM IST) zero-dependency Node.js agent that ingests Google News RSS, summarizes 5 unique stories via Gemini into *"What happened"* + *"What it means"*, renders HTML, and emails via Composio Gmail API | Node.js (built-ins), Google News RSS, Gemini `3.5 Flash Lite`, Composio API, Windows Task Scheduler | [GitHub](https://github.com/karthikkarka/cafe-news-digest-agent) |

---

### 3. n8n AI Chatbots
*Conversational AI front-desk agents built with n8n LangChain nodes.*

| Chatbot | What It Does | Stack & Integrations | Repo Link |
| :--- | :--- | :--- | :--- |
| **CafeClicks AI Front-Desk Chatbot** | Hosted public chat answering cafe owner questions from a 20-FAQ knowledge base with lead-capture fallback | n8n LangChain AI Agent, Gemini `2.5 Flash`, `memoryBufferWindow` (5-message window), `lastNode` | [View Chatbot](https://github.com/karthikkarka/n8n-cafe-automations/tree/main/chatbots) |

---

### 4. n8n Workflow Automations
*Structured business-process pipelines exported as reusable, sanitized n8n workflows.*

| Automation | What It Does | Stack & Integrations | Repo Link |
| :--- | :--- | :--- | :--- |
| **New Dish Photo Check** | 13-node form validation → conditional routing → Google Sheets photoshoot queue | n8n Form Trigger, `If` Branching, Google Sheets OAuth2 | [View Pipeline](https://github.com/karthikkarka/n8n-cafe-automations/tree/main/photo-intake-pipeline) |
| **Form-to-Email Notification** | Automated form submission alerts via Gmail | n8n Form Trigger, Gmail OAuth2 | [View Pipeline](https://github.com/karthikkarka/n8n-cafe-automations/tree/main/notifications) |
| **Agency Urgent Gmail → Google Sheets** | 7-node poller (`subject:urgent`, unread, every 5 min), retry 3×, mark-as-read dedup & Error Trigger Gmail alerts | n8n Gmail Trigger, Google Sheets OAuth2, Error Trigger | [GitHub](https://github.com/karthikkarka/gmail-urgent-to-sheets) |
| **Gadget & More Support RAG Drafts** | 21-node vector store RAG agent that filters automated emails, checks similarity scores, drafts grounded replies (or fallback research drafts), and labels handled threads | n8n Simple Vector Store, Gemini Embeddings & Chat, Gmail OAuth2, Error Trigger | [GitHub](https://github.com/karthikkarka/gadget-more-support-rag-drafts) |

---

### 5. Automated Client Solutions & Proposal Engineering
*Sales engineering & automated HTML-to-PDF presentation tooling.*

| Project | What It Solves & Offers | Tech Stack | Links |
| :--- | :--- | :--- | :--- |
| **PlateAndPost Solution Proposals** | Translates restaurant discovery bottlenecks into quantified 16-slide Apple Bento strategy decks, 8-slide offer decks, and A4 one-pagers—rendered deterministically at `1920×1080` with automated slide QA | Puppeteer, `pdf-lib`, HTML/CSS Grid, `@fontsource/inter`, SVG | [GitHub](https://github.com/karthikkarka/plateandpost-solution-proposals) |

---

## Core Engineering Capabilities Demonstrated

* **AI Systems & Safety:** LLM grounding, zero-key deterministic fallbacks, prompt-injection defense, medical/commercial guardrails, multilingual NLP (English, Hindi, Telugu).
* **Full-Stack Web Engineering:** React 18/19, Next.js 15, TypeScript, Tailwind CSS, Supabase (PostgreSQL), IndexedDB (Dexie.js), real-time cross-tab sync (`BroadcastChannel`).
* **Automation & Document Pipelines:** n8n Cloud (LangChain agents, Google Sheets/Gmail), Composio API, RSS ingestion, client-side Tesseract.js OCR + Canvas preprocessing, Puppeteer + `pdf-lib` + `jsPDF` + SheetJS (`xlsx`).
* **Verification Discipline:** Automated Puppeteer E2E suites, `375px` mobile zero-overflow checks, and WCAG AA/AAA contrast verification.

---

## License

MIT License — Copyright (c) 2026 Karthik Karka. See [LICENSE](./LICENSE).
