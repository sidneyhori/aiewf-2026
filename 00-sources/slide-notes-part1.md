# Slide photo transcriptions — AI Engineer World's Fair 2026 (part 1)

Source photos: `aiewf-2026/00-sources/slides/` (p02–p23). Talk attribution inferred from position in the attendee's Notion notes (`notion-notes-raw.md`) plus on-slide branding/handles.

---

### p02-img1.jpg — Warp: software factory talk ("open build" / cloud-factory-demo)

Slide 48 of the Warp deck. Title on left:

**The factory primitives:**

Layered architecture diagram (top to bottom), boxes connected by dotted vertical flows:

- **Surfaces (top row):**
  - Terminal — "Agentic Development Environment"
  - Oz Web — "Agent dashboard"
  - Integrations — "Agent dashboard"
  - CLI/API/SDK — "Agent dashboard"
  - Mobile — "Agent dashboard"
- **Agent Control Plane**
  - Agent Configuration: Skills, Model / Harness, Environments, Tools / MCP, Permissions, Memory
  - Orchestration: Smart Agent Routing, Rules
  - Administration: Cost Controls, Governance, Billing, User Management, Evals
- **Agent Execution**
  - Hosting & Deployment: Warp Hosted Cloud, Self-hosted Infra
  - Multi-harness: Warp Agent, Claude Code, Codex
  - Multi-agent: Orchestrator Agent, Validator Agent, Builder Agent
- **Agent Data Plane**
  - Artifacts, Warp Drive, Skills, Memory, Knowledge Bases, Rules

Takeaway: Warp's decomposition of a "software factory" into surface / control-plane / execution / data-plane primitives, explicitly multi-harness (their own agent alongside Claude Code and Codex).

---

### p04-img1.jpg — Alex Volkov (@altryne, THURSDAI.NEWS) — Faros "Acceleration Whiplash" session

Kicker: **THE MONDAY ARTIFACT** — corner label: ROUTING TABLE · V.A

# Route the change to the **proof** it needs.

| # | Action | When / What |
|---|--------|-------------|
| 01 | **READ** | when blast radius is high — auth, money, permissions, irreversible data. **Inspect the critical paths yourself.** |
| 02 | **DECOMPOSE** | when the diff is too big to review in one sitting. **Split into atomic, reviewable PRs.** |
| 03 | **VERIFY** | when behavior can prove correctness. **Tests · traces · evals · shadow mode.** |
| 04 | **SEPARATE** | when the builder also wrote the proof. **Independent grader — different model, different criteria.** |
| 05 | **ENGINEER** | when this mistake should never need human attention again. **Rails, observability, rollback — make the system remember.** |

Bottom left (script font): "Screenshot this for Monday" — Footer: ALEX VOLKOV · @altryne · THURSDAI.NEWS

---

### p04-img2.jpg — Alex Volkov — same talk ("What's a loop?")

Kicker: **WHAT'S A LOOP?**

# Loops TLDR

Flow diagram: `Discover Task → Plan → Execute → Verify ↺`

> An agent that loops, grades its own work against a goal with **less human intervention**.

> If the builder grades itself, you didn't remove review. **You hid it.**

Footer: SOURCE · ADDY OSMANI – "Loop Engineering" — ALEX VOLKOV · @altryne · THURSDAI.NEWS

---

### p06-img1.jpg — CAIO talk (Chief AI Officer role)

(Photo taken sideways; slide readable when rotated.)

**Break into the following focus areas**

Image of a mixer/equalizer panel with three physical sliders, each on a Low – Mid – Maximum scale:

- **Scientist** (orange slider, set ~Mid)
- **Architect** (blue slider, set ~Mid/high)
- **Coach** (green slider, set ~Mid/high)

Faint overlay text near the sliders: Strategy, Product, Governance [partially illegible].

Caption: "Sliders move depending on company's AI maturity, what type of products it sells - and available skills"

Takeaway: the CAIO role decomposes into Scientist / Architect / Coach focus areas, dialed up or down per company.

---

### p07-img1.jpg — CAIO talk

**Each focus area has a range**

Three horizontal double-headed arrows (spectra):

- **Scientist** (orange): explorer ←→ creator
- **Architect** (blue): steward ←→ strategist/shaper
- **Coach** (green): inward ←→ outward

Caption: "And the scope of each slider also moves along a specturm" [sic — typo on slide for "spectrum"]

---

### p08-img1.jpg — CAIO talk

(Photo sideways; slide readable rotated.)

**The CAIO Equalizer** — 2×2 quadrant chart

- X-axis: ◀ AI RUNS THE BUSINESS … AI IS THE PRODUCT ▶
- Y-axis: ADVANCED / AI-NATIVE ▲ … ▼ EARLY IN THE AI JOURNEY
- Extra axis label along bottom of left quadrants: "Coach: inward → outward"

