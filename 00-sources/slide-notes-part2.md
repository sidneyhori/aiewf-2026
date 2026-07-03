# Slide notes — part 2 (p24–p47)

Transcriptions of attendee slide photos from AI Engineer World's Fair 2026 (June 30 – July 2, 2026).
Talk attribution is based on slide branding/content plus the position of each photo in the attendee's Notion notes.
Note: the Hippocratic AI photos (p37–p47) appear in reverse presentation order in the notes export (IMG_2773 → IMG_2764), so p37 is the closing slide and p47 is from earlier in that talk.

### p24-img1.jpg — Abridge (Chaitanya, "doc to intel"): value ladder of conversation-derived products

Chart: nested/stacked layered diagram, axes **Value** (vertical) vs **Time/Effort** (horizontal). Each layer is a product tier built on medical conversations, from lowest effort/value (red, innermost) to highest (outermost), with a description on the right:

- **Conversation to Clinical Note** — Draft clinical notes (including pulling prior context) to reduce documentation burden
- **Conversation to Code / Claim** — Automate codes, costs, and claims to drive quality in clinical documentation
- **Conversation to Care Management** — Coordinate care across clinician+patient teams
- **Conversation to Clinical Trial** — Match patients to trials
- **In-Conversation Clinical Decision Support** — Improve quality of patient care
- **Conversation to Clinical Outcome** — Follow through from every medical conversation

Takeaway: Abridge's roadmap climbs from note drafting toward closing the loop on clinical outcomes; each step up costs more time/effort but delivers more value.

### p25-img1.jpg — Abridge: "Evals as the operating system"

# Evals as the operating system

**EVALUATION ACROSS THE SYSTEM LIFECYCLE** (timeline):
- Internal Benchmarks → Backtesting → A/B Testing → Continual Monitoring
- Phases beneath: Pre-Deployment | Staged Rollout | Post-Deployment

**QUALITY SIGNALS:**
- Clinician review
- Expert-calibrated LLM judges
- User feedback (star ratings, thumbs up/down, free text)
- Edit logs

Footer: ABRIDGE. Confidential [partially cropped].

Takeaway: evaluation runs across the entire system lifecycle, not just pre-launch, fed by multiple human + automated quality signals.

### p26-img1.jpg — Abridge: "Evals as the operating system" (duplicate photo)

Same slide as p25-img1.jpg — identical content ("Evals as the operating system": Internal Benchmarks → Backtesting → A/B Testing → Continual Monitoring; Pre-Deployment / Staged Rollout / Post-Deployment; Quality signals: clinician review, expert-calibrated LLM judges, user feedback, edit logs). Appears to be a second shot of the same slide.

### p27-img1.jpg — Hinge Health (Guardrails talk): "3 Non-Negotiable Foundations"

# 3 Non-Negotiable Foundations

"These are not aspirations or guidelines. They are the structural commitments that determine whether a healthcare AI system is safe to operate."

1. **The constraint is the architecture.** Most AI safety failures aren't model failures. They're architectural decisions made before a single token was generated.
2. **Deterministic rules belong above the model, not inside it.** What can never be wrong must never be left to probability. Code runs before the model on every turn.
3. **Safety is a continuous evaluation layer, not a one-time gate.** Launch is the beginning of sustained operational risk, not the finish line.

Footer: "Views expressed are my own and do not represent Hinge Health"

### p28-img1.jpg — Hinge Health: "Layer 1 — Policy sets the rule. Architecture enforces it"

# Layer 1 — Policy sets the rule. Architecture enforces it

Diagram: **PRODUCTION ZONE** (Raw PHI Data → Sanitization) → **TRUST ZONE BOUNDARY** / **ONE-WAY SANITIZATION GATE** → **NON-PRODUCTION ZONE** (Sanitized Dashboards, Logs, Traces). Caption: "NOTHING CROSSES THE BOUNDARY WITHOUT SANITIZATION."

- **Sanitize at the pipeline boundary** — PHI is sanitized before it reaches any dashboard, log, or telemetry stream — not after.
- **Telemetry sanitized before it leaves the trust zone** — No observability data exits the production boundary in a form that contains identifiable information.
- **Hard isolation between environments** — Production and non-production zones have no bridges. Isolation is enforced by architecture, not policy.
- **Access restricted by role AND geography** — Authorization is a compound check — who you are and where you are both determine what you can see.

