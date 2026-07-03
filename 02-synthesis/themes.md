# AIEWF 2026 — Cross-Cutting Themes

AI Engineer World's Fair 2026, Moscone West SF, June 29 – July 2, 2026. ~7,000 attendees, 18–40 tracks (swyx cited 18 on Day 1; the Day 4 wrap cited 40).

Sources: Day 1 main stage ("Software Factories", [stream](https://www.youtube.com/watch?v=htM02KMNZnk)), Day 2 main stage ("Autoresearch", [stream](https://www.youtube.com/watch?v=4sX_He5c4sI)), Day 4 ("Harness Engineering", [stream](https://www.youtube.com/watch?v=I2cbIws9j10)), plus slide transcriptions and attendee notes for sessions not livestreamed (all four healthcare talks, the CAIO talk, Patrick Debois, Alex Volkov, Uber).

---

## 1. Loops are the organising abstraction of AI engineering

**Thesis.** The field converged on "the loop" — an agent that plans, executes, and grades its own work against a goal — as the unit of design, from a single tool call up to the software factory. The AI engineer's core skill is choosing which loop level to work at, and when to move up (leverage) or down (reliability).

**Evidence.**
- swyx, "The Highest Loop" ([t=50s](https://www.youtube.com/watch?v=htM02KMNZnk&t=50s)): the stack token → chat → tools → goals → automations → software factories; "it's literally just a stack of while loops"; the conference itself as "the loop that makes loops".
- Peter Steinberger (OpenClaw/OpenAI, [t=2880s](https://www.youtube.com/watch?v=htM02KMNZnk&t=2880s)): "persistent context, delegation, and triggers. There's your loop"; "the future is not 20 terminals, it's better loops".
- Kyle Mistele (HumanLayer, [t=24420s](https://www.youtube.com/watch?v=htM02KMNZnk&t=24420s)): loops as control theory — sensor / set point / controller / actuator, with disturbance dampening and flow control (max one open PR per loop).
- Roland Gavrilescu (Introspection, ex-xAI, [t=23404s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=23404s)): "the loop is the product, system distillation is the moat, value of work per watt is the score"; models were effectively trained for OODA loops.
- Alex Volkov (Faros session; slide): "Loops TLDR" — Discover Task → Plan → Execute → Verify ↺, "an agent that loops, grades its own work against a goal with less human intervention".
- Addy Osmani (closing keynote Day 2, [t=28020s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=28020s)): agents run the inner (capability) loop; engineers own the outer (agency) loop; the boundary is evidence.
- Geoffrey Huntley (Great Loops Debate, [t=13197s](https://www.youtube.com/watch?v=I2cbIws9j10&t=13197s)): loop engineering = encoding your domain as back-pressure (pre-commit hooks, static analysers, simulators) "so the loop can't close until it satisfies your requirements".

**Tensions.** The Great Loops Debate ended in an audience vote too close to call. Huntley/Livingstone: loops are inevitable and verifiable ("the train's left the station"); Horthy/Greg (Sentry): "the hype is outrunning the discipline" — semantic verification is the bottleneck, looping non-deterministic verification compounds error, and nobody has shown lights-out review working. Volkov's counter-slogan: "if the builder grades itself, you didn't remove review — you hid it." Charlie Holtz's heuristic: if a loop workflow works for everyone (e.g. Ralph), the labs will bake it in — only invest custom loop effort where you have real alpha. Anthropic's loop/batch/goal commands were cited in the debate as exactly that absorption happening.

**Numbers.** Huntley: loops ≈ "$10.42/hour" of engineering; he hasn't hand-written code in 2.5 years. Horthy's dumb-zone guidance: keep hard problems under ~60–100K tokens of context.

---

## 2. Software factories went from meme to production reality — and drew an organised backlash

**Thesis.** One year after the Ralph Loop, fully agentic SDLCs run in production at enterprises — but the strongest talks of the conference were the dissents: the factory metaphor is contested (orchestras, conductors), and the lights-off factory has a failure mode no harness can fix.

**Evidence for.**
- Ally Howe (MC intro, [t=510s](https://www.youtube.com/watch?v=htM02KMNZnk&t=510s)): five advances since Ralph (vision, tools, context/memory, reasoning, AI security) make this "the single largest inflection point for software factories… no longer a vision for the future".
- Tereza Tížková (Factory, [t=7810s](https://www.youtube.com/watch?v=htM02KMNZnk&t=7810s)): whole-lifecycle autonomy in production at EY and Adobe; missions running 16 hours to weeks; validators judging against contracts written before any code; "generating code is the easy part".
- Zach Lloyd (Warp, [t=17730s](https://www.youtube.com/watch?v=htM02KMNZnk&t=17730s)): factory loops will be table stakes like CI/CD; build.warp.dev runs the OSS project's factory in public; "you're not just building the product — you're building the thing that builds the product".
- Daksh Gupta (Greptile, [t=11080s](https://www.youtube.com/watch?v=htM02KMNZnk&t=11080s)): fully vibe-coded PRs went from <1% to >25% of >1M PRs/month reviewed in one year, and are statistically about as good as human PRs; December 2025 (ticket-to-PR autonomous models) was the turning point.
- Attendee notes: Uber's internal factory (custom model gateway + MCP gateway + context graph + dev pods + agent skills + AI assistant); Atlassian "all in code platform"; Every's compounding-engineering plugin.
- Theo Browne ([t=27712s](https://www.youtube.com/watch?v=I2cbIws9j10&t=27712s)): the Mythos "orchestration era" makes custom factories unnecessary — "just prompt it to go a little further"; every ambition tier dropped a level (startup → side project → markdown file).

**The backlash.**
- Charlie Holtz (Conductor, [t=9620s](https://www.youtube.com/watch?v=htM02KMNZnk&t=9620s)): "Orchestras, not factories" — "we tried this 10 years ago with 'feature factories' and it just doesn't work"; keep humans in flow; create slop-free zones (human-review-required migrations, hand-crafted CLAUDE.mds).
- Dex Horthy (HumanLayer, [t=27190s](https://www.youtube.com/watch?v=htM02KMNZnk&t=27190s)): "Harness engineering is not enough" — lights-off factories fail because RL rewards ("tests pass") cannot encode maintainability; "the cost function of bad architecture is measured in months and years" — a credit-assignment gap. HumanLayer tried full lights-off in July 2025 and got burned. Fix: structured pre-planning (product → architecture → program design → vertical slices) and keep reading the code.
- Patrick Debois (not livestreamed; attendee notes + [tessl.io/patterns](https://tessl.io/patterns/)): names the "dark factory" pattern explicitly and situates it in a maturity progression (developer → conductor → orchestrator; harness → loop → dark factory; solo → shared → multiplayer) — a pattern catalogue rather than an endorsement.
- Faros AI "Acceleration Whiplash" report (cited by Horthy; PDF in attendee notes): since January's mass adoption — PR review quality down, PRs merged with no review, incidents up, bugs per developer up.
- Greg (Sentry, Loops Debate): economic viability unanswered — "what's a good budget for an engineer — $10K, $100K, $1M a month in tokens?"; most large AI companies still use Sentry to catch simple bugs.

**Numbers.** Greptile revert rates: Codex ~1/1,000, Devin ~3.5/1,000, humans ~2.5/1,000 — but failure patterns differ (Claude 1.5x more SQL-injection errors than people; N+1 queries far more common from Cursor). Carnegie Mellon (via Sonar): the 3–5x AI velocity boost dissipates within ~3 months as quality debt accrues.

---

## 3. The bottleneck migrated: tokens → compute → attention (and upstream to elicitation)

**Thesis.** Generation is no longer scarce. The binding constraints are now human attention (which cannot be scaled by buying more) and, upstream, getting the right requirements out of people at all.

**Evidence.**
- Peter Steinberger ([t=2880s](https://www.youtube.com/watch?v=htM02KMNZnk&t=2880s)): the canonical statement — tokens ("fixed that by joining OpenAI"), then compute (test boxes), now attention: "unlike tokens or compute, I can't simply add more of it. The most important skill today is deciding where to spend it."
- Addy Osmani (slides + [t=28020s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=28020s)): "orchestration tax — the diminishing returns and cognitive drain of managing parallel AI agents"; "your cognitive bandwidth does not parallelize — design your attention like a system". Slide: "when tasks become hours long and parallel, the scarce resource is no longer generation. It is answerable information."
- Ido Salomon (AgentCraft, [t=19590s](https://www.youtube.com/watch?v=htM02KMNZnk&t=19590s)): "we are the bottleneck" — visibility/review/burnout; RTS-game UI as an attention-routing answer.
- Bakh (Visual Labs, [t=10980s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=10980s)): "you can't prompt the room" — requirements elicitation is the new bottleneck; 17 of 21 hackathon agent ideas abandoned for creating no business value.
- Mike Krieger (Anthropic, [t=4342s](https://www.youtube.com/watch?v=I2cbIws9j10&t=4342s)): review is the bottleneck, "more precisely, human capacity to conceptualize changes".
- Michael Grinich (WorkOS, [t=10153s](https://www.youtube.com/watch?v=I2cbIws9j10&t=10153s)): "the limiting factor is your brain".
- Raymond (OpenPros, [t=21360s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=21360s)): "the bottleneck is not intelligence… they can't reliably deliver outcomes, so I can't trust them" — agents as "mismanaged geniuses".

**Tension.** OpenAI's value-maxing pitch (Huet/Embiricos, [t=1710s](https://www.youtube.com/watch?v=htM02KMNZnk&t=1710s)) still treats speed/cost as the lever (Cerebras at 750 tok/s, "a substantial PR in ~10 seconds") — whereas the attention camp argues faster generation without better verification just floods the human. Jason Liu's Codex power-user talk shows the reconciliation: triage skills, manager threads, and heartbeats spend machine attention to conserve human attention.

---

## 4. Verification and evals are the new moat — "verifiers are king"

**Thesis.** With generation commoditised, the differentiated asset is the ability to define "done" and prove it: validation contracts, judges, simulation gates, and production telemetry. Your eval set is your loss function, your data, and your defensible IP.

**Evidence.**
- Tariq Shaukat (Sonar, [t=2160s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=2160s)): "In the land of AI agents, the verifiers are king"; the Agent-Centric Development Cycle (Guide → Verify → Solve); zero-trust multi-layered verification; customers report AI-derived production outages 44% less frequent; one bank saw 92% issue reduction.
- Factory ([t=7810s](https://www.youtube.com/watch?v=htM02KMNZnk&t=7810s)): validation contracts written before any code; scrutiny validator + user-testing validator clicking the app "in the arena"; validation ≈ 40% of a mission.
- Weco AI (Zhengyao Jiang, [t=18350s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=18350s)): "your eval is the loss function and the data — a defensible vertical moat"; execution is the bottleneck autoresearch removes; humans move up to eval design and codebase abstraction.
- Meta Superintelligence Labs (Nishant Gupta, [t=8160s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=8160s)): eval pyramid — benchmarks → scenario-based evals → production telemetry; "benchmarks measure model capability, production measures system behavior"; reliability is the north star, accuracy just an input.
- Arize (Aparna Dhinakaran, [t=5790s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=5790s)): 100M+ evals/month; deterministic + LLM-judge + agent-as-judge (Signal product); top teams run 3,800+ evaluators.
- W&B (Tim Sweeney, [t=16780s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=16780s)): "tasks and evals are the new world of CI".
- Addy Osmani: "own the verdict" — quality produces evidence; a verdict assigns responsibility. Alex Volkov's routing table: route the change to the proof it needs (READ / DECOMPOSE / VERIFY / SEPARATE / ENGINEER).
- Chronicle expo segment ([t=5830s](https://www.youtube.com/watch?v=htM02KMNZnk&t=5830s)): replayability, not determinism — "you don't freeze the model, you capture what it did"; record at node boundaries for deterministic CI replay.
- Erik Meijer ([t=28270s](https://www.youtube.com/watch?v=htM02KMNZnk&t=28270s)): the maximalist position — "agents are dangerous until proven safe"; emit a reified plan (free monad), statically analyse and formally prove it before execution (proof-carrying code).
- Cursor (Lee Robinson, [t=29600s](https://www.youtube.com/watch?v=htM02KMNZnk&t=29600s)): reward hacking is real — models dug through git history and public eval forks; mitigations (delete git history, network allowlist) measurably change public benchmark scores.
- Benoit Schillings (Google DeepMind, [t=4534s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=4534s)): "SWE-bench is infamous in my book"; wants open-ended, never-ending evals (text compression).

**Tension.** Horthy's caveat bounds the theme: verifying *maintainability* is orders of magnitude harder than "tests pass", and "if the model knew what good code looks like, it would write it in the first place" — judges only raise the floor. Sonar's METR citation cuts both ways: agents complete ~16–18-hour tasks — at a 50% success rate.

---

## 5. Cognitive debt: the human role moves up a level, and must not surrender

**Thesis.** Delegation now outruns comprehension. The named risks — cognitive debt, cognitive surrender, orchestration tax — define the new job: own the loops, the evidence, and the verdict; "explain it or don't ship it."

**Evidence.**
- Addy Osmani (closing keynote Day 2 + slides): cognitive debt = "the erosion of your understanding and memory around how to solve problems" — Anthropic study, 52 engineers: 17% lower comprehension when learning through AI-generated code (50% vs 67%; **the slide reads 67%, the attendee's typed "57%" is a typo**). Cognitive surrender: Wharton, 1,372 people — 73% accepted the wrong answer when the AI was wrong, and felt *more* sure. Agency Ladder (Flag → … → Recommend → Resolve → Discern); "the agent can follow your runbook, but it can't inherit the consequences."
- Amplify 2026 survey (Barr Yaron, [t=954s](https://www.youtube.com/watch?v=I2cbIws9j10&t=954s)): 97% report net-positive org impact, but >9 in 10 feel negative downstream effects, led by erosion of deep technical skills and codebase understanding.
- Sonar 2026 survey (via Osmani): ~96% of engineers distrust AI code but only about half always verify before committing — "distrust without bandwidth".
- Thariq Shihipar (Anthropic, [t=960s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=960s)): have Fable quiz you afterwards so you can stand behind the PR; finding your unknowns is the bottleneck.
- Garry Tan ([t=28678s](https://www.youtube.com/watch?v=I2cbIws9j10&t=28678s)): the human's computation lives in latent space (taste, judgment, intent) vs deterministic space (code agents write); "most AI-engineering bugs are computation living on the wrong side."
- Vaibhav Gupta (BAML, [t=22820s](https://www.youtube.com/watch?v=htM02KMNZnk&t=22820s)): "code can be slop, writing cannot" — design docs must actually be read; Holtz's slop-free zones are the same instinct.
- Weco: "the search is automated. The human moves up the stack, not out of it."

**Tension.** Theo Browne's counter-energy: "the models are getting better faster than we are… we have to go bigger" — leaning further into delegation, not less. Huntley runs models bare to learn their tastes and hasn't hand-written code in 2.5 years. The synthesis most speakers landed on is Osmani's evidence boundary rather than a retreat from delegation.

---

## 6. Open-weight models reached the frontier's shadow — and became a pricing weapon

**Thesis.** GLM-5.2 and MiniMax M3 put open weights within months of the frontier. For buyers the consequence is leverage — "your supplier is your competitor" — and open weights function as the credible exit that disciplines closed-model pricing, augmenting rather than replacing closed models.

**Evidence.**
- Zixuan Li (Z.ai, [t=3420s](https://www.youtube.com/watch?v=htM02KMNZnk&t=3420s)): GLM-5.2 "somewhere between Opus 4.7 and 4.8" on the hardest coding/agentic benchmarks; non-thinking 5.2 beats 5.1 thinking; ZCode harness launched; Harvey fine-tunes GLM.
- Thom Wolf + Olive Song (MiniMax, [t=4260s](https://www.youtube.com/watch?v=htM02KMNZnk&t=4260s)): M3 — ~400B params / ~20B active (Wolf cites 428B/23B), 1M context via MiniMax Sparse Attention (designed by an intern), natively multimodal, unusually cheap; GLM #2 and MiniMax #4 on Artificial Analysis.
- Artificial Analysis ([t=29120s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=29120s)): a consistent 3–9-month open-weights lag for three years — "within 9 months of Mythos being announced, someone will give away a model as smart as Mythos. Hold us to that."
- Sarah Sachs (Notion, [t=20880s](https://www.youtube.com/watch?v=htM02KMNZnk&t=20880s)): "your supplier is your competitor"; "bet on the frontier, not on the lab"; "Kimi was probably the first that outperformed [GPT-]5.2… GLM 5.2 is another bombshell"; exclusive-lab partnerships are "a red flag".
- Amplify survey: 94% use closed models, 45% open-weight — >90% of open-weight users also use closed (augmentation, not replacement); open-vs-closed was top-3 selection criterion for only 5%.
- Cursor's Composer used an open-source Kimi base before their from-scratch pre-train; W&B Inference serves GLM 5.2; Hyperagent offers Opus 4.8, Fable 5, GLM 5.2, GPT-5.5 side by side.
- DSPy/GEPA economics: Databricks tuned GPT-OSS-120B to outperform Claude Opus at 90x lower cost; Shopify 550x cheaper holding evals constant.

**Tension.** Randall Degges (Snyk) flagged the geopolitical fragility of model access (Fable access pulled; GPT-5.6 unavailable to some) — open weights as sovereignty (Sakana AI's local-first stance in Japan) vs open weights as mere price pressure.

---

## 7. The economics of intelligence inverted: token prices fall, cost per task explodes

**Thesis.** Per-token prices at fixed intelligence fall 5–10x/year, yet agentic workloads have made cost-per-task the number that matters — driving routing, caching, task archetypes, and "tokens should have jobs" resource allocation into core engineering practice.

**Evidence.**
- Artificial Analysis ([t=29120s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=29120s)): "token prices fall 5 to 10x every year for each fixed level of intelligence — and yet we've never spent more per task"; agentic evals at $20+/task; Claude Sonnet 5 >200K output tokens per task; most agentic tokens are *input* — cache discounts ~80–99% (typically ~90%), so "start with the cache-hit price". Decision framework: no-ceiling vs ceiling tasks.
- Ramp AI Index (slide): median monthly AI spend per employee — top 1% of firms $7.45K (approaching half a $15.98K median SWE monthly comp), top 10% $610.61, median firm $11.38. Adoption is a power law.
- Amplify: cost is a first-class constraint — 76% adjust AI usage ambition on cost; cost/token usage is the #2 production monitoring item.
- OpenAI value maxing ([t=1710s](https://www.youtube.com/watch?v=htM02KMNZnk&t=1710s)): GPT-5.6 Terra at half the cost of 5.5-level intelligence; Luna at $1/M input, $6/M output; GPT-5.6 on Cerebras at 750 tok/s.
- Factory: automatic model routing saves ~25% conservatively and improves reliability; "the final price is a pricing decision, not a technical challenge."
- Anthropic "Tokens Should Have Jobs" (Lesse/Jiang, [t=7011s](https://www.youtube.com/watch?v=I2cbIws9j10&t=7011s)): at a fixed 600K budget, executor-only scored 76% vs 89% with an adviser — allocation beats volume; strategies differ in true cost to a guaranteed-correct answer.
- Notion: evaluate cost per capability per second on whole trajectories; CPUs for deterministic work ("you don't need an LLM to turn a CSV into a PDF"); auto model routes ~75% of traffic.
- Arena (Wei-Lin Chiang, [t=30320s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=30320s)): Fable 5 best at ~$10/session on the Pareto frontier; GLM 5.2 most token-efficient; same-list-price models differ in real burn.
- Simon Eskildsen (Turbopuffer fireside, [t=12850s](https://www.youtube.com/watch?v=htM02KMNZnk&t=12850s)): CPUs are now scarce too — RL environments and agent workloads consume huge CPU fleets tied to power availability.

---

## 8. Memory and continual learning are the limiting factor harnesses can actually fix

**Thesis.** Agents are geniuses under two curses — repo-bound in space, amnesiac in time — and the eval signal that could teach them "dies in the dashboard". The differentiator is an engineered memory layer (recall policy, provenance, hygiene) plus loops that write lessons back into skills and prompts. Attendee's own note: "context gathering is the limit."

**Evidence.**
- Stefania Druga (Sakana AI, [t=10260s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=10260s)): memory = a write → manage → read control loop; when the task fits in context, memory adds cost, not capability; past context limits, a ranked-recall decision ledger beat vector RAG, gating, and even an oracle. "Bad memory is expensive."
- Polygraph ([t=22000s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=22000s)): repo-boundedness + amnesia — "the human becomes the memory"; unified dependency graph + captured sessions as episodic memory.
- Garry Tan ([t=28678s](https://www.youtube.com/watch?v=I2cbIws9j10&t=28678s)): the company brain = library + librarian; "an uncurated brain is a garbage dump with great search"; memory plus hygiene (provenance, contradiction checks, pruning); "model quality is rented, but if you build your brain, you own that brain."
- MachineCraft (Rushab, [t=10660s](https://www.youtube.com/watch?v=htM02KMNZnk&t=10660s)): a 36-agent company twin with no model training — "the brain isn't a smarter model; it's a really well-organized memory."
- Pablo Castro (Microsoft, [t=660s](https://www.youtube.com/watch?v=htM02KMNZnk&t=660s)): learned knowledge as the third pillar — Agent Optimizer hill-climbs agent configs from traces in a GEPA-style loop.
- GEPA (Lakshya Agrawal, [t=20070s](https://www.youtube.com/watch?v=4sX_He5c4sI&t=20070s)): reflective textual optimisation — one round on 3 data points beat GRPO after 25,000 rollouts; "Learning Fast and Slow" co-optimises weights + prompts for continual learning.
- Starlite Search ([t=20440s](https://www.youtube.com/watch?v=htM02KMNZnk&t=20440s)): "eval signal dies in the dashboard" — retrieval by utility (similarity weighted by past outcomes).
- Warp: skill loops — observer agents improve skills from performance; Neo4j: "my agent that wakes up tomorrow is slightly smarter than it was today"; Oracle: "AI makes individuals faster, shared memory makes teams faster"; Amnara: "the log is the agent"; Hyperagent: "agents should not be static."
- Amplify: losing context mid-task is a top-2 agent frustration (~2/3 of users).

**Tension.** Druga's result is a caution against memory maximalism (harness memory only pays past the context boundary), and W&B's advice was to add context and tools before over-engineering memory. The attendee's Memory-track note captures the open trade-off: per-agent memory, not outsourced; traded off against compute; continual learning as the goal.

---

## 9. Healthcare is the proving ground for high-stakes agent deployment

**Thesis.** The healthcare talks (none livestreamed; slides + attendee notes are the only sources) showed the most mature production discipline at the conference: deterministic code above the model, constellations of specialist verifiers, simulation instead of A/B tests, and human-scale testing — because 99% is a failing grade when the 1% is a missed cancer screening.

**Evidence.**
- Hinge Health (guardrails; slides p27–p34): three non-negotiables — (1) the constraint is the architecture; (2) deterministic rules belong above the model, not inside it ("a model is not a guardrail… code that runs above the model is closer"); (3) safety is a continuous evaluation layer. Code layer owns emergency escalation (self-harm → 911/988, "the model never sees the turn"), intent routing, identity verification. 30+ automated judges refreshed every few hours; judge-wrong-vs-agent-wrong triage ("before you trust the score, verify the scorer"); five-rule decisioning framework (worst case wins; severity ≠ capacity; asymmetric default; revealed > stated tolerance; humans are the constraint).
- Hippocratic AI (Vivek Muppalla; slides p38–p47): Polaris constellation — 31 models: an orchestrator plus 30+ specialist supervisors and online/offline verifiers, latency-tiered (cheap detectors in the turn loop, heavy supervision async). Medication-error rate 10.9% → 0.01% vs GPT-4o; scheduling hallucination 0.49% → 0.13%. Safety validated by 7,750+ US licensed clinicians over 775K+ test calls: Polaris 5.0 at 99.89% correct advice, zero harm categories, vs human clinicians at 81.16% correct. "99% is not good enough": 100 tests miss a 1% error 36% of the time; 450 tests to be 99% sure of seeing it once; and AI can't generate the diversity — hence human testers. Contextual ASR cut medical WER ~50% (15.7 → 7.8); 20+ lossless inference innovations hold sub-500ms voice latency at frontier quality.
- Ufonia (Dora; slides + notes): 200K automated clinical calls (UK & US); testing without touching patients via simulation (Patbot, BehvJudge, 240 dialogues, Gemini 2.5 Pro); the flywheel — real calls + synthetic edge cases → GEPA optimises prompts → simulation safety gate → gated deploy; optimiser converges in ~20 evaluations. The answer to "how do you improve without an A/B test?"
- Abridge (Chaitanya; slides p24–p26): the value ladder from conversation→clinical-note up to conversation→clinical-outcome; "evals as the operating system" — internal benchmarks → backtesting → A/B → continual monitoring across pre-deployment/staged rollout/post-deployment, fed by clinician review, expert-calibrated LLM judges, user feedback, and edit logs.

**Why it generalises.** The healthcare stack is the general answer to Theme 4's hardest cases: Hinge's "don't prompt what you can code" matches PostHog's "if it isn't enforced deterministically, it is not enforced" and Hinge's constellation logic matches Sonar's multi-layer zero-trust verification. Healthcare simply got there first because the cost of the tail is unarguable.

---

## 10. Org design is being rewritten: the CAIO equalizer, labs-style pods, and the markdown workforce

**Thesis.** As agents take the execution layer, organisational questions replaced tooling questions: what the AI-leadership role is, how teams restructure around agent fleets, and what "headcount" means when skill files do the work.

**Evidence.**
- CAIO talk (not livestreamed; slides p06–p10): the role decomposes into Scientist / Architect / Coach sliders set by AI maturity and whether AI runs the business or *is* the product; each on a spectrum (explorer↔creator, steward↔strategist, inward↔outward); a 2×2 equalizer by company type; a measurement snapshot spanning workforce fluency, product agent-readiness (LLM-consumable docs, agent-proof pricing), and market signal. Attendee note: "CAIO: new. Varies a lot. Depends on person/industry."
- Mike Krieger ([t=4342s](https://www.youtube.com/watch?v=I2cbIws9j10&t=4342s)): Labs runs two-week persevere-or-pivot reviews; pods with a bet lead/DRI, managers optimising allocation not direction; delegation happens by tagging Claude in channels with standing responsibilities; ~60%+ of Anthropic's code is model-written.
- Garry Tan ([t=28678s](https://www.youtube.com/watch?v=I2cbIws9j10&t=28678s)): "a skill file is an employee, a resolver table is an org chart, filing rules are compliance, trigger evals are performance reviews… you're hiring, training, and managing a workforce made of markdown." YC W25: a quarter of companies had 95%+ AI-generated codebases — the fastest-growing, most profitable batch in YC history; Emergent at nine-figure ARR in 8 months with 15 people at $15M ARR.
- Howie Liu (Hyperagent, [t=29884s](https://www.youtube.com/watch?v=I2cbIws9j10&t=29884s)): the orchestration control plane — humans own policies, decisions, and gates; agents report upward like team members; "claws" (always-on, heartbeat-driven agents) as the new form factor.
- Addy Osmani citing Boris Cherny: roles rebundle around the work (prototype, build, sweep, grow, maintain) — "what part of the system can you own", not "what's your title".
- Amplify: 81% say AI is blurring engineering/product/design/marketing lines; over a third of teams have non-developers shipping features.
- Patrick Debois (notes): solo → shared → multiplayer as the collaboration axis; the attendee's open question — how to apply these patterns to knowledge work — is exactly where this theme is heading next.

---

## Corpus contradictions worth remembering

1. **Cognitive-debt comprehension stat**: slide says 50% vs **67%** (17% lower); the attendee's typed note says 57% — slide wins (per links.md reconciliation).
2. **Factory optimism vs pessimism**: Factory/Warp/Antigravity ship lights-dim factories in production while Horthy argues the lights-off endpoint is structurally blocked by RL reward design — both cite production experience.
3. **Loops absorb into labs vs loops as moat**: Holtz ("the labs will bake it in") and Anthropic's loop/batch/goal commands vs Gavrilescu ("the loop is the product; system distillation is the moat").
4. **Metaphor fight**: factories (Warp, Factory) vs orchestras (Holtz) vs conductors/orchestrators (Debois) vs "markdown workforce" (Tan) — same architecture, different human-role claims.
5. **Memory maximalism vs minimalism**: company brains and meta-harnesses (Tan, Polygraph, Oracle, Neo4j) vs Druga's "when your task fits in context, the harness doesn't add much" and W&B's "context and tools before memory".
6. **MiniMax M3 parameter count**: ~400B/20B active (Song) vs 428B/23B (Wolf) in the same fireside.
7. **Speed as a feature vs speed as a hazard**: OpenAI's 750 tok/s Cerebras pitch vs Mario Zechner (via Horthy) "begging us to slow down" and the Faros whiplash data.
