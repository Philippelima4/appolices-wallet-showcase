# Architecture & Flows

This document describes the high-level system architecture and the core product flows of Apólices Wallet.

---

## System Architecture

```
┌──────────────────────────────┐   ┌──────────────────────────────┐
│   Client Wallet              │   │   Backoffice (gestor)        │
│   React 19 · MUI 7           │   │   React 19 · MUI 7           │
│   Web + Capacitor iOS/Android│   │   Role-gated management app  │
│   wallet.appolices.pt        │   │                              │
└──────────────┬───────────────┘   └──────────────┬───────────────┘
               │                                  │
               └─────────────┬────────────────────┘
                             │ REST API · role-scoped
┌────────────────────────────▼────────────────────────────────────┐
│              Backend — Strapi v5 (Node.js) · Render             │
│                                                                 │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────┐ │
│  │ Email        │ │ Document     │ │ Policy       │ │ 360°    │ │
│  │ Scanner      │ │ extraction   │ │ Assistant    │ │ plan    │ │
│  │ IMAP batched │ │ GPT-4o       │ │ GPT-4o-mini  │ │ GPT-4o  │ │
│  └──────────────┘ └──────────────┘ └──────────────┘ └─────────┘ │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────┐ │
│  │ Robot queue  │ │ PDF          │ │ Push         │ │ Pricing │ │
│  │ dispatch +   │ │ generator    │ │ FCM · APNs   │ │ tables  │ │
│  │ results      │ │ pdf-lib      │ │              │ │         │ │
│  └──────┬───────┘ └──────────────┘ └──────────────┘ └─────────┘ │
└─────────┼───────────────────┬─────────────────┬─────────────────┘
          │ workflow_dispatch │                 │
┌─────────▼─────────────────┐ │                 │
│ GitHub Actions robots     │ │                 │
│ Playwright · schedules    │ │                 │
│ Portal sync · onboarding  │ │                 │
│ Quote robots + AI mechanic│ │                 │
│ Collections · market data │ │                 │
└───────────────────────────┘ │                 │
          ┌───────────────────┘                 │
┌─────────▼──────┐  ┌───────────────────┐  ┌────▼─────────────┐
│ Neon           │  │ Cloudinary        │  │ Resend           │
│ PostgreSQL     │  │ Private files     │  │ Transactional    │
│ Policies, logs │  │ PDFs, documents   │  │ email            │
└────────────────┘  └───────────────────┘  └──────────────────┘
┌────────────────────────┐   ┌────────────────────────────────┐
│ OpenAI GPT-4o /        │   │ Gmail / Outlook OAuth2         │
│ GPT-4o-mini            │   │ IMAP mailbox scanning          │
└────────────────────────┘   └────────────────────────────────┘
```

| Layer | Technology |
|---|---|
| Client Wallet | React 19, Vite (rolldown), Material UI 7, i18next |
| Mobile | PWA + Capacitor 8 (native iOS and Android) |
| Backoffice | React 19, Material UI 7 (separate app, role-gated) |
| Backend | Strapi v5 (Node.js), custom controllers, services, policies & lifecycles |
| Database | PostgreSQL via Neon (serverless) |
| File Storage | Cloudinary (private files, signed links) |
| Email | Resend |
| Push | Firebase Cloud Messaging (Android), APNs (iOS) |
| AI | OpenAI GPT-4o and GPT-4o-mini |
| Inbox | Gmail OAuth2, Outlook OAuth2, IMAP (`imap-simple`, `mailparser`) |
| Robots | Playwright on GitHub Actions |
| PDF | pdf-lib (server), jsPDF (client), react-signature-canvas |
| Deployment | Vercel (frontends), Render (backend), Neon (DB), GitHub Actions (robots) |

**Why the robots run on GitHub Actions:** headless browsers ran out of memory on the API server. Each robot now runs in its own job, in the official Playwright image, and reports back to the API. Quote robots share one queue, so the insurer portal never sees parallel logins.

---

## Flow 1 — AI-Powered Policy Import

Policies are detected and imported automatically from the client's inbox, with a human-review step before any data is persisted.

