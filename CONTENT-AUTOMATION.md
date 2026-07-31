# 🤖 AI Content Marketing Automation

> An AI-assisted content pipeline that turns a weekly editorial calendar into review-ready marketing copy and artwork — designed for a regulated industry, where a human signs off on every single piece before it ever reaches an audience.

**Role:** Product Owner / Product Manager — personas, positioning, editorial strategy, automation architecture, and end-to-end testing and iteration of the pipeline.

**Product:** [Appolices Wallet](./README.md) — an iOS app for digital insurance policy management in the Portuguese market.

---

## 1. The Business Problem

Appolices Wallet needs consistent organic content to acquire users across two very different segments — B2C individuals and B2B companies — each with its own vocabulary, objections and buying rhythm.

The operator of the product is also a **licensed insurance mediator (ASF-registered)**. That single fact reshapes the whole problem:

- Every public statement about insurance is a **regulated communication**. The mediator is personally and legally accountable for it.
- Content therefore cannot be generic. It must carry the correct regulatory disclaimer, avoid anything that reads as binding advice, and stay accurate about coverage.
- At the same time, this is a solo operation. There is no marketing team. Producing four distinct persona-targeted pieces a week by hand, across three social networks plus a blog, is simply not sustainable.

**The tension to resolve:** content volume demands automation, but regulatory accountability forbids autonomous publishing.

The pipeline described here is the answer to that tension. It automates everything up to — and deliberately stops at — the point of publication.

### Audience model

Content is planned against four defined personas, each mapped to a funnel stage and a measurable objective:

| Persona | Segment | Core tension |
|---|---|---|
| **"Sem-Tempo"** — the time-poor parent | B2C | Family to protect, no bandwidth to compare or organise policies |
| **"Dr(a). Confiança"** — the physician | B2C | Professional liability and personal cover; high trust bar, low tolerance for sales talk |
| **"Dono/a de PME"** — the small business owner | B2B | Business continuity risk; insurance is a cost to justify, not a product to enjoy |
| **"Diretor/CFO"** — the corporate decision-maker | B2B | Portfolio-level exposure, compliance and cost control |

Personas are not a slide — they are **fixed, versioned input to every generation prompt**, so the model addresses a specific reader with a specific tension rather than producing average-of-the-internet marketing copy.

---

## 2. Architecture

```mermaid
flowchart TD
    subgraph PLAN["📋 Planning — human-owned"]
        SHEET["Google Sheets<br/>Editorial calendar<br/>persona · funnel stage · format<br/>hook · KPI · target"]
    end

    subgraph GEN["⚙️ Generation — weekly batch"]
        TRIGGER["Weekly scheduled run<br/>processes the full week ahead"]
        ITER["Batch iterator<br/>one row = one content piece"]
        COPY["Gemini API — copy generation<br/>persona definition + brand voice<br/>+ mandatory ASF disclaimer<br/>+ no-placeholder rule"]
        BRIEF["Gemini API — visual brief<br/>brand colours & guidelines<br/>from the official site"]
        REF[("Google Drive<br/>reference imagery<br/>real app screens")]
        IMG["Gemini API — static image<br/>grounded on reference imagery"]
    end

    subgraph ROUTE["🔀 Routing"]
        ROUTER{"Router<br/>by network + format"}
        SKIP["Video / Reel<br/>→ flagged for manual production<br/>excluded from AI generation"]
    end

    subgraph REVIEW["👤 Human review — mandatory gate"]
        SLACK_FB["Slack #facebook"]
        SLACK_IG["Slack #instagram"]
        SLACK_LI["Slack #linkedin"]
        SLACK_BLOG["Slack #blog"]
        APPROVE{"Mediator reviews<br/>copy + artwork<br/>+ compliance check"}
    end

    subgraph BLOG["📝 Blog track"]
        BLOGGEN["Weekly SEO article<br/>insurance education"]
    end

    PUBLISH["✅ Manual publication<br/>by the accountable mediator"]
    METRICS["📊 Performance logged<br/>manually back into the sheet"]

    SHEET --> TRIGGER --> ITER
    ITER --> COPY --> BRIEF
    REF --> IMG
    BRIEF --> IMG
    COPY --> ROUTER
    IMG --> ROUTER
    ROUTER -->|static image| SLACK_FB
    ROUTER -->|static image| SLACK_IG
    ROUTER -->|static image| SLACK_LI
    ROUTER -->|video format| SKIP --> SLACK_IG
    SHEET --> BLOGGEN --> SLACK_BLOG

    SLACK_FB --> APPROVE
    SLACK_IG --> APPROVE
    SLACK_LI --> APPROVE
    SLACK_BLOG --> APPROVE
    APPROVE -->|approved| PUBLISH
    APPROVE -->|rejected / edited| SHEET
    PUBLISH --> METRICS --> SHEET

    style APPROVE fill:#ff6b6b,stroke:#c92a2a,color:#fff
    style PUBLISH fill:#51cf66,stroke:#2f9e44,color:#fff
    style SHEET fill:#4dabf7,stroke:#1971c2,color:#fff
```