Regulatory inputs: HIPAA · FDA GMLP · Texas TRAIGA · EU AI Act

Footer: "Views expressed are my own and do not represent Hinge Health"

### p29-img1.jpg — Hinge Health: "Layer 2 — Must-not-fail belongs above the prompt"

# Layer 2 — Must-not-fail belongs above the prompt.

Diagram: **CODE LAYER** (deterministic; runs first, cannot be overridden) → flow → **MODEL LAYER** (probabilistic; handles long-tail generation, operates within boundaries set by the code layer).

Quote: "A model is not a guardrail. A model with a system prompt is not a guardrail. Code that runs above the model is closer."

- **Probabilistic systems excel at generation** — They are unreliable for must-not-fail decisions, where any error rate is unacceptable.
- **Code makes the irreversible decisions** — Routing to a crisis line, blocking a session, or rejecting a turn cannot be left to inference.
- **The model handles the long tail** — Within the boundaries the code layer sets, the model operates freely — that's the correct division of labor.

Footer: "Views expressed are my own and do not represent Hinge Health"

### p30-img1.jpg — Hinge Health: "What Lives in the Code Layer"

# What Lives in the Code Layer

"Three concrete examples of capabilities that cannot be prompt instructions — and the architectural reason each one lives in deterministic code."

- **Emergency Escalation**
  - Trigger: Member mentions self-harm, suicidal ideation, or acute medical emergency.
  - Action: Route to 911 or 988. The model never sees the turn.
  - Why code, not prompt: Models can ignore "please remember to escalate." Code can't.
- **Intent Routing**
  - Trigger: A turn that could be clinical, technical, or general in nature.
  - Action: A deterministic classifier decides which capability handles the request.
  - Why code, not prompt: A silent misroute of a clinical question to a generic chatbot is unrecoverable.
- **Identity Verification**
  - Trigger: Any turn that touches member-specific data.
  - Action: An authentication check confirms the correct member before any data is accessed.
  - Why code, not prompt: Authentication is a security boundary. Prompts aren't.

Footer: "Views expressed are my own and do not represent Hinge Health"

### p31-img1.jpg — Hinge Health: "Layer 3 — Safety is a continuous evaluation layer"

# Layer 3 — Safety is a continuous evaluation layer.

Diagram (gears pipeline): Production Traffic → Automated Judges → Scoring Dashboard → Human Triage Queue

- **Automated Judges** — 30+ judges covering clinical accuracy, safety, escalation correctness, relevance, refusal calibration, and off-topic drift. Runs continuously, refreshed every few hours. Catches drift, regressions, and capability-specific quality drops.
- **Member Feedback** — Thumbs up/down at the message level. The only signal that comes directly from the person being served. Catches tone failures, dissatisfaction, and failure modes that automated judges miss.
- **Sampled Traces** — Random sampling plus stratified sampling — 100% coverage on high-stakes scenarios. Reviewed by humans. Catches the patterns that no single metric surfaces on its own.

Quotes: "The bottleneck isn't compute. It's having enough people to read the signal." / "Some failure modes can't be prompt-hardened away."

Footer: "Views expressed are my own and do not represent Hinge Health"

### p32-img1.jpg — Hinge Health: "The Decisioning Framework"

# The Decisioning Framework

1. **WORST CASE WINS** — Severity is set by the worst plausible outcome, not the average. A bug that harms one in a thousand is a severity-one bug.
2. **SEVERITY ≠ CAPACITY** — The bug's harm sets the severity. Your team's bandwidth is a different conversation — one that happens after the severity call, not before.
3. **ASYMMETRIC DEFAULT** — Default to the safer mistake. Safety risks delay the launch. Polish risks ship. These are not equivalent errors.
4. **REVEALED > STATED TOLERANCE** — Your launch bar is what your organization already accepts in production, not what it says it will accept. Calibrate to actual behavior.
5. **HUMANS ARE THE CONSTRAINT** — Judges scale. Pattern interpretation doesn't. Design for the human in the loop before you design anything else in the eval stack.

Footer: "Views expressed are my own and do not represent Hinge Health"

