# Architecture & Flows

This document describes the high-level system architecture and the core product flows of Apólices Wallet.

---

## System Architecture

```
┌──────────────────────────────┐   ┌──────────────────────────────┐
│   Client Wallet (PWA)        │   │   Backoffice (gestor)        │
│   React 19 · MUI 7           │   │   React 19 · MUI 7           │
│   Capacitor iOS / Android    │   │   Role-gated management app  │
│   wallet.appolices.pt        │   │                              │
└──────────────┬───────────────┘   └──────────────┬───────────────┘
               │                                  │
               └─────────────┬────────────────────┘
                             │ REST API · role-scoped
┌────────────────────────────▼────────────────────────────────────┐
│              Backend — Strapi v5 (Node.js) · Render             │
│                                                                 │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────┐ ┌────────────┐ │
│  │ Email        │ │ Insurer      │ │ OCR      │ │ PDF        │ │
│  │ Scanner      │ │ Portal Sync  │ │ Pipeline │ │ Generator  │ │
│  │ IMAP batched │ │ Playwright   │ │ GPT-4o   │ │ jsPDF      │ │
│  └──────────────┘ └──────────────┘ └──────────┘ └────────────┘ │
│                                                                 │
│  ┌────────────────────────────────────────────────────────────┐│
│  │ AI Policy Assistant — chat + advisory  (in development)    ││
│  └────────────────────────────────────────────────────────────┘│
└────────┬───────────────────────┬──────────────────┬────────────┘
         │                       │                  │
┌────────▼───────┐  ┌────────────▼──────┐  ┌───────▼──────────┐
│ Neon           │  │ Cloudinary        │  │ Resend           │
│ PostgreSQL     │  │ File Storage      │  │ Transactional    │
│ Policies, logs │  │ PDFs, documents   │  │ Email            │
└────────────────┘  └───────────────────┘  └──────────────────┘
         │                                          │
┌────────▼───────────────┐   ┌────────────────────────────────┐
│ OpenAI GPT-4o /        │   │ Gmail / Outlook OAuth2         │
│ GPT-4o-mini Vision     │   │ IMAP mailbox scanning          │
└────────────────────────┘   └────────────────────────────────┘
```

| Layer | Technology |
|---|---|
| Client Wallet | React 19, Vite (rolldown), Material UI 7 |
| Backoffice | React 19, Material UI 7 (separate app, role-gated) |
| Backend | Strapi v5 (Node.js), custom controllers, services, policies & lifecycles |
| Database | PostgreSQL via Neon (serverless) |
| File Storage | Cloudinary |
| Email | Resend (`strapi-provider-email-resend`) |
| AI / OCR | OpenAI GPT-4o + GPT-4o-mini Vision; Tesseract.js client-side |
| Inbox | Gmail OAuth2, Outlook OAuth2, IMAP (`imap-simple`, `mailparser`) |
| Portal Automation | Playwright (headless insurer portal sync) |
| PDF | jsPDF + jspdf-autotable, react-signature-canvas |
| Deployment | Vercel (frontend), Render (backend), Neon (DB) |
| Mobile | PWA (Manifest + Service Worker) + Capacitor (iOS / Android) |

---

## Flow 1 — AI-Powered Policy Import (OCR)

Policies are detected and imported automatically from the user's email inbox, using a multi-stage AI pipeline with a human-review step before any data is persisted.

```
User connects Gmail or Outlook
           │  OAuth2 consent · user picks which mailbox to scan
           ▼
Backend scans mailbox via IMAP
           │  Batched · runs in background · insurance keyword filter
           ▼
PDF attachments extracted
           │  Uploaded to Cloudinary
           ▼
GPT-4o Vision analyses each document
           │  Extracts structured policy fields
           ▼
Policy-number normalisation + deduplication
           │  Guards against leading/trailing-zero variants
           ▼
Pending confirmation queue
           │  User reviews and corrects extracted data
           ▼
Policy saved to database
           │  Confirmation email sent via Resend
           ▼
           ✓  Policy visible in user's wallet · audit entry logged
```