**The shape of the system in one sentence:** a human-owned plan goes in, AI does the production work in batch, a router sorts output by destination, and everything lands in Slack where a human — not the system — decides what becomes public.

---

## 3. Technical Stack

| Component | Tool | Why |
|---|---|---|
| **Orchestration** | Make.com | Visual workflow builder; free tier fits the required operation volume |
| **Editorial source of truth** | Google Sheets | Human-editable plan; strategy stays in a human's hands, not buried in automation config |
| **Copy & visual briefs** | Gemini API — native modules | Native integration over generic HTTP calls: structured error handling and fewer parsing failure modes |
| **Image generation** | Gemini API, grounded on reference imagery | Static brand-consistent artwork |
| **Reference assets** | Google Drive | Real app screens used as visual grounding |
| **Review & delivery** | Slack — dedicated channel per network | Review happens where the work already happens |

---

## 4. Product Decisions & Trade-offs

This is the part that matters. Each decision below was a choice between defensible options, and each one cost something.

### 4.1 Mandatory human review instead of fully autonomous publishing

**The tempting option:** close the loop. Generate, schedule, publish — zero touch. Every automation tutorial ends this way.

**The decision:** no channel publishes automatically. Every piece stops in Slack and waits for a human.

**Why:** the operator is a licensed insurance mediator, legally accountable for every published statement about insurance. A hallucinated coverage claim, a missing regulatory disclaimer, or copy that reads as binding advice is not a content-quality problem — it is a **regulatory exposure with the mediator's licence attached to it**. No plausible efficiency gain justifies that risk.

**The cost, stated honestly:** throughput is capped by the reviewer's availability, and the pipeline is not "fully automated" in the way that phrase is usually sold.

**What it buys:** the automation is actually deployable. A version that published autonomously would have been faster to build and impossible to responsibly turn on. The review gate is what makes the system usable at all — the constraint is the feature.

**The generalisable principle:** in regulated domains, the correct target is not autonomy. It is **leverage with accountability preserved** — remove the human from the labour, never from the liability.

### 4.2 Excluding AI video generation

**The decision:** static images only. Video and Reel formats are routed out of AI generation and flagged for manual production.

**Why:** per-piece video generation costs roughly an order of magnitude or more than an image — and the output quality is markedly less predictable, meaning a higher share of generations are unusable and must be paid for again. At the content volume this pipeline runs, video would have dominated the entire budget while producing the least reliable output.

**Why the router matters here:** rather than silently dropping video rows, the router recognises the format and routes it to human production. The editorial calendar stays complete and video remains a deliberate, occasional, human-made choice rather than a gap.

**The reasoning pattern:** apply automation where unit economics and output reliability both hold. Where either fails, route to a human — don't force the tool.

### 4.3 Weekly batch processing instead of daily runs

**The original design:** a daily run producing that day's content. It is the obvious first architecture.

**What was wrong with it:** it optimised for the machine's convenience, not the reviewer's. A solo operator does not sit down to review one social post every day — they block time once a week. Daily generation meant content sitting unreviewed, arriving out of sync with how the work actually gets done, and a fragmented view of the week's narrative.

**The decision:** one weekly run that processes the entire following week in a single batch.

**What it gained:**
- **Alignment with real human rhythm** — one review session, one approval pass, the full week visible at once
- **Editorial coherence** — the reviewer sees the week as a narrative arc across personas and funnel stages, rather than judging isolated posts
- **Lower operational cost** — fewer scheduled runs, better use of the platform's free-tier operation budget

**The lesson:** the constraint worth designing around was never the API. It was the reviewer's calendar. Automation cadence should match the human bottleneck it feeds, not the maximum rate the tooling allows.

### 4.4 Make.com over n8n

**The decision:** Make.com.

**Why:** both platforms were viable for the workflow itself. The deciding factor was that Make.com's free tier accommodated the required operation volume for this project's scale, avoiding infrastructure cost on a pipeline that had not yet proven its value. n8n's self-hosting flexibility is a genuine advantage — but it is an advantage that costs setup and maintenance time, which is the scarcest resource in a solo operation.

**The reasoning:** at pre-validation stage, pick the option with the lowest total cost of ownership, not the one with the highest ceiling. The workflow logic is portable if scale later justifies migrating.

### 4.5 Manual metrics logging instead of API collection

**The decision:** performance metrics are recorded by hand in the editorial sheet, at least initially.

