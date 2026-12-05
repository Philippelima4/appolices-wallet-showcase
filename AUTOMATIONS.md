# Automations Portfolio — Philippe Lima António

> I find manual work that slows a business down, then build the automation that removes it, with AI doing the heavy lifting and a human kept wherever a wrong answer is costly.

**At a glance**

- **Appolices Wallet**: idea to first working version in **2 weeks**; release every Friday since; **60 users**; featured in **ECO**.
- **Built solo with AI**: Claude Code (app), Gemini / Antigravity (website), OpenAI API, Make.com, GitHub Actions, Playwright.
- **Nine automations in production** (listed below), plus one separate side project I deliberately killed after running the numbers.
- **Quote robots**: 7 robots, 6 insurance lines; a quote in **~2 min** instead of **15–20 min** by hand.

Full product docs: [README](./README.md) · [Architecture](./ARCHITECTURE.md) · Live app: [wallet.appolices.pt](https://wallet.appolices.pt)

---

## 1. Policy documents from email → structured data (GPT-4o Vision)

**Problem.** Clients' policies arrive as PDFs and photos, in a different format for every insurer. Typing them in by hand was the main friction for users.

**What I built.** Gmail / Outlook OAuth → daily inbox scan → GPT-4o Vision extracts the policy fields → policy numbers are normalised and de-duplicated → each document is matched against the policies already in the wallet → the record waits in a review queue → the client or the broker confirms before anything is saved. When a new document (a receipt, a green card) joins a policy the client already has, the client gets a push notification.

**Since launch.**
- **Cost filters before the AI**: newsletters are skipped, PDFs with no insurance terms never reach the model, and images are sent at lower resolution. Long re-reads of a whole mailbox run locally, not on the server.
- **Investments too**: the same pipeline now reads PPR and unit-linked documents. It tells a proposal from an issued policy, picks the product type from the product name and turns the units held into the client's investment record.
- **Real-world fixes**: tax numbers and short codes are no longer mistaken for policy numbers, and a receipt printed on the same page as a green card takes the receipt's dates.

**Result.** 28 extractions created 50 policies (one document can hold several); 26 of 28 runs completed (93%). Production failures found and fixed: low-quality scans, JSON breaking on Portuguese accents, incomplete model output.

**Design decision.** The AI never writes to the database, only to a queue. In insurance, a wrong premium or expiry date has real consequences, so review is a feature, not a gap.

---

## 2. Insurer portal sync: portfolio, new clients and receipts

**Problem.** The insurer portal has no API, so policies, renewals, documents and unpaid receipts had to be checked by hand.

**What I built.** Playwright bots on GitHub Actions, each on its own schedule:
- **New policies**: every morning, new business in the portfolio is picked up and linked to the client.
- **Full portfolio sync**: five times a month, every policy is refreshed (documents, particular conditions, last receipt), with GPT-4o reading the downloaded documents.
- **Receipts and collections**: every day, the portal's receipt list is read into a collections page in the backoffice, with the reason for each returned payment. A missing receipt only alerts the broker; it never reaches the client.
- **Onboarding**: when a new client signs up, a bot searches the portal by tax number and builds their wallet (policies plus documents) without anyone typing.

**Result.** Portfolio, renewals and collections stay current without anyone logging in. Moved the bots to GitHub Actions after memory crashes on the server; fixed a pagination bug that was silently dropping records; added time limits after one stuck download held a run for 18 minutes, so a slow run now saves what it already has instead of losing everything.

**Design decision.** A policy is never shown to the client as expired unless the insurer confirms it. A late payment inside the grace period keeps the card green.

---

## 3. Quote robots: 7 robots across 6 insurance lines

**Problem.** Preparing a quote means filling long simulator forms on the insurer portal, line by line: 15–20 minutes for each line, and a client who wants home, life and car means doing it three times.

**What I built.** One Playwright robot per simulator, running on GitHub Actions and triggered from the app or the backoffice:

| Robot | Covers |
|---|---|
| Motor | Cars, with vehicle data looked up by plate |
| Life | Family and professional life plans, mortgage life, critical illness (Viva Plus), plus the agreements with 13 professional associations |
| Home | Home and contents, owner or tenant |
| Personal accident | Individual plans for association members and private clients, several people per quote |
| Workers' comp (self-employed) | Self-employed workers outside the associations |
| Workers' comp (employers) | Employers and domestic staff |
| Business multi-risk | Shops, offices, clinics, short-term rentals, small production and services |

Several lines for the same client run as one **package**, one robot after another, in a queue: running them in parallel made the portal block the logins.

Each robot fills the form with the commercial rules applied (standard discount, current campaigns), reads the price, saves the insurer's official simulation PDF and writes the result back to the client's file in the app.

For lines where the insurer's site doesn't allow automation (health, pets) and for **21 fixed-price liability and accident products**, the price is computed inside the app from the published tariffs, with no robot at all.

**AI mechanic.** When a robot gets stuck (the portal changed a screen, a field no longer loads), GPT-4o looks at the page and tries to unblock that step, with at most 12 calls per run. Hard limits are written in code, so no model answer can get around them: it never issues, submits or deletes anything; never touches client data, discounts or cover; and never answers a risk question on its own. If the portal needs something only the client knows, the robot stops, the client gets a push and a question in the app, and the robot runs again with the answer. Every intervention is logged as an incident in the backoffice, grouped by problem, so the robot gets fixed and the next run doesn't need the mechanic.

**Result.** A one-line quote takes **~2 minutes** (median, measured on GitHub Actions); a multi-line package takes **~4–5 minutes**. By hand, the same work is 15–20 minutes per line, so a three-line package goes from about an hour of portal work to five minutes with nobody at the keyboard. The broker only reviews the result.

---

## 4. 360° coverage plan: AI proposes, robots quote, the client sees one proposal

**Problem.** Clients rarely know what they're missing. A full review (life, home, car, accident, health, retirement) meant an interview, several quotes and a hand-built proposal.

**What I built.** The client answers a 360° questionnaire in the app. Then:
1. **AI picks the solutions**: GPT-4o reads the profile and suggests which covers make sense, in what order and why. It never sees name, tax number, contacts, plates or health conditions, and it never overrides what the broker has ticked.
2. **The broker reviews** and sends the client an email with a PDF of the plan (no prices) and a private link, valid for 30 days.
3. **The client fills in the missing details** on that link (no login needed).
4. **The robots quote every line** from section 3; health comes from the tariff table.
5. **One aggregated proposal**: how much you pay in total, and how much you receive in each situation (death, disability, home damage), never added together. If everything was quoted cleanly, it is published to the wallet with an email and a push; otherwise, the broker completes it.

**Result.** A full-coverage proposal without an interview or hand-built quotes. The broker can change the plan and re-run the robots even after it has been published.

**Design decision.** The AI suggests; the broker decides what the client sees. Rules decide when the AI's numbers don't match the profile.

---

## 5. AI policy assistant

**Problem.** The particular conditions say "Glass breakage: €1,500, €60 excess", but what counts as glass and when the insurer won't pay is in a 120-page contract written for lawyers.

**What I built.** A chat inside each policy that answers with the client's own policy and the full product wording side by side. The contracts are stored once in a shared library, read once, and every policy of that product reuses them.

**Design decisions.**
- **The rule of law goes in the prompt**: particular conditions prevail over general ones, and a cover not listed in the client's policy is not contracted, however well the general conditions describe it. Without that rule, the model reads three pages on travel assistance and tells the client they have it.
- **No embeddings or chunking**: the largest real contract is ~72k tokens and fits in context. A vector database would have been complexity for a problem I didn't have yet.
- **Prompt caching per product**: the contract goes first in the request, so the cache is shared by every policy of that product.

---

## 6. PPR & unit-linked quote scraping (market data)

**Problem.** Comparing retirement savings (PPR) and unit-linked products means checking many public sources by hand.

**What I built.** A daily job that reads the CMVM's PPR catalogue and quotations from insurer and asset-manager sites (CGD, Mapfre, Ageas, Fidelidade, Ocidental, Caixa Gestão de Ativos and more) and stores them for analysis. It only reads the funds that clients actually hold, and the client's value is units × latest quotation. For each new source I find the access method with AI help, write a short spec, then connect it. Sources that block automated access are left out, not worked around.

**Result.** Daily, comparable market data with no manual collection. Reading fails 1–2 times a week on varying sources; each failure is traced and fixed in the next release. One fund failing no longer stops the others from being read.

---

## 7. Content marketing automation (Make.com + Gemini + Slack)

**Problem.** A solo operation needs steady content for four personas on three networks, but insurance is regulated: nothing can be published without a licensed person's sign-off.

**What I built.** A Google Sheet holds the plan (content type, persona, network). Every week, Make.com runs the batch: Gemini writes the copy from my past posts, then creates the visual from my own reference images, and each piece lands in a Slack channel per network for my approval.

**Decisions.** Make.com over n8n because its free tier covered the volume; video excluded on unit economics; daily runs moved to weekly to match how review actually happens.

→ Full case study: [CONTENT-AUTOMATION.md](./CONTENT-AUTOMATION.md)

---

## 8. Commission reconciliation agent

**Problem.** Every month, the commission I expect (premium × my rate) must match the insurer's current account. Finding the missing receipt when it doesn't was slow, manual work.

**What I built.** A reconciliation check that flags the gap, and an automated agent that scans all receipts to find the missing one.

**Result.** Hours of searching become a flagged answer.

---

## 9. Job aggregator (Node.js)

**Problem.** Job listings are spread across many sites and alerts.

**What I built.** A Node.js tool that pulls listings from Adzuna, Jooble and ITJobs, plus LinkedIn email alerts, into one list for filtering.

**Result.** One daily view instead of checking sites one by one.

---

## Killed: bill-aggregation app (separate side project)

*A separate project, not part of Appolices Wallet. Stopped at the validation stage.*

**Idea.** A free app that collects every bill arriving by email (water, power, gas, fuel, telecoms, subscriptions) so people can see how much they really pay each month. The plan was to reuse the Appolices Wallet architecture: email ingestion, OCR and the review queue.

**Why I stopped.** I ran the numbers before building.
- **Costs:** Google's security verification to read Gmail, OCR on every bill, hosting, domains and App Store / Google Play licences.
- **Revenue:** advertising from energy, fuel and telecom companies.
- Projected ad revenue did not cover the running costs, so the product could not pay for itself.

**Why Appolices Wallet can read Gmail and this app couldn't.** Appolices Wallet is going through Google's security verification, an investment it can justify because it earns brokerage commissions on insurance. A free bill aggregator living on ads had no revenue that could carry the same costs.

**Lesson.** Same architecture, different business model. Check the unit economics of the costliest dependency before building, not after.

---

*Contact: [LinkedIn](https://linkedin.com/in/philippe-limaa)*