Quadrants (each with Sci / Arch / Coach dot-meters, ●○○ style):

- Top-left: **AI-mature enterprise** — Sci ●○○, Arch ●●○, Coach ●●○ [dot counts approximate]
- Top-right: **Software company · has AI product** — "sells an agent fabric · far along" — Sci ●●○, Arch ●●●, Coach ●●○
- Bottom-left: **Traditional enterprise · early** — Sci ○○○, Arch ●●○, Coach ●●●
- Bottom-right: **Software company · new to AI** — "foundational build" — Sci ●○○, Arch ●●○, Coach ●●○

Footnote (italic): "Maturity isn't company-wide — an org can be AI-native in one function, pre-literate in another. Plot your center of gravity."

---

### p09-img1.jpg — CAIO talk

**What I measure — a snapshot**

Subtitle: "You get what you measure — and what you measure depends on company type and AI maturity."

Three columns:

- **Company & workforce**
  - AI fluency of the workforce
  - AI builders across functions
  - Level of adoption (tasks → workflows → agentic employees)
  - AI tool availability
  - GEO visibility
- **Software products**
  - Build, extend, or partner
  - LLM-consumable docs
  - Products usable by agents
  - Agent-proof pricing
  - Dogfooding our stack
- **Market & ecosystem**
  - AI thought leadership
  - Analyst recognition
  - Customer adoption / cases
  - Community & OSS signal
  - ARR from AI products

---

### p10-img1.jpg — CAIO talk (closing)

Title (partially cropped at top): "…[CA]IO role is yours — and do you wa[nt it?]" [cropped]

Classic **Ikigai** Venn diagram — "A Japanese concept meaning 'a reason for being'":

- Four circles: What you LOVE / What the world NEEDS / What you can be PAID FOR / What you are GOOD AT
- Intersections: PASSION, MISSION, VOCATION, PROFESSION; center: **Ikigai**
- Edge annotations: "Satisfaction, but feeling of uselessness" · "Delight and fullness, but no wealth" · "Excitement and complacency, but sense of uncertainty" · "Comfortable, but feeling of emptiness"

Bottom of slide: **KEEP LEARNING**

---

### p12-img1.jpg — Addy Osmani (@addyosmani) — cognitive debt / agency talk

(Photo sideways.)

**The Agency Ladder – How much of the problem do you own?**

Pyramid, levels 1 (bottom, LEAST AGENCY) to 7 (top, MOST AGENCY):

| Lvl | Name | Quote / gloss |
|-----|------|---------------|
| 7 | DISCERN | "Found it — not worth fixing. Moving on." — the rare apex — knowing what NOT to do |
| 6 | RESOLVE | "Found it. Fixed it. Looping you in." — earn your way up to here |
| 5 | RECOMMEND | "…and here's the one I'd pick." — live here from day one |
| 4 | PROPOSE | "…and a few ways to fix it." |
| 3 | DIAGNOSE | "Here's the problem, and the cause." |
| 2 | EXECUTE | "Hand me the fix – I'll ship it." |
| 1 | FLAG | "There's a problem." — then walks away, leaving it for someone else |

Footer: @addyosmani

---

### p13-img1.jpg — Addy Osmani — same talk

(Photo sideways.)

# Orchestration **tax.**

> The diminishing returns and cognitive drain experienced when managing parallel AI agents at once.

Footer: @addyosmani

---

### p14-img1.jpg — Addy Osmani — same talk

(Photo sideways.)

# Cognitive **surrender.**

> When you blindly accept what AI gives you and stop critical thinking.

Stat: **73%** — "accepted the wrong answer when the AI was wrong, and felt more sure. Wharton, 1,372 people."

Footer: @addyosmani

---

### p15-img1.jpg — Addy Osmani — same talk (long-horizon agents)

(Photo sideways.)

Kicker: **LONG-HORIZON AGENTS**

# Delegation depth is now real

Horizontal bar chart (share of tasks delegated? — success/adoption rates by task length):

- **>30 min human-equivalent task — 80.6%** (yellow bar)
- **>1 hour human-equivalent task — 70.2%** (yellow bar)
- **>8 hours human-equivalent task — 25.6%** (blue bar)

Call-out box: **>60h** — "agent turns per day for p99 internal daily active users by June 2026"

Body text (partially occluded by audience): "When tasks become hours long and paral[lel], the scarce res[ource] is no long[er] … generation. It is answerable [informa]tion." — source line partially visible: "…Research … 2…" [illegible]

Takeaway: delegation to agents now routinely spans multi-hour tasks; the bottleneck shifts from generation to verification/answerability.

---