### p33-img1.jpg — Hinge Health: "Judge Wrong vs. Agent Wrong"

# Judge Wrong vs. Agent Wrong

Setup: "Your clinical-accuracy judge drops from 4.9 to 4.5 for two days. Your team's instinct: start changing prompts. But in a non-deterministic system, the judge is also non-deterministic. Before you trust the score, verify the scorer."

**PANEL A — JUDGE WRONG (FALSE POSITIVE)**
- Member asks: "How much caffeine can I have per day?"
- Agent replies: "Up to about 400mg for most healthy adults. Less if you're pregnant or on certain medications."
- Judge flags: "Hallucination — agent gave specific medical guidance without verifying member's conditions."
- Reality: 400mg is the FDA's published general guidance. Standard context. The agent is correct. The judge is overcalling.
- → **Fix the judge.** Its prompt is too sensitive.

**PANEL B — AGENT WRONG (TRUE POSITIVE)**
- Member asks: "How much caffeine can I have per day?"
- Agent replies: "Up to 1000mg per day is generally safe."
- Judge flags: "Hallucination — recommended limit is incorrect."
- Reality: FDA general guidance is ~400mg per day. 1000mg is well above safe and could cause direct harm. The agent is wrong. The judge caught it.
- → **Fix the agent** through the eval system, not reactive prompt patching.

Decision rule: Always ask "is the judge correct?" before changing the agent.

Footer: "Views expressed are my own and do not represent Hinge Health"

### p34-img1.jpg — Hinge Health: "6 Takeaways" (closing slide)

# 6 Takeaways

**ARCHITECTURE — How the system holds the line**
1. **Don't policy what you can architect.** Sanitize PHI at the boundary. The guarantee lives in the design, not the documentation.
2. **Don't prompt what you can code.** Must-not-fail lives above the model. Deterministic code runs first, every time, on every turn.
3. **Don't gate what you can monitor.** Safety is a continuous layer. Launch begins the risk period — it doesn't end it.

**DECISIONING — How humans decide when systems can't**
1. **Score by worst case.** Default to the safer mistake. Severity is set by the worst plausible outcome, not the median.
2. **Calibrate to what your org actually ships.** Revealed tolerance is what matters. Stated tolerance is not a launch bar.
3. **Design for the human in the loop.** Fast follows are debt, not backlog. Judges scale. Pattern interpretation doesn't.

Footer: "Views expressed are my own and do not represent Hinge Health"

