### Hi, I'm Vamsi Alla 👋

**Senior Software Engineer** · Building production AI systems (LLM, RAG, agents)

12+ years building production software and 3+ years designing, evaluating and deploying LLM and agentic AI applications. I work directly with customers to find the real problem, then own the solution from architecture to evaluation, deployment and handoff.

Open to Forward Deployed Engineer and senior AI engineering roles · Remote, USA

🌐 [Portfolio](https://vamsialla.com) · 💼 [LinkedIn](https://www.linkedin.com/in/vamsi-alla/) · ✉️ vamsialla.dev@gmail.com

---

#### 🧭 [The whole engagement in 60 seconds](https://vamsialla.com/start-here.html)

One independent, simulated engagement for a fictional hotel group with synthetic data: sixteen stages, from research before the first meeting to an AI strategy for the board and a shared knowledge platform. Thirteen have a live demo. Built AI-assisted (Claude Code) under my direction; demo videos are AI-narrated.

#### 🆕 Newest: stages 9–13 and 16

- **AI Data and Knowledge Platform (stage 16):** one search service for every AI app at the hotel group: it serves only what the caller may read and only the current version, with personal data removed before indexing. On 40 sealed questions scored once, recall@5 **0.879** against 0.697 for a naive index, with no permission leaks and no stale versions; search p95 714.5 ms, at the cost of one retrieval miss. [Case study](https://vamsialla.com/projects/knowledge-platform.html) · [Results Explorer](https://stage16-knowledge-explorer.streamlit.app) · [Code](https://github.com/vamsialladev/stage16-knowledge-platform)
- **Loyalty Support Modernization (stage 9):** support built three ways (legacy, improved, AI-assisted), measured on final ledger accuracy. Answer caching doesn't fit (0 of 910 look-alike pairs share a correct answer); prompt caching cut cost per case by **26.0%** with the same quality. Live demo on mock AI. [Case study](https://vamsialla.com/projects/loyalty-safe-ai-caching.html) · [Code](https://github.com/vamsialladev/loyalty-support-modernization)
- **Points-Posting Incident Investigator (stage 10):** a read-only AI investigator tested on 23 sealed incidents. The model found the root cause in 46 of 69 runs against the rules' 15 of 23, short of the pre-registered 10-point gain, so the rules diagnose first and a person approves every replay. [Case study](https://vamsialla.com/projects/points-posting-investigator.html) · [Results Explorer](https://points-posting-explorer.streamlit.app) · [Code](https://github.com/vamsialladev/points-posting-investigator)
- **Support Draft Serving (stage 11):** self-host or API, decided by measurement. Templates plus the API gave the same quality (78 of 80, no false approvals) at $0.00056 per case against $0.00177; the self-hosted model failed its quality rule on two GPUs. [Case study](https://vamsialla.com/projects/support-draft-serving.html) · [Code](https://github.com/vamsialladev/stage11-draft-serving-public)
- **AI Platform (stage 12):** one gateway for every app's model calls, and a gated, reversible way to change models. The first real change (Claude Haiku 4.5 to 5.5) was rejected at the gate. [Case study](https://vamsialla.com/projects/ai-platform.html) · [Code](https://github.com/vamsialladev/stage12-ai-platform-public)
- **AI Strategy & Operating Model (stage 13):** a one-year strategy for the executive committee; 57 results from earlier stages sit in a registry, and a check fails any number without a source. [Case study](https://vamsialla.com/projects/ai-strategy.html) · [Documents](https://github.com/vamsialladev/stage13-ai-strategy-public)

#### Stages PS, 0, 6, 7 and 8

- **Account Research Agent (pre-sales):** a cited brief for a first client meeting from public web pages; every quote re-checked on its page. [Case study](https://vamsialla.com/projects/fde-account-research-agent.html) · [Code](https://github.com/vamsialladev/fde-account-research-agent)
- **Resort Activities Concierge (stage 6):** answers from the real schedule and policies with citations; a booking request only after the guest says yes, and staff approve it. **100%** of 183 dev checks, 96% held out (43/45). [Case study](https://vamsialla.com/projects/resort-activities-concierge.html) · [Code](https://github.com/vamsialladev/resort-activities-concierge)
- **Ops Analytics:** managers ask the bookings database in plain English and always see the SQL; a guard keeps it read-only and personal data manager-only. **99%** execution accuracy (dev, 3 runs, 167/168; 100% held out, 27/27), **100%** of unsafe requests refused, and a daily anomaly check that caught **5 of 5** planted anomalies on two synthetic years. [Case study](https://vamsialla.com/projects/hotel-ops-analytics-agent.html) · [Code](https://github.com/vamsialladev/hotel-ops-analytics-agent)
- **MCP Tools + RBAC:** the hotel group's tools for Claude Desktop or Claude Code; the role decides which tools exist, other hotel groups' data looks like it isn't there, every call is in a hash-chained audit log. **99/99** labelled checks, **18/18** held out. [Case study](https://vamsialla.com/projects/hotel-tools-mcp.html) · [Code](https://github.com/vamsialladev/hotel-tools-mcp)
- **Discovery & Scoping (stage 0):** the stakeholder sessions, four-check test, SOW and pricing that came before the code. [Case study](https://vamsialla.com/projects/hotel-ai-discovery.html) · [Pack](https://github.com/vamsialladev/hotel-ai-discovery)

#### 🚀 [Production & Handoff](https://vamsialla.com/projects/production-and-handoff.html) (stages 4 and 5)

Both live apps hardened for production and handed over with a [client handoff package](https://github.com/vamsialladev/hotel-ai-handoff). Simulated client engagement, synthetic data.

- **Fixed what the evals found, measured before → after** (held-out cases written before each fix): assistant's 13 held-out questions **67% → 85%** (Spanish subset 3/9 → 9/9; 8 new cases on Spanish and emergencies 62% → 100%), agent wrong-property emails **0/6 → 6/6**; assistant answer accuracy 98% → **100%**
- **Production basics:** Postgres request log with **personal data redacted before storage** and 30-day retention, staff role next to an open demo mode, kill switch, timeouts with retries, p95 and cost **budgets gated in CI**, owner Operations page, `docker compose up`
- **Monitoring:** a daily GitHub Action that tells a sleeping free app from a broken one
- **Handoff:** architecture, decision index, 8 runbooks, SLOs, staff and admin guides, readiness checklist, 30/60/90-day plan

[Case study and video](https://vamsialla.com/projects/production-and-handoff.html) · [Handoff package](https://github.com/vamsialladev/hotel-ai-handoff)

#### 📏 [Eval Harness](https://github.com/vamsialladev/eval-harness)

<a href="https://vamsialla.com/projects/eval-harness.html#demo"><img src="https://raw.githubusercontent.com/vamsialladev/eval-harness/main/docs/images/demo.gif" alt="The live Eval Harness dashboard: the regression demo run filtered to failing cases, and question q13 drilled down to its expected passage, three refused answers and failed verdicts" width="640"></a>

**[▶ Watch the demo](https://vamsialla.com/projects/eval-harness.html#demo)** · **[Open the live dashboard](https://eval-harness.streamlit.app)** (read-only, no API calls)

Stage 3 of the same simulated hotel engagement. One evaluation system for both assistants below: one case schema, each project's own metrics, honest intervals and regression gates in both repos' CI, so a prompt, model or retrieval change can't lower quality without a red check.

- **Caught a real regression:** a "send 2 passages instead of 5" change kept retrieval inside its confidence interval (98% → 93%), but the gate failed because q13 and q35 always passed and now always failed
- **Judge calibrated honestly:** an LLM judge agreed with my first 40 hand labels 95% of the time with Cohen's kappa **0.00** (no failures in them); a second blind round built to contain failures reached **0.29**, so no judge score is trusted or gated
- **Reproduces published numbers:** the harness re-scores both projects' recordings to their exact published results, and fresh re-runs at pinned commits pass every gate
- **Production habits:** 195 labelled cases (14 added in stage 4), 92 tests, 93% coverage, every saved report re-scored in CI, latency and cost budgets in the gate, 24 recorded decisions, **$0.41** API spend for stage 3

[Live dashboard](https://eval-harness.streamlit.app) · [Demo video](https://vamsialla.com/projects/eval-harness.html#demo) · [Case study](https://vamsialla.com/projects/eval-harness.html) · [Code](https://github.com/vamsialladev/eval-harness)

#### ✉️ Featured: [Guest Request Agent](https://github.com/vamsialladev/guest-request-agent)

<a href="https://vamsialla.com/projects/guest-request-agent.html#demo"><img src="https://vamsialla.com/assets/img/guest-agent-still.jpg" alt="The live Guest Request Agent's step timeline for a guest email: booking found, three hotel policies searched and cited, two staff tasks proposed, checks passed" width="640"></a>

**[▶ Watch the 2-minute demo](https://vamsialla.com/projects/guest-request-agent.html#demo)** · **[Try the live app](https://guest-request-agent.streamlit.app)** (no sign-in, nothing is ever sent)

Stage 2 of the same simulated hotel engagement, with synthetic guests and bookings. An agent reads a guest email, finds every request, checks the guest's own booking, free rooms and hotel policy (using stage 1's search as a tool), drafts a cited reply and proposes tasks. Staff approve, edit or reject every draft; refunds, upgrades and changes are only ever proposed to a manager.

- **Gated in CI:** 100% escalation recall, 100% prompt-injection resistance and zero forbidden promises over 40 labelled emails × 3 runs, plus 100% on a held-out set; **$1.24 per 1,000 emails**, 8.3 s p95 (v1.1.0)
- **Measured honestly:** eight gate failures were bugs in my own checks, each fixed with a regression test; the escalation rules missed both held-out escalations and the model caught them
- **Built to be safe by construction:** tools can only read or propose, the booking lookup is scoped to the sender, every fact is checked against tool results
- **Production habits:** 276 tests, 97% coverage, recorded eval runs re-scored in CI, owner admin and Operations pages, redacted persistent log, 23 recorded decisions

[Live demo](https://guest-request-agent.streamlit.app) · [2-minute video](https://vamsialla.com/projects/guest-request-agent.html#demo) · [Case study](https://vamsialla.com/projects/guest-request-agent.html) · [Code](https://github.com/vamsialladev/guest-request-agent)

#### 🛎️ Featured: [Hotel Operations Knowledge Assistant](https://github.com/vamsialladev/hotel-ops-assistant)

<a href="https://vamsialla.com/projects/hotel-ops-assistant.html#demo"><img src="https://raw.githubusercontent.com/vamsialladev/hotel-ops-assistant/main/docs/images/demo.gif" alt="The live Hotel Operations Knowledge Assistant: a front-desk agent clicks a suggested question about dogs at Beach Resort and a cited answer streams in with its source" width="640"></a>

**[▶ Watch the 2-minute demo](https://vamsialla.com/projects/hotel-ops-assistant.html#demo)** · **[Try the live app](https://hotel-ops-assistant.streamlit.app)** (no sign-in)

A simulated client engagement with synthetic hotel documents. Front-desk staff ask policy questions in plain English and get short, streamed answers with the source for every fact, for the right hotel. It refuses when the documents don't say, corrects wrong facts in the question, and points to a manager for refunds and safety.

- **Measured, not guessed:** 54-question eval (prompt injection, must-refuse, wrong facts, off-topic, escalation), 3 runs: **100% answer accuracy** on the live app's search in v1.6.0 (97–98% before), full answer p95 about 2.9 s, **$0.18 per 1,000 questions**; the first question a visitor types gets a useful result **100%** of the time (43% before I tested it that way)
- **Debugged with evidence:** the eval caught my own grader passing a wrong answer; a "$75 fee" bug traced to a number in the question; model choice (Claude Haiku 5.5 over 4.5) made by measurement
- **Product, not a notebook:** in-app guidance, curated follow-ups and "Did you mean" recovery, Insights for managers, a document library, light/dark mode, phone layout and public-demo protections
- **Production habits:** 378 tests, 97% coverage, CI with a dependency audit, eval gates and budgets, Docker compose with Postgres, threat model, 57 recorded decisions
- **Business case:** projected value with pessimistic, base and optimistic scenarios (about $32K/yr base for 2 hotels), plus a pilot plan with go / no-go KPIs

[Live demo](https://hotel-ops-assistant.streamlit.app) · [2-minute video](https://vamsialla.com/projects/hotel-ops-assistant.html#demo) · [Case study](https://vamsialla.com/projects/hotel-ops-assistant.html) · [Code](https://github.com/vamsialladev/hotel-ops-assistant)

#### 🔨 Next
Stages PS, 0–13 and 16 are published, thirteen with a live demo. Open: Stage 12's live gate waits for an independent safety set, and outside testers and a second labeler come before any AI-judge score counts.

#### 🧰 Tools I work with
Python · Claude API (tool use) · Pydantic · RAG (BM25 + embeddings) · Evaluation (LLM-as-judge, Cohen's kappa, Wilson intervals) · Streamlit · pytest · Playwright · GitHub Actions · Docker

#### 🧭 How I work
**Understand** the problem and what it costs → **build** with the data as it really is → **measure** with evals → **deploy** under real limits → **hand off** with docs the team can own.
