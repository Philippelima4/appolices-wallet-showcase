**→ [Automations portfolio](./AUTOMATIONS.md)**

# 🛡️ Apólices Wallet

> **A smart insurance policy management app for Portuguese insurance brokers and their clients.**

[![Live App](https://img.shields.io/badge/Live%20App-wallet.appolices.pt-blue?style=for-the-badge&logo=vercel)](https://wallet.appolices.pt)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)](https://reactjs.org)
[![Strapi](https://img.shields.io/badge/Strapi-v5-4945FF?style=for-the-badge&logo=strapi)](https://strapi.io)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-336791?style=for-the-badge&logo=postgresql)](https://neon.tech)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai)](https://openai.com)
[![Playwright](https://img.shields.io/badge/Playwright-robots-2EAD33?style=for-the-badge&logo=playwright)](https://playwright.dev)

---

## 📌 Overview

**Apólices Wallet** is a full-stack platform that centralises insurance policy management for Portuguese insurance brokers and their clients.

Insurance data in Portugal lives scattered across email attachments, insurer portals, paper renewals and manual broker follow-up. The product turns that mess into a single, auditable, mobile-first wallet. AI does the reading, robots do the portal work, and a human stays in the loop wherever a wrong answer would be costly.

Built and operated solo, combining real brokerage practice (ASF registration nº 322575544) with a production platform: web app, native iOS and Android apps, and a backoffice.

**Three surfaces, one system:**

| Surface | Who it's for | What it does |
|---|---|---|
| **Wallet** (web + iOS + Android) | End clients | See and manage their policies, ask about their cover, get quotes, subscribe |
| **Backoffice** | Broker / gestor | Clients and portfolio, review queues, quotes, collections, campaigns, robot health |
| **Automation layer** | Nobody 🙂 | Inbox scanning, portal sync, quote robots, market data, notifications |

---

## ✨ Key Features

**For clients**
- 📧 **Email Scanner**: connects Gmail and Outlook via OAuth, scans a chosen mailbox in the background and turns policy documents into structured records. Every record waits for confirmation before it is saved.
- 💬 **AI Policy Assistant**: a chat inside each policy that answers from the client's own policy and the product's full contract wording, citing the article it came from.
- 🧮 **Instant quotes**: simulators for car, life, home, personal accident, workers' compensation, business multi-risk, health and pets. Robots fill the insurer's simulator; fixed-price products are priced inside the app.
- 🧭 **360° coverage plan**: a questionnaire about the client's life; AI proposes the covers that make sense, robots quote them, and the client gets one aggregated proposal.
- ✍️ **Subscribe from the app**: a "Subscribe" button on campaigns, quotes and the 360° plan opens a conversation with the broker and lists the documents to send.
- 📈 **Investments**: PPR and unit-linked products valued daily (units × latest quotation).
- 📑 **Legal documents**: mediation transfer and cancellation letters compliant with Portuguese insurance law, signed on screen. Change requests (bank account, address) are signed with a one-time code sent by email, and the PDF carries a hash.
- 🔔 **Push notifications**: new documents, quotes ready, renewals, campaigns and questions from the robots.
- 📱 **Cross-platform**: installable PWA plus native iOS and Android apps (Capacitor), in Portuguese, English, Spanish and French, with a light and dark theme.

**For the broker (backoffice)**
- 🏢 **Insurer portal sync**: new policies every morning, a full portfolio refresh five times a month, and new clients' wallets built from their tax number.
- 💶 **Collections**: the portal's receipt list read every day, with the reason for each returned payment.
- 🤖 **Robot health**: every time the AI mechanic had to rescue a robot, grouped by problem, so the robot gets fixed.
- 📣 **Campaigns**: campaign cards in the app, push campaigns with failure reasons per client, bulk import.
- 📋 **Pending items**: one list with everything still to do across all clients.
- ✉️ **Editable emails**: email texts live in the database and can be edited and previewed without a deploy.
- 🧾 **Audit trail**: every automated operation is logged and traceable.

---

## 💬 AI Policy Assistant

The product moved from *"your policies are organised"* to *"you actually understand your policies"*.

The particular conditions say *"Glass breakage: €1,500, €60 excess"*. What counts as glass, and when the insurer won't pay, is in a 120-page contract written for lawyers. The assistant reads both for the client.

```
"Am I covered if I hit an animal on the motorway?"
"What's my excess on the house?"
"Is a burst pipe covered, or only the water damage?"
```

**How it is built:**

- **Two blocks in the prompt, in a legal order**: (A) the client's policy: covers, sums insured, excesses; (B) the product's general and special conditions, in full. Particular conditions prevail over general ones, and **a cover not listed in block A is not contracted**, however well block B describes it. Without that rule, the model reads three pages on travel assistance and tells the client they have it.
- **No embeddings, no chunking**: the largest real contract is ~72k tokens and fits in the context window. A vector database would have been complexity for a problem the product doesn't have yet.
- **One contract library**: each insurer's wording is stored and read once, and the contract goes first in the request, so prompt caching is shared by every policy of that product.
- **Grounded and traceable**: amounts only come from the client's policy; anything taken from the contract names the article or clause.
- **Advisory, not binding**: commercial questions are handed to the licensed broker, within IDD / DL 144/2006 advice-duty boundaries.

---

## 🧭 360° Coverage Plan

The guided questionnaire is now a working sales flow:

1. The client answers questions about household, home, vehicles, income, savings and what worries them most.
2. **AI proposes the plan**: which covers make sense, in what order and why. It never sees names, tax numbers, contacts, plates or health conditions, and never overrides what the broker has chosen.
3. The broker reviews it and sends an email with a PDF of the plan and a private link.
4. The client fills in the missing details on the link; **the robots quote every line**.
5. One proposal: the total to pay, and what the client receives in each situation (death, disability, home damage), never added together. If everything was quoted cleanly, it is published to the wallet automatically.

---

## 📸 Screenshots

<div align="center">
  <img src="./screenshots/1.png" width="180" alt="Wallet: the client's policies, with renewals flagged"/>
  <img src="./screenshots/2.png" width="180" alt="Policy detail with the assistant button"/>
  <img src="./screenshots/3.png" width="180" alt="AI Policy Assistant answering from the client's own policy"/>
  <img src="./screenshots/4.png" width="180" alt="Quote simulators by insurance line and the 360° profile"/>
  <img src="./screenshots/5.png" width="180" alt="360° plan: one aggregated proposal"/>
</div>

<p align="center"><sub>Wallet · Policy · AI assistant · Quotes · 360° proposal. Demo account with fictitious data.</sub></p>

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, Vite (rolldown), Material UI 7, i18next (PT · EN · ES · FR) |
| **Mobile** | PWA + Capacitor 8 (native iOS and Android apps) |
| **Backoffice** | React 19, Material UI 7 (separate app, role-gated) |
| **Backend** | Strapi v5 (Node.js), custom controllers, services, policies & lifecycles |
| **Database** | PostgreSQL via Neon (serverless) |
| **File Storage** | Cloudinary (private files, signed links) |
| **Email** | Resend |
| **Push** | Firebase Cloud Messaging (Android) and APNs (iOS) |
| **AI** | OpenAI GPT-4o (document reading, 360° plan, robot mechanic) and GPT-4o-mini (policy assistant) |
| **Inbox** | Gmail OAuth2, Outlook OAuth2, IMAP (`imap-simple`, `mailparser`) |
| **Robots** | Playwright on GitHub Actions (portal sync, quote robots, collections, market data) |
| **PDF** | pdf-lib (server), jsPDF (client), react-signature-canvas |
| **Deployment** | Vercel (frontends), Render (backend), Neon (DB), GitHub Actions (robots) |

---

## 🔄 Policy Ingestion Pipeline

Two independent sources feed the wallet:

```
┌─ Source A: client's inbox ────────┐   ┌─ Source B: insurer portal ────────┐
│ Gmail / Outlook OAuth             │   │ Playwright robots (GitHub Actions)│
│ IMAP batch scan, selected mailbox │   │ New policies daily, full sync 5×/m│
│ Cost filters before the AI        │   │ New client → search by tax number │
└───────────────┬───────────────────┘   └───────────────┬───────────────────┘
                │                                       │
                ▼                                       ▼
   GPT-4o Vision → structured fields        Insurer's own record
   Match against policies in the wallet     New policy → created
                │                           Change / renewal → pending queue
                ▼                                       │
   ⚠️  Pending-confirmation queue  ⚠️                    │
   Client or gestor confirms                            │
                └──────────────┬────────────────────────┘
                               ▼
              Policy in the wallet → email + push
                               │
                               ▼
              Audit entry written to Processing-Log
```

**The design decision that matters:** the AI never writes to the database. It writes to a queue. Extraction confidence in insurance documents is not high enough to skip review, and a wrong premium or expiry date has real consequences for a client. Automation buys speed; the human step buys trust.

> 📐 The full system architecture and the product flows are documented in **[ARCHITECTURE.md](./ARCHITECTURE.md)**.

---

## 📋 Core Data Models

| Model | Purpose |
|---|---|
| **Apolice** | Insurance policy: insurer, type, premium, dates, cover, documents |
| **Importar-Apolice** | Import request with extraction results and confirmation status |
| **Apolice-Update-Pending** | Detected changes awaiting approval (e.g. renewals from portal sync) |
| **Simulacao** | Quote request → robot or broker quote → proposal; also holds the 360° plan |
| **Perfil-360** | The client's answers to the 360° questionnaire |
| **Pedido-Subscricao** | Subscription request with its conversation and documents |
| **Cobranca** | Unpaid or returned receipts read from the insurer portal |
| **Robo-Incidente** | Every rescue or stop of a robot, with screenshot and suggested fix |
| **Condicao-Geral** | Library of contract wordings used by the assistant |
| **Produto-Investimento / Fundo-Cotado** | PPR and unit-linked holdings and daily quotations |
| **Oferta / Notificacao** | Campaign cards and push notifications |
| **Sinistro** | Claims linked to policies |
| **Cancelar-Apolice** | Cancellation requests and generated documentation |
| **Mensagem** | Client ↔ broker messaging and contact requests |
| **Conversa-Apolice** | Every question to the assistant and its answer: history, daily limit and audit |
| **Processing-Log** | Audit trail for every automated operation |

---

## ⚖️ Legal Compliance

All generated documents reference applicable Portuguese insurance regulation:

- **DL 72/2008**: Insurance Contract Law
- **DL 109-D/2021**: Insurance distribution reform
- **ASF Circular 3/2016**: Mediation transfer procedures
- **IDD / DL 144/2006**: Distribution and advice duties (frames the AI assistant's and the 360° plan's boundaries)
- **GDPR**: consent flows for mailbox access and data processing; strict per-user data isolation enforced at the API layer; account deletion requested in the app and carried out by the broker

---

## 💼 Business Model

The app is **free for end users**. Revenue comes from **mediation commissions** when clients transfer policies to the broker or subscribe through the platform. Growth of the product and growth of the brokerage are the same curve, which is what keeps the free tier honest.

The operator holds ASF registration **nº 322575544** as a licensed Portuguese insurance mediator.

---

## 🗺️ Roadmap

- 🏢 **More insurers**: extend portal sync and quote robots beyond the first integration
- 🤖 **Fewer robot rescues**: use the incident report to fix each robot until it runs without the AI mechanic
- 🔔 **Proactive renewal & gap alerts**: turn stored data and the 360° profile into timely nudges
- 📊 **Observability**: richer operational dashboards on top of the processing log

---

## 📈 Go-to-Market: AI Content Automation

Beyond the product itself, user acquisition runs on an AI-assisted content pipeline I designed and built: a weekly editorial calendar in, persona-targeted copy and brand-consistent artwork out, with a **mandatory human review gate** before anything is published, because a licensed insurance mediator is legally accountable for every public statement.

It's documented as a product case study covering the personas, the architecture, and the trade-offs behind it: why autonomous publishing was rejected, why AI video generation was excluded on unit economics, and why the pipeline moved from daily to weekly batches.

**→ [Read the case study: AI Content Marketing Automation](./CONTENT-AUTOMATION.md)**

---

## 🎓 Academic Context

This project is also the subject of a final degree project (*Trabalho Final de Licenciatura*) at **ISCAP — Instituto Superior de Contabilidade e Administração do Porto**, covering insurtech, PWA adoption, GDPR compliance and insurance regulation (IDD / DL 144/2006).

---

## 🌐 Live

| Environment | URL |
|---|---|
| Production web app | [wallet.appolices.pt](https://wallet.appolices.pt) |

---

## 👨‍💻 Author

**Philippe Lima António**

Product-minded builder working at the intersection of insurance, automation and applied AI, from problem definition and flow design through to shipping and operating the platform.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/philippe-limaa)
