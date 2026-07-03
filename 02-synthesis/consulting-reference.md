# AIEWF 2026 — Consulting Reference

Structured for reuse in client engagements. Every claim traces to a talk (timestamped stream link), a slide transcription (`00-sources/slide-notes-part*.md`), or the attendee's notes. Healthcare talks (Abridge, Hinge Health, Ufonia, Hippocratic) were **not livestreamed** — slides + attendee notes are the only sources.

Streams: Day 1 [Software Factories](https://www.youtube.com/watch?v=htM02KMNZnk) · Day 2 [Autoresearch](https://www.youtube.com/watch?v=4sX_He5c4sI) · Day 4 [Harness Engineering](https://www.youtube.com/watch?v=I2cbIws9j10).

---

## 1. Frameworks catalogue

### Loops & operating models

**swyx's loop stack** — swyx, AI Engineer / Latent Space ([D1 t=50s](https://www.youtube.com/watch?v=htM02KMNZnk&t=50s); "Loopcraft" essay). AI engineering as a stack of while-loops: token → chat → tools → goals → automations/cron → software factories. Go *up* a loop for productivity/scaling inference, *down* a loop for reliability and bug-fixing; the core skill is knowing which level you're blocked on. *Use in engagements when:* orienting a client team on where their AI effort sits and whether their current problem is a "move up" or "move down" problem.

**Bottleneck migration: tokens → compute → attention** — Peter Steinberger, OpenClaw/OpenAI ([D1 t=2880s](https://www.youtube.com/watch?v=htM02KMNZnk&t=2880s)). Each bottleneck was bought away except the last: attention can't be purchased, so the skill is deciding where to spend it. His loop recipe: persistent context + delegation + triggers; one manager agent, workers spawned per task, human reviews once at the end. *Use when:* a client thinks their AI problem is a procurement problem (more tokens/GPUs) when it's actually a workflow/attention-design problem.

**Control loops for codebases** — Kyle Mistele, HumanLayer ([D1 t=24420s](https://www.youtube.com/watch?v=htM02KMNZnk&t=24420s)). Borrow control theory: sensor (deterministic where possible, e.g. ast-grep) → set point → controller (deterministic selection — "never send an agent to do deterministic code's job") → actuator (agent + skill + hand-written golden patterns). Add a disturbance dampener (baseline violations tracked; PRs may not add any) and flow control (loop halts if its last PR is unreviewed). *Use when:* designing incremental agentic migrations/refactors in brownfield, regulated, or team-owned codebases.

**Osmani's Agency Ladder + loop-boundary-as-evidence + cognitive debt** — Addy Osmani ([D2 t=28020s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=28020s); slides p12–p19). (a) Agency Ladder, 7 levels: Flag → Execute → Diagnose → Propose → Recommend → Resolve → Discern — "live at Recommend from day one"; Discern (knowing what not to do) is the apex. (b) The loop boundary is evidence: agent inner loop (investigate/implement/test/report) hands diff·tests·logs·why across an evidence boundary to the engineer outer loop (decide/verify/approve/own). (c) Named failure modes: cognitive debt (erosion of understanding; Anthropic 52-engineer study, 17% lower comprehension, 50% vs 67%), cognitive surrender (Wharton: 73% of 1,372 accepted wrong AI answers and felt more sure), orchestration tax (managing parallel agents drains non-parallelisable attention). Rule: "explain it or don't ship it." *Use when:* setting a client's human-in-the-loop policy, review standards, and role definitions for AI-heavy teams.

**Route-the-change-to-the-proof table** — Alex Volkov, @altryne / ThursdAI (Faros session; slide p04). Five verification routes keyed to change type: **READ** (high blast radius — auth, money, permissions, irreversible data: inspect critical paths yourself) · **DECOMPOSE** (diff too big: split into atomic PRs) · **VERIFY** (behaviour can prove correctness: tests, traces, evals, shadow mode) · **SEPARATE** (builder wrote the proof: independent grader, different model, different criteria) · **ENGINEER** (mistake should never need human attention again: rails, observability, rollback). Companion maxim: "if the builder grades itself, you didn't remove review — you hid it." *Use when:* building a client's AI-code review policy; it's a one-slide governance artefact.

**Tessl patterns: dark factory, conductor/orchestrator, solo/shared/multiplayer** — Patrick Debois ([tessl.io/patterns](https://tessl.io/patterns/); attendee notes only — not livestreamed). A pattern catalogue for agentic engineering along three axes: human role (developer → conductor → orchestrator), system maturity (harness → loop → dark factory), and collaboration mode (solo → shared → multiplayer). *Use when:* maturity-mapping a client org and sequencing its next step; also the attendee's open question — extending these patterns beyond code to knowledge work.

### Factory & platform architecture

**Warp's factory primitives** — Zach Lloyd, Warp ([D1 t=17730s](https://www.youtube.com/watch?v=htM02KMNZnk&t=17730s); slide p02; [demo repo](https://github.com/warpdotdev-demos/cloud-factory-demo)). Four layers: **Surfaces** (terminal, web dashboard, integrations, CLI/API/SDK, mobile) → **Agent Control Plane** (configuration: skills/model/harness/environments/tools/permissions/memory; orchestration: smart routing, rules; administration: cost controls, governance, evals) → **Agent Execution** (hosted or self-hosted; multi-harness — Warp agent, Claude Code, Codex; multi-agent — orchestrator/validator/builder) → **Agent Data Plane** (artifacts, skills, memory, knowledge bases, rules). Pipeline: inputs → triage → product spec → tech spec → implementation → agent-then-human review → computer-use verification → CI/CD → monitoring → back to inputs. Plus **skill loops**: observer agents watch skill performance and improve skills for the next run. *Use when:* a client asks "what does a software factory actually consist of?" — this is the reference architecture, and the buy-vs-build line (build the simple loop, buy the control/data plane).

**Factory's agnostic / autonomous / always-improving + validation contracts** — Tereza Tížková, Factory ([D1 t=7810s](https://www.youtube.com/watch?v=htM02KMNZnk&t=7810s)). Three pillars: agnostic (meet orgs in Slack/GitHub; model-agnostic routing that saves ~25%), autonomous (missions: orchestrator writes conditions; workers run in sequence with fresh context; **validators judge code they didn't write against a validation contract written before any code** — a scrutiny validator plus a user-testing validator clicking the app in a VM; validation ≈ 40% of a mission), always-improving (agent-readiness/codebase-hygiene framework, plugins, auto-updating docs). Also the **deferred context engine** (below). *Use when:* designing enterprise agent rollouts — the pre-written validation contract and the readiness audit are directly reusable engagement deliverables.

**Deferred / progressive context disclosure** — Factory ([D1 t=7810s](https://www.youtube.com/watch?v=htM02KMNZnk&t=7810s)); corroborated by Salesforce's 100-tool-trap data ([D4 t=17880s](https://www.youtube.com/watch?v=I2cbIws9j10&t=17880s), semantic routing) and Philipp Schmid's "build to delete" ([D4 t=24899s](https://www.youtube.com/watch?v=I2cbIws9j10&t=24899s)). Show agents a short tool list with short descriptions; load full schemas only when needed — nothing removed, just hidden. Factory: 50%+ token savings at scale. Fat-agent baseline: 741 tools ≈ 127K tokens per request and 13.6% correct tool choice; a semantic router holds ~83% at any catalogue size. *Use when:* any client whose agents carry >20 tools or multiple MCP servers; usually the cheapest accuracy win available.

**Thin agents on a smarter substrate (ontology semantic layer)** — Emil Eifrem, Neo4j ([D4 t=5912s](https://www.youtube.com/watch?v=I2cbIws9j10&t=5912s)). Business ontology + technical ontology + the mapping between them + runtime execution traces that feed source selection — so every agent shares discoverable, governed, self-improving data wiring instead of per-agent hand-wiring. *Use when:* enterprise clients building their 3rd+ agent on the same data estate.

**MCP vs CLI vs skills rubric** — Nikita Kothari, Salesforce ([D4 t=8339s](https://www.youtube.com/watch?v=I2cbIws9j10&t=8339s)). CLI = screwdriver (direct, reproducible, composable); MCP = USB-C hub (shared services, server-side tenant isolation, OAuth); skill = runbook (ordered steps, scoped tools). Route by: who else needs this / which failure mode matters / how tight is context. Golden rule: **enforce isolation in infrastructure, never in prompts**. *Use when:* clients debate agent-integration architecture; converts a religious argument into a decision table.

**"Agents are just files"** — Philipp Schmid, Google DeepMind ([D4 t=24899s](https://www.youtube.com/watch?v=I2cbIws9j10&t=24899s)). Same agent built three ways (raw Python → framework → remote agent + agents.md/skills); each round deletes code. What remains yours: instructions, skills, and **the evals**. Evidence: Cursor replaced ~12K lines of orchestration TypeScript with ~200 lines of markdown; Vercel removed 80% of tools and got better accuracy. Heuristic: "if your harness is getting more complex as the model improves, you are over-engineering your harness." *Use when:* a client's platform team is building elaborate orchestration the next model release will obsolete.

**The log is the agent** — Ehsan, Amnara ([D4 t=24410s](https://www.youtube.com/watch?v=I2cbIws9j10&t=24410s)). Agent identity = the append-only event log (every input, output, tool call, permission, failure); model, tools, and loop are disposable readers/appenders; context, UI, audit, and compaction are projections. *Use when:* designing agent reliability/audit requirements — pairs with Chronicle (below) and regulated-industry traceability asks.

**Replayability, not determinism (Chronicle)** — Tisha Chawla & Susheem Koul ([D1 t=5830s](https://www.youtube.com/watch?v=htM02KMNZnk&t=5830s)). Temperature 0 is not even bitwise deterministic (floating point, batch invariance, MoE routing); the right question is "how do I debug a run I can't reproduce?" Record input/output at each node boundary (+ model & code version) → replay the exact failure offline with zero model calls → deterministic CI. *Use when:* a client says "we can't debug our agent" or asks for deterministic LLMs; reframes the requirement into an achievable observability design.

### Knowledge, memory & optimisation

**Intrinsic / extrinsic / learned knowledge** — Pablo Castro, Microsoft ([D1 t=660s](https://www.youtube.com/watch?v=htM02KMNZnk&t=660s)). Agent knowledge taxonomy: intrinsic (in the weights), extrinsic (RAG evolved to company-wide ambient grounding + agentic retrieval that reflects before returning; every knowledge base an MCP server), learned (Agent Optimizer: generate evals from traces, hill-climb agent configs GEPA-style, apply the winner). *Use when:* structuring a client's "where should this knowledge live?" conversation — weights vs retrieval vs learning loop.

**Memory as a write–manage–read control loop + ranked recall** — Stefania Druga, Sakana AI ([D2 t=10260s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=10260s)). Memory is a harness control loop, not a database. Findings: within-context tasks — memory adds cost, no capability; beyond context — a ranked-recall *decision ledger* beats vector RAG, gating, and even an oracle (models ignore un-forced memory). Treat recall policy (what to store, how to rank, what survives sessions) as a first-class metric. *Use when:* a client wants to buy a memory product; run this decision first.

**The company brain: library + librarian** — Garry Tan, YC ([D4 t=28678s](https://www.youtube.com/watch?v=I2cbIws9j10&t=28678s); G-Brain, MIT-licensed). Working memory framing: an agent holds ~1M tokens ("three Harry Potter books"); the company is a library, so the product is *who decides which three books are open*. Memory needs hygiene: provenance on every fact, contradiction checks, a pruning librarian. Org-chart mapping: skill file = employee, resolver table = org chart, filing rules = compliance, trigger evals = performance reviews. Discipline: "never do one-off work — skillify it; if you have to ask twice, you failed." *Use when:* selling/scoping knowledge-management-for-agents engagements; the org-chart mapping lands with executives.

**GEPA / reflective optimisation ("optimize anything")** — Lakshya Agrawal, UC Berkeley/DSPy ([D2 t=20070s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=20070s)). Replace scalar RL rewards with textual reflection over full rollout traces + Pareto candidate pools. One reflection round on 3 data points beat GRPO after 25K rollouts. Anything writable as text and scorable is optimisable: prompts, harnesses, kernels, schedulers, skills (GSkill). Flywheel for subjective tasks: annotate ~50 traces → optimise a judge prompt → judge optimises the agent. *Use when:* a client wants fine-tuning; GEPA-style prompt/harness optimisation is often 10–100x cheaper to try first (Databricks: GPT-OSS-120B beating Opus at 90x lower cost; Ufonia uses it under a safety gate).

**DSPy: AI programs as functions (three languages of specification)** — Maxime Rivest & Isaac Miller ([D4 t=3254s](https://www.youtube.com/watch?v=I2cbIws9j10&t=3254s)). Fix the input/output contract (signature); prompts/models/agents become swappable internals. Full specification needs three languages: natural-language instructions (*what should happen*), code constraints (*what must happen* — true even with AGI), examples/evals (*what good looks like*). Shopify: 550x cheaper holding evals constant. *Use when:* clients hard-code prompts into products; the contract framing future-proofs against model churn.

**Tokens should have jobs** — Katelyn Lesse & Angela Jiang, Anthropic ([D4 t=7011s](https://www.youtube.com/watch?v=I2cbIws9j10&t=7011s)). Tokens aren't fungible: at a fixed 600K-token budget, executor-only scored 76% vs 89% with an adviser; grader and dreamer (reflection-to-memory) strategies similar. For must-be-perfect outputs, advise/grade reach a guaranteed-correct answer with far fewer expected tokens than re-running an executor (~1.8M). Choose the job mix by objective: token efficiency → adviser; reliability → grader/dreamer. *Use when:* a client's answer to quality problems is "upgrade the model" — reallocate the budget instead.

### Verification & evals

**Sonar's Agent-Centric Development Cycle (AC/DC): Guide → Verify → Solve** — Tariq Shaukat, Sonar ([D2 t=2160s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=2160s)). Guide (context + constraints: architecture maps, approved dependencies — >30% token reduction per problem); Verify (zero-trust, multi-layered: algorithmic + agentic, different models than the builder — customers report 44% fewer AI-derived outages); Solve/maintain (clean code compounds — fewer tokens for the next agent). Three loops: in-agentic-loop, CI, maintenance; one bank: 92% issue reduction. *Use when:* enterprise SDLC engagements; the "verification designed-in, not bolted-on" storyline with numbers.

**Greptile's three code-validation questions** — Daksh Gupta ([D1 t=11080s](https://www.youtube.com/watch?v=htM02KMNZnk&t=11080s)). Does the change violate the user contract? Does it increase the future propensity of a violation? Does it fulfil the author's intent? Implemented as agent review + blast-radius analysis beyond the diff + sandboxed browser agents trying to break the running code. Premise: at 25%+ vibe-coded PRs and 1,000-commit/month power users, human review and big test suites don't scale — validation replaces review. *Use when:* defining what a client's AI code-review layer must actually check.

**Meta's eval pyramid** — Nishant Gupta, Meta Superintelligence Labs ([D2 t=8160s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=8160s)). Benchmarks (model capability; limited operational value) → scenario-based evals (simulated workflows; task completion, tool correctness, planning quality, resource usage; scenario-driven not prompt-driven) → production telemetry (the richest eval data). Think SRE, not researcher: reliability is the north star; accuracy is an input; humans calibrate the pipelines. Evaluation is "an always-running service, not a testing phase". *Use when:* a client equates "we ran MMLU/SWE-bench" with evaluated; this is the upgrade path.

**Evals as the operating system + value ladder** — Abridge (Chaitanya; slides p24–p26; not livestreamed). Evaluation across the lifecycle: internal benchmarks → backtesting → A/B testing → continual monitoring, spanning pre-deployment / staged rollout / post-deployment; quality signals: clinician review, expert-calibrated LLM judges, user feedback, edit logs. Value ladder: conversation→note → code/claim → care management → clinical trial → in-conversation decision support → clinical outcome — each rung costs more effort and returns more value. *Use when:* roadmapping any vertical AI product: sequence the value ladder, and make evals the OS from rung one.

**Hinge Health's three-layer guardrail architecture + judge-wrong-vs-agent-wrong + decisioning framework** — Hinge Health (slides p27–p34; not livestreamed). Layer 1: policy sets the rule, architecture enforces it (one-way PHI sanitisation gate; hard environment isolation; role+geography access). Layer 2: must-not-fail lives *above* the prompt — deterministic code runs first on every turn (emergency escalation to 911/988 where "the model never sees the turn"; deterministic intent routing; identity verification). Layer 3: safety as a continuous eval layer (30+ judges refreshed every few hours; member feedback; sampled traces with 100% coverage of high-stakes scenarios). Triage rule: **before you trust the score, verify the scorer** — judge-wrong (fix the judge's over-sensitive prompt) vs agent-wrong (fix the agent through the eval system, not reactive prompt patching). Decisioning: worst case wins · severity ≠ capacity · asymmetric default (safety risks delay launch; polish risks ship) · revealed > stated tolerance · humans are the constraint. *Use when:* any regulated/high-stakes deployment; the six-takeaways slide ("don't policy what you can architect; don't prompt what you can code; don't gate what you can monitor") is a ready-made client artefact.

**Hippocratic's constellation of models** — Vivek Muppalla, Hippocratic AI (slides p38–p47; not livestreamed; arXiv 2603.29893). Polaris = 31 models: a primary conversation model (trained on 6M nurse–patient calls + 10B partner tokens) orchestrating 30+ domain-specialist supervisors (overdose, med stoppage, labs, escalation…) and online/offline verifiers, latency-tiered — cheap detectors in the sub-500ms turn loop, heavy supervision async. "An orchestration, not a blind fan-out." Results: medication error 10.9%→0.01% vs GPT-4o; scheduling hallucination 0.49%→0.13%; plus contextual ASR (dialog-aware, patient-med-biased recognition; medical WER 15.7→7.8) and 20+ lossless inference optimisations. *Use when:* a client needs high-stakes voice/real-time agents — the specialist-supervisor + latency-tiering pattern is the transferable design.

**Ufonia's simulation flywheel** — Ufonia/Dora (slide p37 + attendee notes; not livestreamed). How to improve without A/B testing on patients: real calls + synthetic edge cases (rare symptoms, mistranscriptions) → GEPA optimises prompts → simulation safety gate (Patbot patient-simulator, BehvJudge, 240 dialogues, Gemini 2.5 Pro) → gated deploy; every deploy feeds the next round; optimiser converges in ~20 evaluations. *Use when:* any client whose users can't be experimented on (health, finance, legal) — simulation-gated optimisation is the pattern.

**Provably safe agents (plans as proof-carrying code)** — Erik Meijer ([D1 t=28270s](https://www.youtube.com/watch?v=htM02KMNZnk&t=28270s)). Don't let the LLM execute its loop: have it emit the plan as a program (free monad), then statically analyse (taint analysis defeats the lethal trifecta) and formally prove it safe before a trusted executor runs it. *Use when:* clients with formal-assurance requirements (safety-critical, financial infrastructure) ask what "beyond guardrails" looks like.

**Deterministic enforcement, probabilistic judgment (PostHog Warlock)** — Sarah Sanders, PostHog ([D4 t=20062s](https://www.youtube.com/watch?v=I2cbIws9j10&t=20062s)). "If it isn't enforced deterministically, it is not enforced. Prompts are not security rules." Yara-based deterministic scanner blocks first; the LLM is a post-hoc triage *adviser* only, and fails closed. Scan content at both ends of your own supply chain (skill build time and use time). "Attacks compose, code review doesn't." *Use when:* securing any command-running agent; also the cleanest articulation of where LLMs may and may not sit in a security stack (mirrors Hinge Layer 2).

### Org & strategy

**CAIO Scientist / Architect / Coach equalizer** — CAIO talk (slides p06–p10; not livestreamed). The Chief AI Officer role as three sliders — Scientist (explorer↔creator), Architect (steward↔strategist), Coach (inward↔outward) — set by AI maturity and whether AI runs the business or is the product; 2×2 quadrant (AI-mature enterprise / software co with AI product / traditional early enterprise / software co new to AI) with different slider profiles; measurement snapshot across workforce (fluency, builders, adoption ladder: tasks→workflows→agentic employees), products (LLM-consumable docs, agent-usable products, agent-proof pricing), and market (thought leadership, ARR from AI). "Maturity isn't company-wide — plot your centre of gravity." *Use when:* CAIO/AI-leadership search and role-design engagements; also as an org AI-maturity diagnostic.

**Notion's model-agnostic playbook ("your supplier is your competitor")** — Sarah Sachs ([D1 t=20880s](https://www.youtube.com/watch?v=htM02KMNZnk&t=20880s)). Build for multi-model (invest in cache-preserving mid-thread switching); evaluate cost-per-capability-per-second on whole trajectories; switch fast and often; trade evals/early access instead of giant commits ("the discount is never worth the lost optionality"); use open weights as price pressure; CPUs for deterministic work. AI maturity ladder: thought partner → assistant → teammates → critical workflow ("88% can't get past assistant"). *Use when:* AI vendor negotiation and procurement strategy for any non-lab company.

**Value maxing & task archetypes** — OpenAI ([D1 t=1710s](https://www.youtube.com/watch?v=htM02KMNZnk&t=1710s)) + Artificial Analysis ([D2 t=29120s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=29120s)). Value maxing vs token maxing: optimise cost, speed, and cloud parallelism, not raw usage. AA's decision framework: **no-ceiling tasks** (smarter is always better; pay along the Pareto frontier) vs **ceiling tasks** (find minimum sufficient intelligence, take the cheapest model to its left); estimate agentic costs from **cache-hit prices**. *Use when:* model-selection and AI-budget engagements; "intelligence vs cost-per-task is the most important chart for understanding AI in 2026."

**Hiring employable agents / orchestration control plane** — Howie Liu, Hyperagent ([D4 t=29884s](https://www.youtube.com/watch?v=I2cbIws9j10&t=29884s)). Form-factor spectrum: completions → chat → agents → "claws" (always-on, heartbeat-driven, self-unblocking) → orchestrated fleets. Humans own policies, decisions, and gates on high-impact actions; agents report upward like team members and must learn per-interaction (memories, skill updates), not per-fine-tune. *Use when:* clients moving from chat assistants to always-on agents need the governance/UX shape.

---

## 2. Stats & benchmarks bank

⚠ = source conflict, resolution noted.

### Adoption & economics

| Stat | Source |
|---|---|
| 7,000+ attendees, 18 tracks (Day 1 count; Day 4 wrap said "40 tracks"); 2024 ~2,000, 2025 ~6,000 | swyx, D1 keynote |
| 95% of respondents use agents (≈2x YoY); 89% of agent users' agents can write data (52% last year) | Amplify 2026 survey (n=1,048), D4 |
| 94% use closed models; 45% open-weight; >90% of open users also use closed; open-vs-closed top-3 criterion for only 5% | Amplify 2026 |
| 76% adjust AI ambition on cost; cost is #2 production monitoring item; 87% multi-model; >50% of orgs standardising on fewer tools | Amplify 2026 |
| 97% net-positive org impact; >9 in 10 report negative downstream effects (led by skill/codebase-understanding erosion); 81% role-blurring; >⅓ of teams have non-developers shipping | Amplify 2026 |
| Image gen usage 18% → 36% YoY; audio intent-to-adopt 56% (from 37%) | Amplify 2026 |
| Median monthly AI spend per employee: top 1% of firms **$7.45K**, top 10% $610.61, median firm **$11.38**; median SWE monthly comp $15.98K ⚠ slide artefact renders "$745K"; bar scale confirms $7.45K. Arena quoted the same figure as ~$7.4K | Ramp AI Index slide (p21); Arena keynote |
| Token prices per fixed intelligence fall 5–10x/year; agentic evals cost $20+/task; cache discounts 80–99% (typically ~90%); open-weights lag frontier 3–9 months (3-year pattern) | Artificial Analysis, D2 closing |
| Arena: 10M monthly visitors, 700M conversations, $100M annualised revenue 8 months after eval-product launch; 1M+ agentic traces in month one; 50M+ lines of agent-written code; Fable 5 #1 (+14% vs model average), ~$10/session | Arena (Wei-Lin Chiang), D2 closing |
| OpenAI Codex: agent share of output tokens ~100% internal, >60% across orgs; ~90%+ adoption even in finance/legal | Arena keynote citing OpenAI data |
| YC W25: ~25% of batch with 95%+ AI-generated codebases — fastest-growing, most profitable batch ever; 94 YC companies >$100M revenue; Emergent: 9-figure ARR in 8 months, 15 people at $15M ARR | Garry Tan, D4 |
| ~60%+ of code at Anthropic is model-written | Mike Krieger fireside, D4 |
| ~80% of new code added to GitHub is machine-generated (human training data tapped out) | Benoit Schillings, Google DeepMind, D2 |
| GPT-5.6 Luna: $1/M input, $6/M output; GPT-5.6 on Cerebras: 750 tok/s (ships next month); model cadence ~every 6 weeks | OpenAI keynote, D1 |
| Factory model routing saves ~25% (conservative); deferred context engine saves 50%+ tokens at scale | Factory, D1 |
| Antigravity OS-kernel stunt: 93 sub-agents, 12 hours, 15K requests, 2B tokens, <$1,000 (runs Doom) | Kevin Hou, Google, D1 |
| Warp OSS: 60K+ GitHub stars, 800K+ active developers | Zach Lloyd, D1 |
| MiniMax apps: 300M+ people, ~200 countries, 1M+ companies ⚠ M3 params: ~400B/20B active (Song) vs 428B/23B (Wolf) — same fireside; treat as ~400B/~20B | MiniMax fireside, D1 |
| Ralph-style loops ≈ "$10.42/hour of engineering" | Huntley, Loops Debate, D4 |

### Code quality & delivery

| Stat | Source |
|---|---|
| Fully vibe-coded PRs: <1% → **>25%** of >1M PRs/month in one year (Dec 2025 = ticket-to-PR turning point) | Greptile, D1 |
| Revert rates: Codex ~1/1,000 · Devin ~3.5/1,000 · humans ~2.5/1,000; review rounds to mergeable: Devin 2.1, humans 2.2, Codex 2.5; humans more likely to produce P0 errors than Devin/Codex/Claude | Greptile, D1 |
| Failure patterns differ: Claude 1.5x more SQL-injection errors than people; Devin auth bypasses half as likely; N+1 queries far more common from Cursor | Greptile, D1 (Day 2 MC recap garbled this as "3x auth-bypass" — use the talk's numbers) |
| AI velocity boost of 3–5x dissipates within ~3 months as quality/complexity debt grows | Carnegie Mellon study via Sonar, D2 |
| Verification designed-in: AI-derived production outages 44% less frequent; guided context >30% token reduction; one bank 92% issue reduction | Sonar, D2 |
| METR: coding agents complete ~16–18-hour human tasks at **50%** success; at 80% accuracy the horizon drops to ~3.5 hours | Sonar citing METR, D2 |
| ~96% of engineers distrust AI code; only ~half always verify before committing | Sonar 2026 survey via Osmani, D2 |
| Since January's mass adoption: PR review quality down, more PRs merged unreviewed, incidents up, bugs per developer up | Faros AI "Acceleration Whiplash" report via Horthy, D1 (PDF in attendee notes) |
| Cognitive debt: **17% lower comprehension** learning through AI-generated code, 50% vs **67%** (Anthropic, 52 engineers) ⚠ attendee's typed note says "57%" — **slide wins (67%)** | Osmani slide p16 |
| Cognitive surrender: **73%** accepted the wrong answer when AI was wrong and felt more sure (Wharton, 1,372 people) | Osmani slide p14 |
| Delegation depth: >30-min tasks 80.6%, >1-hour 70.2%, >8-hour 25.6%; >60h agent turns/day for p99 internal DAUs by June 2026 | Osmani slide p15 |
| 741 tools ≈ 127K tokens of schemas/request; correct tool pick: ~78% @10 tools → 13.6% @741; semantic router ~83% flat | Salesforce + Protica talks, D4 |
| Cursor: ~12,000 lines of orchestration TypeScript → ~200 lines of markdown; Vercel: removed 80% of tools, better accuracy; Vercel file-system agent ~doubled eval score | Philipp Schmid, D4; Andrew Qu, D4 |

### Agent capability & autoresearch

| Stat | Source |
|---|---|
| Tokens-have-jobs: fixed 600K budget — execute 76% vs advise 89%; at 100%-accuracy bar, execute passes ~42% of runs vs ~75% for complex strategies; execute needs ~1.8M expected tokens to a perfect answer | Anthropic, D4 |
| GEPA: 1 reflection round on 3 data points ≈ 2x GRPO's gains after 25,000 rollouts; AMD NPU 4.25%→30.52% prompt-only; ARC-AGI (Gemini Flash) 32.5%→89.5% via evolved harness; GSkill 24%→93%→100% (transferred, halving tokens); Databricks GPT-OSS-120B > Opus at 90x lower cost; Shopify 550x cheaper (DSPy) | GEPA/DSPy talks, D2/D4 |
| Weco Aiden: 7 leaderboard records (best human 3) in 22 days, ~1,300 experiments on one H100 node, ≤4% of compute → ~15% of records; H-index 10 vs best human 7; 28% submission hit rate (~6x community) | Weco, D2 |
| Prime Intellect speedruns: agents beat human nanoGPT records (humans ~2,990 steps; Claude −50–60, Codex −20 more) but produced **no novel optimizers**; Codex burned ~1B tokens, compacted ~20x/hour; Claude idled ~⅓ of time declaring records unbeatable | Prime Intellect, D2 |
| Recursive: nanochat 0.93→0.91 bits/byte in 1–2 days with novel mechanisms; nanoGPT speedrun beaten by >2s; CUDA kernel leaderboard beaten across categories (NVIDIA-verified) | Richard Socher, D2 |
| Kernel autoresearch: bare-metal tricks +~25% over virtualised cloud; combined stack ~3x inference speedup; ~80% of loop proposals are bad; reward hacking is the biggest problem | Tejas Bhakta, D2 |
| Homa vs TCP: p99 short-message latency >1ms (TCP) vs <100µs (Homa) — ~13x; long messages ~2x better | John Ousterhout, D4 |
| Arize: 100M+ evals/month; average team ~12 eval jobs, top teams 3,800+ evaluators | Arize, D2 |
| Memory: ranked-recall ledger wins across 68 questions/multiple seeds on X-bench long-horizon (answer at step 124, question at step 500), ≥ oracle | Druga, Sakana AI, D2 |

### Healthcare safety (slides only — not livestreamed)

| Stat | Source |
|---|---|
| Polaris 5.0: 99.89% correct advice, 0.11% wrong-no-harm, 0.00% minor/severe/death — vs human clinicians 81.16% correct, 4.12% minor harm; tested by 7,750+ US licensed clinicians over 775K+ test calls | Hippocratic slide p40 |
| Medication error 10.9% → 0.01% vs GPT-4o (specialist supervisor); scheduling hallucination 0.49% → 0.13% (verifier) | Hippocratic slide p43 |
| The 1% maths: 10K patients/day × 1% slip = 100/day ≈ 36,000/yr wrong appointments; 100 tests miss a 1% error 36% of the time; 450 tests to be 99% sure of seeing it once; 1,900 to see it 10x | Hippocratic slide p41 |
| Contextual ASR: medical WER 15.7 → 7.8 (~50% cut); P99 latency 3.1x lower; component errors ~85% relative reduction; constellation vs cascade/S2S on lab-range checks: 99.7% vs 46.9%/40.8% | Hippocratic slides p44/p46 |
| Polaris constellation: 31 models, sub-500ms TTFT (main model alone was 2,000ms before 20+ lossless optimisations: NVFP4 quantisation −50% TTFT, speculative decoding −30% latency, ManifoldKV +42pts recall @131K, 96% cache hit) | Hippocratic slides p42/p45/p47 |
| HEART EQ Elo: Polaris 4.0 = 1604 @400ms — only model above human Elo (~1490) *and* under the 500ms voice target (GPT-5 Chat 1612 but @700ms) | Hippocratic slide p39 |
| Ufonia Dora: 200K automated clinical calls (UK & US); simulation gate: 240 dialogues, Patbot + BehvJudge on Gemini 2.5 Pro; GEPA converges in ~20 evaluations | Ufonia slide p37 + attendee notes |
| Hinge Health: 30+ automated judges refreshed every few hours; 100% sampled-trace coverage on high-stakes scenarios | Hinge slide p31 |

---

## 3. Vendor & tool landscape

| Category | Name | What it does | Notable claim |
|---|---|---|---|
| **Harnesses / coding agents** | Codex (OpenAI) | App/CLI/cloud agent + open-source harness & app server | Same stack OpenAI uses internally; harness used in post-training; subscriptions work in third-party tools |
| | Claude Code / Fable (Anthropic) | Coding harness + "mythos-class" model (launched Day 2) | Removed 80% of its own system prompt; #1 on Arena (+14%) and AA Intelligence Index v4.1 |
| | ZCode (Z.ai) | New harness for GLM-5.2, BYOK, all frontier models | Launched on stage Day 1 |
| | Antigravity (Google) | Agent manager + IDE + CLI; /teamwork dynamic sub-agent teams; sidecars; generative UI | 93-sub-agent OS kernel running Doom for <$1,000 |
| | Cursor / Composer 2.5 | AI IDE + own model (full pre-train next) | Most popular model in Cursor; SpaceX/Colossus training partnership |
| | Warp | Open-source agentic dev environment + public factory (build.warp.dev) | 800K+ active developers; factory-primitives reference architecture |
| | OpenClaw (Steinberger) | Open personal-agent gateway + nodes; "claw" pattern origin | "The Ferrari" (Garry Tan); manager-agent loops |
| | Conductor (conductor.build) | Desktop manager for teams of coding agents; cloud sandboxes; real-time collaboration | "Orchestras, not factories" |
| | AgentCraft / MCP-UI | RTS-game-style agent orchestrator; creator also of MCP Apps | Files-as-runes map; "lower the floor" for non-engineers |
| **Factory platforms** | Factory | Enterprise software factory (missions, validators, routing, deferred context) | In production at EY, Adobe; validation ≈ 40% of missions |
| | HumanLayer | AI IDE + collaboration platform; factory building blocks | "Figma for Claude Code collaboration"; better verifiers coming |
| | Hyperagent (Airtable) | Hosted always-on "employable agents" with sandbox VMs, memory, multi-model | $1,000 credit offer; attendee's open question: enterprise Hermes replacement? |
| | Eve (Vercel, eve.dev) | "Next.js for agents" — file-system-convention framework (skills/, tools/, channels/) | D0 rebuilt as instructions + a few skills; ~20 internal agents |
| **Evals / observability** | Arize | Evals platform; Signal = agent-as-a-judge on traces, can open fix PRs | 100M+ evals/month |
| | W&B Weave / Arya | Trace logging + autonomous research agent (also iOS) | 200+ self-run experiments; "tasks and evals are the new CI" |
| | Arena (arena.ai) | Real-world agent leaderboard from 1M+ traces; causal RCT on agent components | $100M annualised revenue in 8 months |
| | Artificial Analysis | Independent benchmarks: Intelligence Index v4.1, AA Briefcase, cost-per-task | "Start with the cache-hit price" |
| | Sonar (+ Vortex) | Enterprise verification: guide/verify/solve, algorithmic + agentic | 44% fewer AI-derived outages |
| | Greptile | Full-context AI PR review + sandbox validation | >1M PRs/month; the vibe-code quality dataset |
| | Chronicle (PoC) | @boundary node recording → offline deterministic replay of agent runs | "Record the run, not the packets" |
| | Sentry | Error monitoring (loop-sceptic viewpoint) | "Most large AI companies still use Sentry to catch simple bugs" |
| **Memory / context** | G-Brain (Garry Tan, MIT OSS) | "Postgres for agents" — company-brain retrieval layer (library + librarian) | Tan's personal brain: ~220K pages |
| | Polygraph (trypolygraph.com) | Meta-harness: unified dependency graph across all repos + transferable session memory | "The illusion of one big codebase"; ~300 repos + thousands of OSS deps |
| | Neo4j | Ontology-based semantic layer for thin agents on shared data substrate | Fortune 20 bank pattern |
| | Oracle 26AI + agent-memory SDK | Multi-model DB (JSON/graph/vector/relational/blockchain) as memory substrate | "Git records the code, not human intent" |
| | Starlite Search | Outcome-weighted retrieval ("utility score"), runtime-learning memory | tau-bench 66→76% (80% with skills) |
| | Turbopuffer | Object-storage-first vector/full-text search | Cut Cursor's vector bill 95% |
| **Durable execution / infra** | Restate | Durable agent runs: journal replay, virtual objects, signals, cancellation | ~45ms p99 for a 10-step workflow |
| | Resonate | Durable-execution spec (durable promise + durable task); agents synthesise servers from spec | "The prompt is a platform"; NATS/Synadia partner build |
| | Homa (Stanford/Ousterhout) | Clean-slate data-centre transport for small-message AI workloads | ~13x p99 improvement vs TCP; Linux kernel module |
| | Amazon Bedrock AgentCore + Strands | Managed agent runtime/memory/identity, à la carte; agents as JSON config | "Maybe 80% of agent development is kind of solved" |
| **Open models** | GLM-5.2 (Z.ai) | Open-weight coding/agentic frontier model + coding plan | "Between Opus 4.7 and 4.8" on hardest benchmarks; #1 open on AA |
| | MiniMax M3 | ~400B/~20B-active open model; 1M context (MiniMax Sparse Attention); natively multimodal | MSA designed by an intern; unusually cheap |
| | Kimi K2.7 (Moonshot) | Open model; step-function speedrun breakthroughs, token-efficient | Cursor's previous base model; "first to outperform 5.2" (Sachs) |
| | GPT-OSS-120B / DeepSeek V4 Flash / Qwen | Workhorse open models | Databricks GEPA case (90x); Druga's local rig |
| **Security / auth** | auth.md (WorkOS, open spec) | Agent registration/discovery spec on OAuth family (ID-JAG tokens) | "Make something agents want"; Cloudflare + Firecrawl demos |
| | PostHog Warlock | Deterministic Yara content scanner for agent I/O; LLM as fail-closed triage adviser | "Prompts are not security rules" |
| | Snyk | Agentic security track sponsor | "Secure by default" as the unsolved problem |
| | Loophole (OSS) | Adversarial agents stress-test codified rule systems (morals, constitutions, contracts) | Senate simulator hill-climbs bill text |
| **Healthcare** | Abridge | Medical-conversation platform climbing note→outcome value ladder | Evals as the operating system |
| | Hinge Health | MSK care agent with 3-layer deterministic guardrail architecture | "Don't prompt what you can code" |
| | Ufonia (Dora) | Automated clinical calls | 200K calls; simulation-gated GEPA flywheel |
| | Hippocratic AI (Polaris) | Constellation of 31 models for patient-facing voice | 99.89% correct vs 81.16% human baseline; 775K clinician test calls |
| **Docs / work surfaces** | Notion | System-of-record with multi-vendor agent orchestration; auto model routes ~75% of traffic | "AI Switzerland"; "your supplier is your competitor" |
| | Common.io | Multiplayer markdown editor for humans + agents | Won the $50K AIE Startup Battlefield |
| | Nori Agentic | HTML-native deck/doc/video generation from company data | "It's not the model, it's the medium" |
| **Optimisation** | GEPA / DSPy / GSkill | Reflective prompt/harness/skill optimisation; signatures | optimize_anything; DSPy 4 flex + qualitative learning |
| | Weco (AIDE/Aiden) | Multi-agent autoresearch execution engine | #1 contributor in OpenAI's hiring challenge |
| | Prime Intellect | Open RSI benchmark (speedruns), Verifiers/Prime RL libraries | "RSI should happen in the open" |

---

## 4. Client-conversation talking points

1. **"Verifiers are king."** Generation is commoditised; the defensible asset is your definition of "done" — evals, validation contracts, judges. Your eval set is your loss function *and* your moat (Sonar; Weco).
2. **A quarter of enterprise PRs are now fully vibe-coded — and they're statistically as good as human PRs, but they fail differently.** Governance must target failure *patterns* (SQL injection, N+1), not AI-vs-human quotas (Greptile, >1M PRs/month).
3. **Token prices fall 5–10x a year; your bill still goes up.** Agentic tasks cost $20+; budget on cost-per-task at cache-hit prices, and split your workload into ceiling vs no-ceiling tasks before choosing models (Artificial Analysis).
4. **Don't prompt what you can code.** Must-not-fail decisions live in deterministic code above the model — the pattern healthcare (Hinge, Hippocratic) and security (PostHog) independently converged on. "If it isn't enforced deterministically, it is not enforced."
5. **If the builder grades itself, you didn't remove review — you hid it.** Separate the grader: different model, different criteria; route each change to the proof it needs (Volkov; Factory's validators).
6. **The lights-off factory has a structural flaw, not a tooling gap:** RL rewards can verify "tests pass" but not maintainability, whose cost function plays out over months. Keep pre-planning and code reading in the loop; plan for 2–3x today, not 100x (Horthy; Faros data).
7. **Cognitive debt is measurable:** 17% lower comprehension learning through AI-generated code, and 73% of people accept wrong AI answers *with increased confidence*. The control is an evidence boundary and "explain it or don't ship it" — not less delegation (Osmani).
8. **Open weights are your negotiating leverage even if you never deploy them.** The gap to frontier has been 3–9 months for three years; 45% of teams already use open models to augment closed ones (AA; Amplify; Notion's "your supplier is your competitor").
9. **Before buying a memory product: if the task fits in context, memory adds cost, not capability.** Past the context boundary, an engineered recall policy beats vector RAG — and beats an oracle (Sakana AI).
10. **Tokens should have jobs.** At the same 600K budget, adding an adviser lifted accuracy 76%→89%; allocation beats escalation to a pricier model (Anthropic).
11. **You can't A/B test on patients — or customers in any regulated flow.** The pattern: real traffic + synthetic edge cases → automated prompt optimisation → simulation safety gate → gated deploy (Ufonia; converges in ~20 evaluations).
12. **AI spend is becoming headcount-shaped:** top-1% firms already spend $7.45K/employee/month on AI — approaching half a software engineer's compensation — while the median firm spends $11. The gap is the consulting opportunity (Ramp AI Index).
13. **The org chart is becoming markdown:** skill file = employee, resolver table = org chart, trigger evals = performance reviews. The discipline that compounds is "never do one-off work — skillify it" (Garry Tan).

---

## 5. Open questions to track

**From the attendee's own notes:**
1. **Dark-factory patterns applied to knowledge work** — Debois' catalogue (harness → loop → dark factory; solo/shared/multiplayer; conductor/orchestrator) is code-centric; which patterns transfer to legal, finance, ops workflows where verification is weaker? (Amazon AGI Lab's perception agents — verify rendered output when there's no unit test — is one candidate answer.)
2. **Hyperagent as an enterprise Hermes/OpenClaw replacement?** — It offers the governed, hosted version of the always-on claw pattern (sandbox VMs, memory, multi-model, orchestration control plane). Watch: pricing at fleet scale, extensibility vs a self-hosted OpenClaw, and whether "claw" governance survives enterprise security review.

**From the corpus:**
3. **Can maintainability become a verifiable reward?** Horthy's credit-assignment gap vs the new benchmarks (SWE Marathon, DeepSuite, Frontier Code) and Cursor's textual-feedback RL — whoever closes this unblocks the lights-off factory.
4. **How much harness survives the next model?** Schmid's "build to delete" and Holtz's "the labs will bake it in" vs Gavrilescu's "system distillation is the moat" — which client investments in loops/skills/recipes hold value across model releases?
5. **Attention engineering as a discipline** — Osmani's orchestration tax and Steinberger's "can't buy more attention": does a measurable practice emerge (control planes, triage skills, evidence design), and what does it cost per engineer?
6. **Recursive self-improvement in the open** — Prime Intellect's third-party benchmark (agents beat records but produce no novel ideas yet) vs lab claims; Socher's stricter RSI definition. Material for any "is RSI near?" client question.
7. **Agent registration & identity** — auth.md, ID-JAG, x402 payments, per-commit signature chains (Livingstone: "git allows one signer per commit — that must change"). Enterprises will need an agent-identity position within 12 months.
8. **Cost-per-task trajectory** — do falling token prices ever outrun rising task ambition? AA's $20+/task and Ramp's power-law adoption suggest budget governance (routing, caching, token jobs) stays a durable service line.
9. **Memory standardisation** — decision ledgers (Druga), company brains (G-Brain), graph substrates (Neo4j, Polygraph), DB-native (Oracle), logs-as-identity (Amnara): no winner yet; "recall policy as a first-class metric" is the evaluation lens.
10. **The healthcare playbook's export path** — constellation-of-specialists + deterministic layer + simulation gates delivered clinician-beating safety numbers; which other verticals (finance ops, insurance, utilities) will pay for the same architecture, and what's the minimum viable version?
