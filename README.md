**→ [Automations portfolio](./AUTOMATIONS.md)**

# 🛡️ Apólices Wallet

> **A smart insurance policy management PWA for Portuguese insurance brokers and their clients.**

[![Live App](https://img.shields.io/badge/Live%20App-wallet.appolices.pt-blue?style=for-the-badge&logo=vercel)](https://wallet.appolices.pt)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)](https://reactjs.org)
[![Strapi](https://img.shields.io/badge/Strapi-v5-4945FF?style=for-the-badge&logo=strapi)](https://strapi.io)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-336791?style=for-the-badge&logo=postgresql)](https://neon.tech)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai)](https://openai.com)

---

## 📌 Overview

**Apólices Wallet** is a full-stack platform that centralises insurance policy management for Portuguese insurance brokers and their clients.

Insurance data in Portugal lives scattered across email attachments, insurer portals, paper renewals and manual broker follow-up. The product turns that mess into a single, auditable, mobile-first wallet — using AI to do the reading, and always keeping a human in the loop before anything is persisted.

Built and operated solo, combining real brokerage practice (ASF registration nº 322575544) with a production SaaS platform.

**Three surfaces, one system:**

| Surface | Who it's for | What it does |
|---|---|---|
| **Wallet (PWA)** | End clients | View, import and manage their own policies |
| **Backoffice** | Broker / gestor | Client & portfolio management, pending review queue, operations |
| **Automation layer** | Nobody 🙂 | Runs in the background: inbox scanning, portal sync, OCR, notifications |

---

## ✨ Key Features

- 📧 **Email Scanner** — connects to Gmail and Outlook via OAuth, scans a user-selected mailbox over IMAP with batched processing to stay inside memory limits, and runs in the background so the user isn't blocked
- 🏢 **Insurer Portal Sync** — headless automation (Playwright) logs into insurer portals and pulls the broker's live portfolio, detecting new and renewed policies without anyone typing anything
- 🤖 **AI-Powered OCR** — extracts structured policy data from PDF attachments using OpenAI GPT-4o Vision (with GPT-4o-mini for lighter classification passes), always followed by a human-review confirmation step before saving
- 💬 **AI Policy Assistant** — *(in development)* conversational chat that reads the client's own policies and explains coverage, exclusions and limits in plain language, plus a guided questionnaire that delivers a personalised coverage advisory
- 📄 **Policy Management** — full lifecycle across categories (auto, health, home, life, …), including update requests, cancellations and claims
- 📑 **Legal PDF Generation** — auto-generates mediation transfer and cancellation letters compliant with Portuguese insurance law (DL 72/2008, DL 109-D/2021, ASF Circular 3/2016), with on-screen signature capture
- 🧮 **Quote Requests** — clients submit simulation requests; the broker responds with a proposal, tracked to completion
- 🧑‍💼 **Backoffice** — role-gated (`gestor`) management app for clients, portfolio, pending items and operational follow-up
- 🔐 **OAuth Authentication** — Gmail and Outlook OAuth2 flows for secure, scoped mailbox access
- 📱 **Cross-platform** — installable PWA plus native iOS and Android builds via Capacitor
- 🌙 **Dark / Light Theme** — full Material UI theming with user preference persistence
- ✉️ **Transactional Email** — import confirmations, transfer notifications and multi-recipient flows via Resend
- 🧾 **Audit Trail** — every automated operation is logged and traceable

---

## 💬 AI Policy Assistant — in development

The next milestone moves the product from *"your policies are organised"* to *"you actually understand your policies"*.

Most people cannot answer basic questions about their own insurance: what's covered, what the excess is, whether they're paying twice for the same risk, or what they're missing entirely. That's the gap the assistant closes.

**Two complementary modes:**

**1. Conversational reading**
Grounded chat over the client's own policy data — the assistant answers strictly from the documents already in the wallet, so it explains *your* coverage rather than insurance in general.

```
"Am I covered if I hit an animal on the motorway?"
"What's my excess on the house?"
"Which of my policies expires next?"
```

**2. Guided advisory questionnaire**
A structured Q&A about life situation — household, dependants, home, vehicles, income, risk appetite — that produces a coverage report: gaps, overlaps and prioritised recommendations, with a clear handoff to the human broker for anything that becomes a commercial conversation.

**Product principles for this feature:**

- **Grounded, not generative** — answers are anchored to the user's own documents; no invented clauses
- **Advisory, not binding** — output is guidance, with explicit escalation to a licensed human mediator
- **Traceable** — every answer points back to the policy and section it came from
- **Regulation-aware** — designed within IDD / DL 144/2006 advice-duty boundaries

**Status:** design and data-grounding layer in progress. The chat surface and questionnaire flow are the current build focus.

---

## 📸 Screenshots

<div align="center">
  <img src="./screenshots/1.png" width="180"/>
  <img src="./screenshots/2.png" width="180"/>
  <img src="./screenshots/3.png" width="180"/>
  <img src="./screenshots/4.png" width="180"/>
  <img src="./screenshots/5.png" width="180"/>
</div>

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, Vite (rolldown), Material UI 7 |
| **Backoffice** | React 19, Material UI 7 (separate app, role-gated) |
| **Backend** | Strapi v5 (Node.js), custom controllers, services, policies & lifecycles |
| **Database** | PostgreSQL via Neon (serverless) |
| **File Storage** | Cloudinary |
| **Email** | Resend (`strapi-provider-email-resend`) |
| **AI / OCR** | OpenAI GPT-4o + GPT-4o-mini Vision; Tesseract.js for client-side pre-processing |
| **Inbox** | Gmail OAuth2, Outlook OAuth2, IMAP (`imap-simple`, `mailparser`) |
| **Portal Automation** | Playwright (headless insurer portal sync) |
| **PDF** | jsPDF + jspdf-autotable, react-signature-canvas |
| **Deployment** | Vercel (frontend), Render (backend), Neon (DB) |
| **Mobile** | PWA (Web App Manifest + Service Worker) + Capacitor (iOS / Android) |

---

## 🔄 Policy Ingestion Pipeline

Two independent sources feed the same human-review queue:

```
┌─ Source A: user's inbox ──────────┐   ┌─ Source B: insurer portal ────────┐
│ Gmail / Outlook OAuth             │   │ Headless login (Playwright)       │
│ IMAP batch scan, selected mailbox │   │ Broker portfolio extraction       │
│ PDF attachments extracted         │   │ New + renewed policies detected   │
└───────────────┬───────────────────┘   └───────────────┬───────────────────┘
                │                                       │
                └──────────────┬────────────────────────┘
                               ▼
              Documents stored (Cloudinary)
                               │
                               ▼
              GPT-4o Vision → structured field extraction
                               │
                               ▼
              Policy-number normalisation + deduplication
                               │
                               ▼
              ⚠️  Pending-confirmation queue  ⚠️
                               │
                               ▼
              Human review & correction (client or gestor)
                               │
                               ▼
              Policy persisted → confirmation email (Resend)
                               │
                               ▼
              Audit entry written to Processing-Log
```

**The design decision that matters:** the AI never writes to the database. It writes to a queue. Extraction confidence in insurance documents is not high enough to skip review, and a wrong premium or expiry date has real consequences for a client. Automation buys speed; the human step buys trust.

> 📐 The full system architecture and all four product flows are documented in **[ARCHITECTURE.md](./ARCHITECTURE.md)**.

---

## 📋 Core Data Models

| Model | Purpose |
|---|---|
| **Apolice** | Insurance policy — insurer, type, premium, dates, documents |
| **Importar-Apolice** | Import request with OCR results and confirmation status |
| **Apolice-Update-Pending** | Detected changes awaiting approval (e.g. renewals from portal sync) |
| **Sinistro** | Claims linked to policies |
| **Simulacao** | Quote request → broker proposal → completion |
| **Cancelar-Apolice** | Cancellation requests and generated documentation |
| **Documento-Erro** | Failed/unreadable document handling and retry |
| **Mensagem** | Client ↔ broker messaging and contact requests |
| **Processing-Log** | Audit trail for every automated operation |

---

## ⚖️ Legal Compliance

All generated documents reference applicable Portuguese insurance regulation:

- **DL 72/2008** — Insurance Contract Law
- **DL 109-D/2021** — Insurance distribution reform
- **ASF Circular 3/2016** — Mediation transfer procedures
- **IDD / DL 144/2006** — Distribution and advice duties (frames the AI assistant's boundaries)
- **GDPR** — Consent flows for mailbox access and data processing; strict per-user data isolation enforced at the API layer

---

## 💼 Business Model

The app is **free for end users**. Revenue comes from **mediation commissions** when clients transfer policies to the broker through the platform. Growth of the product and growth of the brokerage are the same curve — which is what keeps the free tier honest.

The operator holds ASF registration **nº 322575544** as a licensed Portuguese insurance mediator.

---

## 🗺️ Roadmap

- 💬 **AI Policy Assistant** — grounded chat + advisory questionnaire *(in development)*
- 🏢 **More insurer portals** — extend automated sync beyond the first integration
- 🔔 **Proactive renewal & gap alerts** — turn stored data into timely nudges
- 📊 **Observability** — richer logging, data governance and operational dashboards
- 🔁 **Workflow automation** — configurable approval chains in the backoffice

---

## 📈 Go-to-Market: AI Content Automation

Beyond the product itself, user acquisition runs on an AI-assisted content pipeline I designed and built — a weekly editorial calendar in, persona-targeted copy and brand-consistent artwork out, with a **mandatory human review gate** before anything is published, because a licensed insurance mediator is legally accountable for every public statement.

It's documented as a product case study covering the personas, the architecture, and the trade-offs behind it — why autonomous publishing was rejected, why AI video generation was excluded on unit economics, and why the pipeline moved from daily to weekly batches.

**→ [Read the case study: AI Content Marketing Automation](./CONTENT-AUTOMATION.md)**

---

## 🎓 Academic Context

This project is also the subject of a final degree project (*Trabalho Final de Licenciatura*) at **ISCAP — Instituto Superior de Contabilidade e Administração do Porto**, covering insurtech, PWA adoption, GDPR compliance and insurance regulation (IDD / DL 144/2006).

---

## 🌐 Live

| Environment | URL |
|---|---|
| Production PWA | [wallet.appolices.pt](https://wallet.appolices.pt) |

---

## 👨‍💻 Author

**Philippe Lima António**

Product-minded builder working at the intersection of insurance, automation and applied AI — from problem definition and flow design through to shipping and operating the platform.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/philippe-limaa)