**Key design decisions:**
- The user chooses which mailbox is scanned, and scanning runs in the background so the UI is never blocked
- IMAP scanning uses batched processing to stay within Render's free tier memory limits
- All OCR results enter a pending queue — no data is saved without explicit user confirmation
- Policy numbers are normalised before matching, because the same policy is written differently across insurers, portals and PDFs

---

## Flow 2 — Insurer Portal Sync

The second ingestion source removes the need for the client to do anything at all: the platform logs into the insurer portal and reconciles the broker's live portfolio against what's already stored.

```
Scheduled headless session (Playwright)
           │  Authenticated login to insurer portal
           ▼
Portfolio extraction
           │  Paginated · full date range · deduplicated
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
           ✓  Portfolio stays current without manual entry
```

**Key design decisions:**
- Portal scraping is strictly scoped per client — a single mis-scoped selector would leak one client's policies into another's wallet, so navigation and extraction are anchored to explicit, verified targets
- Detected changes never overwrite live data; they land in a pending queue for a human decision
- Renewals and genuinely new policies are handled as distinct cases, not as generic upserts

---

## Flow 3 — Mediation Transfer

When a client transfers a policy to the broker, the platform automates generation and delivery of the legally required documentation, compliant with Portuguese insurance regulation.

```
Client selects policy to transfer
           │  In-app · on-screen signature capture
           ▼
Backend generates PDF transfer letter
           │  References: DL 72/2008, DL 109-D/2021, ASF Circular 3/2016
           ▼
PDF stored on Cloudinary
           │  Linked to the policy record
           ▼
        ┌──┴──────────────────────┐
        ▼                         ▼
Email to client             Email to insurer
PDF + transfer notice       Official mediation request
        └──────────┬──────────────┘
                   ▼
Policy status updated in database
           │  Transfer recorded · broker commission logged
           ▼
           ✓  Mediation complete · full history preserved
```

**Key design decisions:**
- All generated PDFs explicitly reference the applicable Portuguese insurance law articles
- Emails are sent simultaneously to both the client and the insurer in a single operation
- The full transfer history is preserved as an audit trail on the policy record

---

## Flow 4 — AI Policy Assistant *(in development)*

The assistant turns stored policy data into something the client can actually interrogate — and adds a structured advisory path on top.

```
        ┌────────────────────────────┴────────────────────────────┐
        ▼                                                         ▼
Conversational mode                                  Guided questionnaire
        │                                                         │
Question about own coverage                     Structured Q&A: household,
        │                                       dependants, home, vehicles,
        ▼                                       income, risk appetite
Retrieval over the user's                                         │
own policy documents                                              ▼
        │                                            Coverage analysis:
        ▼                                            gaps · overlaps
Grounded answer + citation                                        │
to the source policy section                                      ▼
        │                                            Prioritised report
        └────────────────────────┬────────────────────────────────┘
                                 ▼
              Escalation to licensed human mediator
              for anything commercial or binding
```

**Key design decisions:**
- Answers are grounded in the user's own documents — the assistant explains *your* coverage, not insurance in general, and does not invent clauses
- Every answer cites the policy and section it came from, so the client can verify it
- Output is advisory, never binding; commercial conversations are handed off to a licensed human mediator, within IDD / DL 144/2006 advice-duty boundaries

---

## Cross-cutting concerns

- **Data isolation** — every query is scoped to the authenticated user at the API layer; role separation between client and `gestor` is enforced by Strapi policies, not by the UI
- **Audit trail** — all automated operations write to a processing log, so any imported or modified record can be traced back to its source and moment
- **Human in the loop** — no AI-derived and no portal-derived data reaches the database without an explicit human confirmation step

---

*For questions about this architecture, reach out via [LinkedIn](https://linkedin.com/in/philippe-limaa).*