**Why this looks wrong and isn't:** automating metrics collection means OAuth against three separate platform APIs, three different data schemas, token refresh handling, and ongoing maintenance as those APIs change. That is a meaningful build — and at current content volume, manual entry takes minutes per week.

**The trigger for revisiting it:** volume. When manual logging becomes the bottleneck, or when the dataset is large enough that trend analysis actually changes editorial decisions, the automation pays for itself. Not before.

**The principle:** automate the bottleneck, not the thing that is merely automatable. Building the metrics pipeline first would have been sophisticated, satisfying, and premature.

---

## 5. Technical Challenges Overcome

Framed as *problem → decision → result*, because the debugging detail is not the interesting part.

| Problem | Decision | Result |
|---|---|---|
| **JSON parsing failures on dynamic prompts.** Special characters and accented text — unavoidable in Portuguese marketing copy — broke payload structure intermittently. | Move from generic HTTP calls to native API modules with proper text handling, and enforce structured output contracts. | Failure mode eliminated at the source rather than patched with escaping rules that would break again on the next edge case. |
| **Preview-model instability.** Newer models in preview returned capacity errors under load — fine in testing, unacceptable on a scheduled run. | Treat preview models as unsuitable for production paths; select on availability and stability, not on being newest. | Predictable weekly runs. "Newest model" is a benchmark concern, not an operational one. |
| **Visually inconsistent artwork.** Text-only prompts produced technically fine images that looked like they belonged to four different brands. | Ground image generation on real reference imagery from the app itself, alongside brand colours and guidelines drawn from the official site. | Recognisable, consistent brand output — solved by improving the *input*, not by writing more elaborate prompts. |
| **Uncontrolled API spend during testing.** Iterating on prompts meant repeatedly paying for full-quality generations. | Constrain the test loop: limited batch sizes, staged validation of copy before triggering image generation, cost treated as an explicit design variable. | Iteration remained affordable. Cost per piece became a known number that informed the video decision above. |
| **Incomplete AI output.** Models would leave bracketed placeholders in otherwise finished copy — invisible until a human caught it late. | Make "never output placeholders" an explicit prompt constraint, alongside the mandatory disclaimer requirement. | Output arrives review-ready, so the human gate is spent on judgement, not on cleanup. |

---

## 6. Results & Learnings

**What the system does:** converts a week's editorial plan into a batch of persona-targeted, compliance-checked, brand-consistent content pieces delivered to the right review channel — turning a multi-hour manual production task into a review-and-approve task.

**What building it taught, beyond this project:**

**Compliance is an architectural requirement, not a final checklist.** The ASF disclaimer is not a step at the end of the flow — it is a fixed constraint inside every generation prompt, and the human gate is a structural component that the pipeline is built around. Regulatory needs discovered late force redesign; treated as first-class inputs, they simply shape the design.

**"Fully automated" is usually the wrong goal.** The valuable question is not *how much of this can run without a human?* but *which specific human judgement is irreplaceable, and how do I remove everything else around it?* Here, the irreplaceable judgement is a licensed professional accepting legal responsibility for a public statement. Everything else — drafting, art direction, formatting, distribution to review — is labour worth automating.

**Unit economics belong in the architecture.** The video exclusion was not a technical limitation; the capability existed. It was a cost-per-output decision made deliberately and encoded into the routing logic. AI features have a variable cost per use, which makes cost a product constraint rather than an infrastructure footnote.

**Automation cadence should match the human bottleneck.** Moving from daily to weekly was the single highest-leverage change, and it came from observing how the work actually gets done rather than from any technical measurement.

**Grounding beats prompt engineering.** Brand consistency was not solved by longer or cleverer prompts. It was solved by giving the model real reference material. When output quality disappoints, the input is usually the more productive place to look.

---

## 7. My Role

I owned this end to end, as the product person and the operator:

- **Audience & positioning** — defined the four personas, their funnel stages, tensions and objections, and the B2C/B2B segmentation that drives the content split
- **Editorial strategy** — designed the calendar structure: format mix, hooks, KPI and target per piece, and the parallel blog/SEO track
- **Automation architecture** — designed the full pipeline: weekly batch model, prompt structure with persona and compliance constraints, image grounding approach, routing logic by network and format, and the Slack review gate
- **Compliance design** — determined where regulatory accountability had to sit and built the mandatory human gate around it
- **Build, test & iteration** — implemented and tested the complete pipeline, diagnosed the failure modes documented above, and iterated the architecture based on real operating experience — including the daily-to-weekly redesign after the first model met reality

---

*Part of the [Appolices Wallet](./README.md) product portfolio. For questions, reach out via [LinkedIn](https://linkedin.com/in/philippe-limaa).*