```
Client connects Gmail or Outlook
           │  OAuth2 consent · client picks which mailbox to scan
           ▼
Backend scans mailbox via IMAP
           │  Batched · background · insurance keyword filter
           ▼
Cost filters before the AI
           │  Newsletters skipped · PDFs without insurance terms skipped
           │  Images sent at lower resolution
           ▼
GPT-4o Vision analyses each document
           │  Policies, receipts, green cards, PPR / unit-linked statements
           ▼
Policy-number normalisation + deduplication
           │  Tax numbers and short codes rejected as policy numbers
           ▼
Match against policies already in the wallet
           │  Same policy → document attached + push to the client
           ▼
Pending confirmation queue
           │  Client or gestor reviews and corrects
           ▼
           ✓  Policy saved · email sent · audit entry logged
```

**Key design decisions:**
- The client chooses which mailbox is scanned, and scanning runs in the background so the UI is never blocked
- Cheap checks run before the model; long re-reads of a whole mailbox run locally, not on the server
- All extraction results enter a pending queue: no data is saved without explicit confirmation
- Policy numbers are normalised before matching, because the same policy is written differently across insurers, portals and PDFs

---

## Flow 2 — Insurer Portal Sync

The second source needs nothing from the client: robots log into the insurer portal and reconcile the broker's live portfolio against what's stored.

```
GitHub Actions schedules (Playwright)
   ├─ Every morning ........ new policies in the portfolio
   ├─ 5 times a month ...... full refresh: documents, conditions, last receipt
   ├─ Every day ............ receipts and returned payments → collections
   └─ On sign-up ........... search by tax number → build the new client's wallet
           │
           ▼
Reconciliation against stored policies
           │  Normalised policy-number matching
           ▼
        ┌──┴────────────────────────┐
        ▼                           ▼
New policy detected          Change / renewal detected
Created for known client     Written to update-pending queue
        └────────────┬──────────────┘
                     ▼
Gestor reviews in backoffice
           │  Approve · correct · reject
           ▼
           ✓  Portfolio and collections stay current without manual entry
```

**Key design decisions:**
- Portal scraping is strictly scoped per client: a single mis-scoped selector would leak one client's policies into another's wallet, so navigation and extraction are anchored to explicit, verified targets
- Detected changes never overwrite live data; they land in a pending queue for a human decision
- Every run has time limits: when time runs out, the robot sends what it already has instead of losing everything to a cancelled job
- A policy is never shown as expired unless the insurer confirms it; a late payment inside the grace period keeps it green, and a missing receipt only alerts the broker

---

## Flow 3 — Quote Robots and the AI Mechanic

Seven Playwright robots fill the insurer's simulators across six insurance lines: car, life, home, personal accident, workers' compensation (self-employed and employers) and business multi-risk.

```
Quote request (app, backoffice or 360° plan)
           │
           ▼
Backend dispatches a GitHub Actions job
           │  One queue for all robots · several lines = one package
           ▼
Robot fills the simulator
           │  Commercial rules applied: standard discount, current campaigns
           │
           ├── Stuck? ──► AI mechanic (GPT-4o, max 12 calls per run)
           │                 │  Looks at the page, tries to unblock this step
           │                 │  Hard limits in code (see below)
           │                 ▼
           │              Incident logged → backoffice "Robots" tab
           │
           ├── Portal needs data only the client knows?
           │                 │  Robot stops · push + question in the app
           │                 ▼
           │              Client answers → robot runs again
           ▼
Price read · official simulation PDF saved
           │
           ▼
           ✓  Result written to the client's quote · broker reviews
```

Health, pet and 21 fixed-price liability and accident products are priced inside the app from the published tariffs, with no robot.

**Key design decisions:**
- **Limits in code, not in the prompt**: the mechanic can never issue, submit, save or delete; never change client data, discounts, cover or consent; and never answer a risk question on its own. No model answer can get around them.
- **Every rescue is a bug report**: each intervention is stored with a screenshot and a suggested fix, grouped by problem, so the robot is fixed and the next run doesn't need the mechanic.
- **Measured speed**: ~2 minutes for one line, ~4–5 minutes for a multi-line package (median on GitHub Actions), against 15–20 minutes per line by hand.