### p16-img1.jpg — Addy Osmani — same talk (matches attendee's typed note)

(Photo sideways.)

# Cognitive **debt.**

> The erosion of your understanding and memory around how to solve problems.

Stat: **17%** — "lower comprehension when you learn through AI-generated code, 50% vs 67%. Anthropic, 52 engineers."

(Note: attendee's typed note says "50% vs 57%", but the slide reads **50% vs 67%**.)

---

### p17-img1.jpg — Addy Osmani — same talk (agency loops)

(Photo sideways.)

Kicker: **WHAT "HIGH AGENCY" MEANS NOW**

# THE LOOP BOUNDARY IS EVIDENCE

Subtitle: "Agents run capability loops. Engineers own agency loops."

Two-loop diagram connected by an EVIDENCE boundary:

- **01 · AGENT INNER LOOP** — capability: do work, return evidence
  - INVESTIGATE — inspect, search, plan
  - IMPLEMENT — change, refactor, generate
  - TEST — run checks, compare results
  - REPORT — summarize what changed
- **BOUNDARY: EVIDENCE** — diff · tests · logs · why
- **02 · ENGINEER OUTER LOOP** — agency: decide what earns production trust
  - DECIDE — is this worth doing?
  - VERIFY — is the evidence enough?
  - APPROVE — ship, block, or redirect
  - OWN — carry the consequence
- Feedback arrow: "constraints and learning feed the next run"

Bottom text partially occluded: "The inner loop is capability. The [out]er loop [is agency?]…" [illegible]

---

### p18-img1.jpg — Addy Osmani — same talk

(Photo sideways.)

Kicker: **AUTOMATION MOVES THE FLOOR**

# NEW WORK IS REAL WORK

Subtitle: "The job is not to protect the old loop. It is to own the new one."

Diagram — three new work boxes feeding a central bar:

- **LOOP DESIGN** — what runs, when, and why
- **EVIDENCE DESIGN** — what proves it worked
- **BROWNFIELD CARE** — keep real systems healthy
- Central bar: **ENGINEERING MOVES UP A LEVEL** — own the loops, evidence, systems, and consequences
- Below: **automated task layer** — typing · boilerplate · first drafts · routine fixes · repeated checks
- Right-hand labels: "fewer keystrokes / **more surface area**" and a red box: **NOT LESS ENGINEERING** [surrounding small text occluded/illegible]

---

### p19-img1.jpg — Addy Osmani — same talk

(Photo sideways.)

Kicker: **THE RULE OPERATIONALIZED**

# Explain it or don't ship it.

> You cannot answer for what you cannot understand.

Footer: @addyosmani

---

### p21-img1.jpg — Ramp AI Index data slide (session near artificialanalysis.ai / arena.ai notes; ramp-branded slide, speaker unconfirmed)

(Photo sideways.)

**AI spend is getting closer to people spend**

Subtitle: "Median monthly spend on AI per employee vs. software engineer salaries"

Table/bar chart — **Median Monthly Spend**:

| Metric | Value |
|--------|-------|
| Software Engineer Salary | **$15.98K** (black bar) |
| **Monthly AI Spend per Employee** (highlighted in red box): | |
| — Top 1% of Firms | **$7.45K** [rendered on slide like "$745K"; scale of the bar and neighboring values indicate $7.45K] (yellow bar; red arrow drawn toward the salary bar) |
| — Top 10% of Firms | **$610.61** |
| — Median Firm | **$11.38** |

Source note: "Ramp AI Index, business spend data from Ramp. AI spend includes LLM subscriptions, coding agents, API tokens, and GPU cloud spend. Software engineer salary is the monthly median total compensation for a software engineer from levels.fyi. · Get the data" — Ramp logo bottom-left (rotated view).

Takeaway: at the top 1% of firms, per-employee AI spend is approaching half a software engineer's monthly compensation; the median firm still spends almost nothing (~$11/mo).

---

### p23-img1.jpg — Amplify Partners: The 2026 AI Engineering Report

Amplify "/A" logo top-left.

# 2026, Wrapped

Six stat cards:

- **Impact is overwhelmingly positive** — **97%** report a net-positive org effect — led by experimentation and faster shipping.
- **Image gen doubled; audio intent leads** — **36%** say image is working well, up from 18%; audio has the highest intent-to-adopt.
- **Cost is now a first-class constraint** — **76%** adjust AI usage ambition based on cost.
- **Open weights augment, not replace** — **94%** use closed models; many also use open-weight models.
- **Agents got write access** — **89%** of agents now write data – way up from last year.
- **Inference is the buy market** — Prompts, RAG, Evals are all more likely to stay in-house.

Footer: "Amplify · AI Engineering [Report]…" [partially illegible]