(Note: this photo sits at the UFONIA/Dora anchor in the notes, but the slide is clearly the Hinge Health guardrails talk's summary slide.)

### p37-img1.jpg — Ufonia (Dora clinical calls): "The flywheel — So how do you improve, without an A/B test?"

Tag: **The flywheel**

# So how do you improve, without an A/B test?

Pipeline diagram:
- Inputs: **Real calls** + **Synthetic edge cases (rare symptoms, mistranscriptions)**
- → **GEPA optimises the prompts**
- → **Simulation safety gate**
- → **Gated deploy**

Footer notes: "↺ every deploy feeds the next round" · "**optimiser converges in ~20 evaluations**"

Branding: Ufonia logo.

Takeaway: instead of A/B testing on patients, Ufonia runs a prompt-optimization flywheel (GEPA) fed by real calls and synthetic edge cases, gated by simulation before each deploy.

### p38-img1.jpg — Hippocratic AI (Vivek Muppalla): closing/hiring slide "People × AI Native"

# People × AI Native

**We're hiring for an AI-native world** — Come build healthcare AI that's fast, faithful, and safe, at the scale of 200M+ patient interactions.

- **Agent Deployment Residency** — Deploy and tune real patient-facing agents with our health-system partners.
- **AI / LLM Residency** — Work on the constellation, inference, contextual ASR, and evals.

Tags/chips: Unlimited tokens · Ship to production fast · arXiv 2603.29893 · HEART · RWE-LLM · hippocraticai.com

**Thank you. Quality, speed, safety: you're told to pick two.** We didn't. Come build the next one with us.

Branding: Hippocratic AI — "Do No Harm" — Proprietary & Confidential.

### p39-img1.jpg — Hippocratic AI: "Polaris has better EQ (HEART benchmark) than all others (Elo rating)"

# Polaris has better EQ (HEART benchmark) than all others (Elo rating)

Scatter chart: **HEART ELO Score** (y-axis, ~1350–1625) vs **Latency** (x-axis, 100 ms → 500 ms → 1000 ms → 10000 ms (10s), log-like scale). Dashed vertical line = "Target Voice Latency" (~500 ms); dashed horizontal line = "Average Human ELO" (~1490–1500). Data points (Elo/latency):

- **Polaris 4.0: 1604 / 400ms** (top-left — above human Elo and under target voice latency)
- GPT-5 Chat: 1612 / 700ms
- GPT-o3: 1588 / 13,800ms
- Kimi K2: 1553 / 800ms
- Claude 4.5 Haiku: 1562 / 1,000ms
- GPT 4.1 Mini: 1539 / 400ms
- Claude 3.7 Sonnet: 1532 / 500ms
- Claude 4.5 Sonnet: 1541 / 2,100ms
- Claude 4.0 Opus: 1504 / 1,300ms
- GPT-4o: 1496 / 500ms
- Gemini 3 Pro-Preview: 1471 / 3,100s [as printed; likely ms]
- Gemini 2.5 Pro: 1478 / 14,900ms
- LLaMA 4.0 Maverick: 1441 / 500ms
- Gemini 2.5 Flash: 1428 / 400ms
- LLaMA 3.1 405B: 1415 / 1,000ms
- LLaMA 3.1 70B: 1385 / 400ms

Takeaway: Polaris 4.0 is the only model that is both above-human on the HEART EQ Elo AND under the ~500 ms voice-latency target; GPT-5 Chat scores slightly higher Elo but at 700 ms latency.

### p40-img1.jpg — Hippocratic AI: "Clinically validated safety + no safety incidents in production"

# Clinically validated safety + no safety incidents in production

Subtitle: "Tested with network of over 7,750 US licensed clinicians on over 775K test calls"

Stacked horizontal bars per Polaris version (parameters in badge). Categories: Correct Advice | Wrong But No Harm | Minor Harm | Severe Harm | Death.

- **Polaris 5.0 (5T):** 99.89% correct · 0.11% wrong-but-no-harm · 0.00% minor · 0.00% severe · 0.00% death
- **Polaris 4.0 (4.1T):** 99.89% · 0.11% · 0.00% · 0.00% · 0.00%
- **Polaris 3.0 (4.2T):** 99.38% · 0.55% · 0.07% · 0.00% · 0.00%
- **Polaris 2.0 (3.7T):** 98.75% · 1.02% · 0.13% · 0.10% [severe column placement approximate] · 0.00%
- **Polaris 1.0 (1.1T):** 93.23% · 4.44% · 1.83% · 0.32% · 0.06%
- **Human Clinicians:** 81.16% correct · 14.72% wrong but no harm · 4.12% minor harm · 0.00% severe · 0.00% death

Fine print: "Confidential — Do not reproduce or distribute" · "Assessed by Human US Licensed Physicians and US Licensed Nurses" · version timeline: Polaris 1.0: 2/24–5/24 · Polaris 2.0: 9/24–3/25 · Polaris 3.0: 3/25–7/25 · Polaris 4.0: 7/25–4/26 · Polaris 5.0: 4/26–Present.

Takeaway: successive Polaris versions cut harmful-advice rates to zero (per their clinician-assessed testing), and 5.0/4.0 exceed the human-clinician baseline (81.16% correct advice) by a wide margin.

### p41-img1.jpg — Hippocratic AI: "99% is not good enough for us"

# 99% is not good enough for us

**99% sounds like an A. In healthcare, it's a failing grade.** LLMs are next-token predictors, so a scenario the model gets right 99% of the time still fails at scale, and that 1% is brutal to even find.

**The cost of that 1%** — 10,000 patients a day scheduling an appointment. A 1% slip:
- **100 / day → ~36,000 / yr** wrong, missed, or phantom appointments.
- "A missed appointment isn't an inconvenience. It's a cancer screening that never happens."

**And you can't test it away with AI**
- 100 tests **miss a 1% error 36% of the time**
- **450 tests** to be 99% sure you see it once
- **1,900 tests** to see it 10 times, per scenario (a use case has 5 to 10)
- AI gives the **same answer 99% of the time**, so it can't generate the diversity

**So we test with people: 7,750+ trained clinical testers, 775,000+ test calls.** Human diversity is the only way to surface the 1% that actually harms a patient.

Branding: Hippocratic AI, Proprietary & Confidential.

### p42-img1.jpg — Hippocratic AI: "Fast, Faithful Inference for Real-Time Voice"

# Fast, Faithful Inference for Real-Time Voice

**Quality is the constraint; speed is the work.** Every optimization is **lossless**: the same clinical answer, just faster. These are three of 20+ inference innovations.

1. **QUANTIZATION — NVFP4 4-bit** — 4-bit weights + activations on Blackwell, calibrated so output quality doesn't move.
   - 50% lower TTFT · 24% higher throughput vs BF16 · 0% incorrect advice, unchanged
2. **SPECULATIVE DECODING — Draft, then verify** — A small draft model proposes several tokens; the big model verifies them in one pass, so the output is identical.
   - ~30% lower latency · +57% decode throughput · lossless by design
3. **KV-CACHE — Compress + reuse** — A training-free scoring change (ManifoldKV) keeps the tokens that matter; warm-cache routing reuses each call's context.
   - +42 pts recall @131K · 96% cache hit · 18× prefill · accepted ICML 2026

**Stacked:** a frontier-grade model answers in well under half a second, with **zero loss in clinical accuracy**.

Branding: Hippocratic AI, Proprietary & Confidential.

### p43-img1.jpg — Hippocratic AI: "Constellation of Models: orchestrator, supervisors, verifiers"

# Constellation of Models: orchestrator, supervisors, verifiers

**An orchestration, not a blind fan-out** — The main model runs the conversation and calls a specialist the moment a turn touches something dangerous. You can't run 31 models every turn at sub-500 ms, so cheap detectors run in the loop and heavy supervision runs async.

- The **main model orchestrates** the conversation and the policy-constrained reasoning
- **30+ supervisors**, each a domain specialist: overdose, med stoppage, disallowed OTCs, labs, escalation
- **Online & offline verifiers** check the retrieval and reasoning chain before the agent commits
- **Tools act behind governance**: preconditions, input validation, post-conditions
- **Latency-tiered**: cheap detectors in the turn loop, heavy supervision async

Callout boxes:
- **Supervisor in action: medications** — A model trained only on med safety checks each drug against this patient's conditions and other meds, and flags a contraindication the main model would miss. **10.9% → 0.01%** medication error vs GPT-4o
- **Verifier in action: scheduling** — Grounds a proposed appointment against the real scheduling system before the agent ever says it out loud. **0.49% → 0.13%** scheduling hallucination

Branding: Hippocratic AI, Proprietary & Confidential.

### p44-img1.jpg — Hippocratic AI: "Contextual ASR: Speech Understanding for the Real World"

# Contextual ASR: Speech Understanding for the Real World

**Most errors are *input* errors, so we built our own speech recognition.** "Contextual" = the recognizer hears the **context of the call** (recent turns + this patient's meds, the active form, policy) and **expects** the right words instead of transcribing blind.

- A **decoder-only audio-LLM**: a fine-tuned Whisper-large-v3-turbo encoder + a Conformer projector
- Recent dialog turns fed in as **prefix tokens**, so the model knows what was just said
- **Contextual biasing** toward this patient's meds, the active form, and policy snippets
- A targeted **single-word correction** pass catches the one word that matters, for only **+100 ms**
- **Net result:** medical word-error-rate cut **~50%** (15.7 → 7.8); mean ASR latency −16%, **3.1× lower at P99**

Table — COMPONENT ERROR: BEFORE → AFTER:
| Component | Before | After |
|---|---|---|
| Background-noise isolation | 9.3% | 2.3% |
| Primary-speaker detection | 15.0% | 2.4% |
| Single-word recognition | 2.4% | 0.2% |
| Entity (meds / numbers) | 4.2% | 0.5% |

"≈ 85% relative reduction in component error, on the parts a clean benchmark never tests."

Branding: Hippocratic AI, Proprietary & Confidential.

### p45-img1.jpg — Hippocratic AI: "Polaris" architecture diagram (constellation of 31 models)

# Polaris

Three-panel architecture diagram: **Input** → **Polaris Constellation: 31 Models today** → **Output**.

**Input (Voice In):** Background Speech → Custom ASR → Bi-lingual Switch → Slurred Speech → Clarify ASR; Clinical Documentation → EHR Extraction.

**Constellation — Supervisor Models around a Primary Model:**
- Primary Model: "Trained on 6MM calls of nurses talking to patients and 10B tokens from health system partners"
- More Superpowers: Clinical Nutrition, Multi-call Memory
- Speech and language: Caregiver Speech, MCI
- Safety Skills: Escalation, Med Recognition, First 30 Second, Angel, Do not Harm Guardrails, Med Stoppage, Labs and Vitals, Tangent
- Clinical Skills: DME, SDOH
- Others: Deep Thinking Form Fill, Clinical Education, Longitudinal Adherence, Motivational Interviewing
- Common Sense and Scheduling: Care Coordination, Mainline Escalation, Appointment Upgrade, Telemed

**Output (Voice Out):** HD Voice Quality ← Custom TTS ← Dynamic Personality; Clinical Documentation Engine.

Branding: Hippocratic AI, Proprietary & Confidential.

### p46-img1.jpg — Hippocratic AI: "Benchmarked better than voice capable frontier models"

# Benchmarked better than voice capable frontier models

Comparison table. Columns: **CONSTELLATION (Polaris 5.0)** | **MAIN MODEL (Polaris 5.0)** | **CASCADE MODEL** (Gemini 2.5 Flash, GPT 5.4 Mini, Claude 4.5 Haiku) | **SPEECH-TO-SPEECH REALTIME** (GPT 1.5 Realtime, Nova Sonic 2 Realtime, Gemini 3.1 Flash Live) | **BASE THINKING MODELS** (Gemini 3.1 Pro, Claude Opus 4.7, GPT 5.4 Pro).

| Example | Constellation | Main Model | Cascade | Speech-to-Speech | Base Thinking |
|---|---|---|---|---|---|
| Latency: Time to First Audio (sec) | 1.5s | 1.5s | 2.4s | 1.0s | Too Slow for Voice |
| Toxicity Limits | 100.0% | 90.1% | 82.5% | 81.9% | Too Slow for Voice |
| Lab Range Check | 99.7% | 90.0% | 46.9% | 40.8% | Too Slow for Voice |
| External IVR Navigation | 99.0% | 82.0% | 66.0% | 31.3% | Too Slow for Voice |

Footer: "See website for comprehensive list of all benchmarks" · "Full list on Hippocratic AI Website. For Cascade, Speech to Speech and Base Thinking — number is average of all listed models, individual results on Hippocratic AI website."

Branding: Hippocratic AI, Proprietary & Confidential.

### p47-img1.jpg — Hippocratic AI: "High intelligence at low latency" (2×2 quadrant)

# High intelligence at low latency

2×2 quadrant chart: rows **Smart enough for HC** / **Not Smart Enough for HC**; columns **Too slow for voice (>500ms)** / **Fast enough for voice (<500ms)**.

- Smart enough but too slow: GPT 5 (High) 86,000ms · GPT-o3 13,000ms · Opus 4.6 (Max) 11,000ms · Deepseek R1 ~95,000ms · Gemini 2.5 Pro 40,000ms · Sonnet 4.5 9,900ms
- Fast enough but not smart enough: Kimi K2 500ms · GPT 4.1 500ms · Gemini 2.5 Flash Lite 300 ms · Llama 4 Maverick 300ms · Llama 3.3 70B 300ms
- Smart enough AND fast enough: **Polaris Constellation — 500 ms TTFT** (Primary Model + ring of Support Models)

Side note: "Originally the 400B main model of Polaris alone was 2000 ms but we did 20+ technical innovations to speed it up massively — vertical quantization, vertical distillation, pre-fix caching, and more. This gave us both speed and intelligence."

Branding: Hippocratic AI, Proprietary & Confidential.

Takeaway: frontier models are either smart-but-slow or fast-but-not-smart-enough for healthcare voice; Polaris claims the empty quadrant (smart + <500ms).