---

## Flow 4 — 360° Coverage Plan

```
Client answers the 360° questionnaire
           │  Household, home, vehicles, income, savings, main worries
           ▼
AI proposes the plan (GPT-4o)
           │  Which covers, in what order, why
           │  No names, tax numbers, contacts, plates or health data sent
           ▼
Gestor reviews · edits the "why" text
           │
           ▼
Email to the client: PDF of the plan (no prices) + private link
           │  Link valid 30 days · only its hash is stored
           ▼
Client fills in the missing details on the link
           │
           ▼
Robots quote every line · health from the tariff table
           │
           ▼
Aggregated proposal (PDF)
           │  Total to pay · what you receive per situation, never added
           ├── Everything quoted cleanly → published to the wallet + email + push
           └── Something missing → gestor completes and publishes
```

**Key design decisions:**
- The AI suggests; the broker decides. AI choices never overwrite what the broker has ticked, and rules take over when the AI's numbers don't match the profile
- The proposal is only shown when every line is quoted, so the client never sees half a plan
- The broker can change the plan and re-run the robots even after it has been published

---

## Flow 5 — AI Policy Assistant

```
Client asks a question inside a policy
           │
           ▼
Prompt built in a legal order
           │  Contract wording first (shared prompt cache per product)
           │  A. The client's policy: covers, sums insured, excesses
           │  B. The product's general and special conditions, in full
           ▼
GPT-4o-mini answers
           │  Amounts only from A · contract text cites its article or clause
           │  A cover not in A is not contracted
           ▼
Question and answer stored (history, daily limit, audit)
           │
           ▼
           ✓  Commercial questions → handed to the licensed broker
```

**Key design decisions:**
- **No embeddings or chunking**: the largest real contract is ~72k tokens and fits in context; retrieval would add complexity for a problem the product doesn't have yet
- **Particular conditions prevail** over general ones, and the prompt says so explicitly, because otherwise the model describes covers the client never bought
- **Advisory, not binding**, within IDD / DL 144/2006 advice-duty boundaries; every conversation is kept, because what was said about an insurance contract must be traceable later

---

## Flow 6 — Mediation Transfer and Signed Requests

When a client transfers a policy to the broker, the platform generates and delivers the legally required documentation.

```
Client selects policy to transfer
           │  In-app · on-screen signature capture
           ▼
Backend generates PDF transfer letter
           │  References: DL 72/2008, DL 109-D/2021, ASF Circular 3/2016
           ▼
PDF stored on Cloudinary (private)
           │  Linked to the policy record
           ▼
        ┌──┴──────────────────────┐
        ▼                         ▼
Email to client             Email to insurer
PDF + transfer notice       Official mediation request
        └──────────┬──────────────┘
                   ▼
           ✓  Mediation complete · full history preserved
```

Change requests (bank account, address) follow the same pattern, signed with a one-time code sent to the client's email; the generated PDF carries a hash of its content.

**Key design decisions:**
- All generated PDFs explicitly reference the applicable Portuguese insurance law articles
- Emails go to the client and the insurer in a single operation
- The full history is preserved as an audit trail on the policy record

---

## Cross-cutting concerns

- **Data isolation**: every query is scoped to the authenticated user at the API layer; role separation between client and `gestor` is enforced by Strapi policies, not by the UI. Files are private and opened only through links signed by the server.
- **Audit trail**: automated operations write to a processing log, robots write incidents, and assistant conversations are stored, so any record can be traced back to its source and moment.
- **Human in the loop**: AI-extracted data never reaches the database without confirmation, AI never publishes advice on its own, and changes detected on the portal wait for the broker. Data read from the insurer's own records creates new policies directly.
- **Account deletion**: the client requests it in the app; the broker carries it out, and every content type linked to the user is included.

---

*For questions about this architecture, reach out via [LinkedIn](https://linkedin.com/in/philippe-limaa).*
