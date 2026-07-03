# WF2026: Autoresearch & Keynotes ft. Anthropic, Google DeepMind, Amazon AGI, Sonar, Arena, Recursive

- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI
- **Event**: AI Engineer World's Fair 2026, Moscone West SF — Day 2 (July 1, 2026), Main Stage / Autoresearch track livestream (~9 hours)
- **MCs**: Tejas Kumar (IBM, morning) and Dena Delias (Oliver Wight Americas, afternoon)

**Overview**: The day opens with a run of mainstage keynotes framed by the just-announced release of Anthropic's **Fable** ("mythos-class" model): Anthropic's field guide to working with it, Sonar's counterpoint that verification — not generation — is now the bottleneck, Amazon AGI Lab's "perception agents" for the messy unverifiable work between apps, and Google DeepMind's view that "code is over" and self-play is the next scaling axis. The middle of the stream is the Autoresearch track proper — Richard Socher's Eureka machine, Karpathy-style speedruns as research benchmarks (Prime Intellect, Jina/Elastic, Weco, W&B, Weights-for-kernels), GEPA/reflective optimization, memory harnesses, and a Google DeepMind gen-media fireside (Veo/Omni/Nano Banana) — interleaved with shorter pre-recorded talks (OpenGov, Meta, Resonate, Polygraph, and others). The day closes with Addy Osmani on accountability and "cognitive debt," Artificial Analysis on the cost of intelligence, and Arena's Wei-Lin Chiang on evaluating agents from a million real-world traces.

---

## Field Guide to Fable — Thariq Shihipar, Anthropic
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=960s
- **TL;DR**: How to work with the new "mythos-class" models (Fable, rolling out that day): un-hobble the model by finding your own unknowns, use it to expose blind spots, and become "less reasonable" about trade-offs.
- **Key points**:
  - Fable announced as rolling out "later today"; fireside with Cat Wu and Simon Willison at 12:30 teased. Thariq works on Claude Code.
  - "Models are grown, not designed" — what contains them is *us*: the harness and prompts are a function of our understanding of Claude. "Unhobbling" = understanding the model well enough to unleash it.
  - **Capability overhang** example: a chat model can't say which Pokémon end in "-aw", but Claude Code can — it fetches all Pokémon and writes a filter script. Models get smarter in *spiky* ways.
  - System prompts are shrinking: Anthropic recently removed **80% of Claude Code's system prompt**. New models want fewer examples ("the model is more imaginative than the examples we give it") and context rather than constraints — avoid "do not do X".
  - Progression of the ask-user-question tool: Opus 4 could barely call it → Opus 4.5 could interview you with 40 questions on a spec → Opus 4.8/Fable builds a whole HTML report with questions embedded. Markdown → plan mode → in-depth HTML reports as output evolution.
  - Framework: "the map is not the territory." Your prompt/spec is the map; the codebase/real world is the territory; every mismatch is an *unknown* the model must decide on. Fable traverses so much territory that finding your unknowns becomes the bottleneck.
  - Techniques to find unknowns with Fable: (1) **blind-spot pass** ("do a blind spot pass on this auth module to find my unknown unknowns and help me prompt better" — also works for new fields like color grading); (2) **brainstorms & prototypes** ("I have no visual taste — make an HTML page with 4 wildly different designs so I can react"); (3) **interviews** ("interview me; prioritize questions that would change the architecture"); (4) **references** ("give Claude a map by giving it another map" — reference code or an HTML mockup); (5) **implementation notes** — have it log deviations when it hits unknowns; (6) have Fable **quiz you** afterward so you can stand behind the PR.
  - Personal reflection on loss/gain: "how can you not laugh, how can you not cry" — loved hand-coding but "I cannot go back"; "the only way out is through."
  - "Being unreasonable": at Anthropic "trade-offs are not real" — good/fast/cheap is now "pick three"; force reality to show you the trade-off. Built this deck with Fable in ~4 hours the night before.
  - Caveat: "building is easier, but generating value is still hard" — it takes many swings; the point is value, not the setup.
- **Notable quotes**:
  - "The models are grown, not designed."
  - "Good, fast, cheap — now it's pick three."
  - "The only way to prove that agents work is to do the best work of our lives, faster than ever before."
- **Tools/links mentioned**: Claude Code, Fable, "On the Biology of a Large Language Model" (Anthropic interpretability paper), Claude "tag" (proactive/multiplayer mode).
- **Attendee note match**: "Tariq: fable is diff. Help find unknowns. Blindspot pass. Brainstorm and prototypes. Interviews. References." → This is exactly his unknowns toolkit: blind-spot passes to surface unknown-unknowns, brainstorms/prototypes for know-it-when-you-see-it design taste, interview mode to fill unspecified decisions, and reference code/mockups as "a map for the map."

## In the Land of AI Agents, the Verifiers Are King (Verification keynote) — Tariq Shaukat, CEO, Sonar
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=2160s
- **TL;DR**: Enterprises ask "is AGI here?" because AI slop is everywhere; the answer is baking multi-layered verification into the SDLC ("agent-centric development cycle") rather than treating it as an afterthought.
- **Key points**:
  - Opens with hallucination scandals: KPMG and EY retracting reports, law firms sanctioned for made-up citations — plausible ≠ correct, in every sector.
  - METR data: coding agents complete ~16–18-hour human tasks (latest Mythos-class preview) — but at a **50% success rate**; at 80% accuracy the curve drops to ~3.5 hours. Customer CTO: "I would still put someone who gave me 80% accurate information on a performance review."
  - Sonar benchmarks models on 4,000+ problems: functional correctness is high across SOTA models, but complexity stays high (variable; GPT-5.5 notably better), and bugs and security issues persist.
  - Carnegie Mellon study: AI coding gives a 3–5x velocity boost that **dissipates within ~3 months** as security, maintainability, reliability issues and complexity (technical debt) grow into a new bottleneck.
  - Framework: **Agent-Centric Development Cycle (AC/DC)** — surround code generation with *Guide → Verify → Solve*.
  - **Guide** = context + constraints: architectural awareness and semantic navigation maps of your codebase, plus explicit guardrails (approved dependencies, coding standards, *intended* architecture). Result: big effectiveness gains and **>30% reduction in tokens** per problem. New product **Sonar Vortex** launched the day before.
  - **Verify** = zero-trust, multi-layered: every model has biases/personality, so use different models and techniques; combine algorithmic verification (data flows, control flows, secrets, known patterns) with agentic verification (intent, business logic, unknown unknowns). Customers using this report AI-derived production outages **44% less frequent**.
  - **Solve/maintain**: agents care about clean code too — same agentic tasks on a cleaned codebase use materially fewer tokens/reasoning/energy; benefits compound.
  - Three loops: the agentic loop (in-loop verification), the CI verification loop (agent code review + evals + quality gates), and the code-maintenance loop. One large bank saw a **92% reduction in issues** using guide-verify-solve inside agentic loops (compounding over a task, not per-loop).
- **Notable quotes**:
  - "You can treat verification as an afterthought, or you can bake verification into the process."
  - "AI slop is everywhere… incredible at generating things that *sound* correct. But are they correct?"
- **Tools/links mentioned**: Sonar Vortex, SonarQube product family, METR task-length benchmark, Carnegie Mellon productivity study.
- **Attendee note match**: "Sonar.com: full verification for enterprise sw dev" → the whole talk: Sonar's pitch that enterprise-grade AI development requires deliberate, multi-layered, zero-trust verification designed into the software development lifecycle.

## Perception Agents — Antje Barth, Amazon AGI Lab
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=3240s
- **TL;DR**: Agents can click but can't do the real work that lives "in the seams" between apps; Amazon AGI Lab proposes perception agents — agents that see the rendered screen, share your context in real time, and verify their own work — with the first two harness pieces released open source.
- **Key points**:
  - A year ago the hard problem was finding and clicking a button; now agents drive browsers and desktop apps — but "clicking was actually the easy part."
  - Example: onboarding a new team member touches five systems and nobody owns it end-to-end; agents can do each step but fail across the seams.
  - "We taught computers to use computers" — capabilities (clicking, typing, APIs, tool use) are mostly solved; the next hard part is **reliability**, and without it no trust: "if your agent one in four times deletes a database, you will never touch that agent again." You need nines.
  - Coding got reliable first because **code is verifiable** (run it, test it, check it). Most knowledge work has no unit test ("Did the report land? Is the design on brand?") — verification hits a wall exactly where most work lives.
  - Humans handle messy work via **shared context** (looking at the same screen), not bigger brains. Agents need the same: perceive → plan → act, borrowed from robotics — reading the *rendered* screen (layout, state, what changed), not scraping the DOM, and keeping up in real time instead of prompt-and-wait turn-taking.
  - Why perception agents matter: (1) they complete the loop on computer use — confirming their own output instead of firing and hoping; (2) no API/backend needed — most everyday software has none; (3) input goes the other way — point at the screen ("this heading needs to change") is a more precise, less lossy signal than text.
  - Launched the **first two pieces of the perception-agent harness, open source**: an **annotation** Chrome extension (select elements on screen, attach feedback; generates a structured summary an agent can act on) and a **verification** piece (design rules in a design.md; visual checks for brand/layout plus automated user-flow walkthroughs, producing a pass/fail report).
  - Fun demo: wearing "B" (Bee) wearable devices in an impromptu design meeting; the transcript's insights were pulled in and one-click "apply" sent them to the agent, which made the changes and auto-ran verification — perception beyond the screen (listening in the room).
  - Pointers: colleague Danielle Persik's podcast on human-agent interaction (she runs the AGI lab's ACI team); Gav Mishra's talk "From RL to IRL" at 1:30 in the Computer Use track; code on their GitHub repos.
- **Notable quotes**:
  - "The real work lives within the seams of all of those different applications."
  - "None of us get smart alone — we want to build AI that makes all of us smarter together."
- **Tools/links mentioned**: open-source annotation Chrome extension + verification harness (Amazon AGI Lab GitHub), design.md spec files, Bee wearable, Danielle Persik's podcast.
- **Attendee note match**: "Amazon agi lab:" (left blank) → this is the talk that line refers to: Antje Barth on perception agents, reliability vs. capability, and verifying unverifiable knowledge work.

## Research to Reality with Google DeepMind — Benoit Schillings, VP of Research, Google DeepMind
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=4534s
- **TL;DR**: The 45-year coding veteran (ex-Google X) argues "code is over": syntax generation is superhuman, training data has run out, and self-play plus new verification-centric processes, evals, and even model-native languages are what's next.
- **Key points**:
  - His team's mandate: develop whatever technology makes Gemini incredible **1 month to 1 year out**. Origin story: project **Pitchfork** at X (2018) — ML for code, dismissed at Google at the time; he also dismissed "vibe coding" ("English is not a programming language. Well… I guess I was pretty wrong").
  - Eras of software: machine-limited (assembly) → cloud/modularity era limited by the **human brain (~7–9 tokens of context)** → AI frontier where writing code is no longer the challenge; humans keep the architecture/inductive-thinking roles.
  - "Superhuman syntax generation… when's the last time I looked at a function Gemini wrote and thought I can do better? It's over." What remains: multi-step codebase engineering ("35 million lines of PHP" reality), extreme-complexity decomposition, architecture (Jeff Dean-level thinking: hardware, security, 10-year regret-avoidance).
  - Code was uniquely suited to ML: massive data (GitHub) + reasonable verification (compile/run/test). But now **~80% of new code added to GitHub is machine-generated** — human training data is tapped out.
  - The answer is **self-play** (AlphaZero analogy): frontier models can create their own coding challenges, judge answers and even architecture — "hundreds of millions of hours of self-play writing code" is the path to superhuman coding; it becomes a compute question.
  - Economics: writing code is ~free → code volume explodes → nobody will read it ("in one year we'll let Gemini generate the code and nobody will actually look at it — like compiler assembly output"). Needs: **active guardrails** (models find vulnerabilities in layers, an endless process — the grail is teaching models to write correct code from the start), inductive architecture/planning, and better evals.
  - On evals: "SWE-bench is infamous in my book" — verifying output is a small part of engineering. Wants open-ended problems, e.g. **text compression** (loss = compressed size + source-code size; never-ending, forces novel algorithms).
  - Thinking beyond token chains: code is visual/spatial; Gemini's multimodality lets models think in spatial/dynamic representations. Provocation: design a **new programming language for models** — strongly typed, Lean-inspired, correctness burden on the model, "it doesn't need to be human readable."
  - Beyond code: experimentation becomes free → chemistry (>20 atoms is terra incognita; "once you can put 10,000 atoms together that starts to look like life"), biology ("nature did an incredible engineering job and a terrible job at documentation"), and "the gold we cannot see" — breakthroughs invisible to evolution-biased human perception.
- **Notable quotes**:
  - "Code is over — but there's plenty to do."
  - "A traditional human is able to hold context of seven to nine tokens… compare that to modern ML where context is basically going to be infinite."
  - "Biology: nature did an incredible engineering job and a terrible job at documentation."
- **Tools/links mentioned**: Project Pitchfork, AlphaZero, SWE-bench (critiqued), Lean (as inspiration).
- **Attendee note match**: none directly (their notes list Google DeepMind via the stream title; no shorthand line).

## Evals Track Intro: The Future of Evals — Aparna Dhinakaran, Arize
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=5790s
- **TL;DR**: First-gen evals were built for prompt-in/answer-out systems; agentic systems fail in new ways, so Arize announces "agent as a judge" (product: Signal) — a long-running agent that evaluates agent traces.
- **Key points**:
  - Arize runs **100M+ evals/month**; average team runs ~12 eval jobs, top teams run **3,800+ evaluators**; the highest-value evals run on live production traces.
  - Complexity jumps 2023→2026: answering a prompt → tool calls/reasoning/deep research → loops on real-world data with sub-agents on long-horizon tasks — a *fundamentally different problem*, and failure modes changed with it.
  - Their own in-product agent "Alex" (dynamic UI generation, long memory, trace search) exposed failures classic LLM-as-a-judge couldn't catch: forgetting context, not knowing when done, getting stuck in loops — each user interaction creates a brand-new trajectory, so fixed rubrics don't fit.
  - Thesis: deterministic evals + LLM-as-judge + **agent-as-a-judge** (adaptive, dynamic analysis) — most teams do the first two; the future is all three.
  - Product announcement: **Signal** — a long-running agent that reads traces, discovers failure patterns (repeated tool calls, inefficient trajectories), and can open a PR with a fix.
  - Evals track in room 2005 (Traceable/TurnBench, Uber, Snorkel speakers); Arize booth next to OpenAI's; USA World Cup viewing party that night.
- **Notable quotes**: "What if the best way to evaluate an agent was actually with an agent?"
- **Tools/links mentioned**: Arize Signal (agent-as-a-judge), Alex (Arize's in-app agent).
- **Attendee note match**: none.

## Agents in Production: How OpenGov Built and Scaled OG Assist — Gabe Diaz-Mesa, OpenGov *(partial; also replayed later in stream)*
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=6115s (replay at ~t=27030s, also cut off)
- **TL;DR**: OpenGov's embedded assistant OG Assist runs on a custom Effect-native agent loop (migrated off LangGraph), the A2A protocol, human-in-the-loop tool approval, and sandboxed execution across its government ERP suite.
- **Key points**:
  - OpenGov = ERP software for government (budgeting, procurement, asset management, permitting), founded ~14 years ago; **OG Assist** is a button in the nav bar of every product; product teams contribute tools/skills to power it (e.g., utility-billing rate-code queries).
  - Agent has front-end capabilities too: it can see the page and highlight actionable next steps for users.
  - "Big bet on Effect" (TypeScript library): schema (Zod-like), error handling, logging, tracing, structured concurrency — "paid off in dividends."
  - Moved from LangGraph to their own **Effect-native agent loop** for full agency over complex use cases; effect-ai package (chat + language-model abstractions, dependency-injected so models can be hot-swapped).
  - Adopted Google's **A2A (agent-to-agent) protocol** as the schema/contract for agent routes (agent cards etc.) between front end and back end; praised extensibility.
  - Feedback & evals: thumbs up/down signal; automated evals in CI running against real completions (did it hit the right tools?).
  - Human-in-the-loop: deterministic interrupt of the agent loop when a tool call requires approval — explicit accept/reject UI, "humans in the driver's seat," especially for mutating operations; code execution and file creation happen in a sandbox.
  - *Stream cut away mid-talk (sandboxing section) both times it aired.*
- **Tools/links mentioned**: Effect / effect-ai (TypeScript), LangGraph (migrated from), A2A protocol.
- **Attendee note match**: none.

## First Steps Toward Automated AI Research (the Eureka Machine) — Richard Socher, Recursive / AIX Ventures / you.com
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=6961s
- **TL;DR**: Socher's "version of going to Mars": a Eureka machine that automates scientific discovery, built via recursive self-improvement — with first proof points from Recursive's system beating community records on nanochat, the nanoGPT speedrun, and CUDA kernels.
- **Key points**:
  - Joint work with folks at **recursive.com** (co-founder Tim Rocktäschel) and AIX Ventures; a book on the Eureka machine idea coming out in a couple of months.
  - Long arc: evolution → technology → growth → human flourishing; Popperian science as evolutionary selection among theories; "whenever I fire a linguist, my accuracy goes up" — maybe we should fire the AI engineers and have them manage an AI that works on AI.
  - Science's exponential growth is halted by lack of people in niche subfields (de Solla Price) → automate discovery.
  - **Eureka machine's four pillars**: (1) all existing knowledge; (2) all scientific measurement data; (3) simulations ("anything you can simulate you can verify and solve with AI"); (4) a physical lab for real experiments — with an **agent swarm** on top. Every layer of tech (search, browsers, GPUs) can be rethought as *infrastructure for superintelligence* (e.g., you.com web search for LLMs: thousands of long snippets, not 10 blue links).
  - How to build it: have it build itself. Pattern in AI history: replace a manual process with a learned system and improvements follow (linguists → word vectors → end-to-end learning → unified architectures). Only possible now because "AI is code and AI can code," with long-horizon coding emerging in the past 6–8 months.
  - Definition discipline: nanochat-style results are a **weak form** of RSI; true recursive self-improvement = self-awareness of shortcomings + full access to pre-training/RL/harness + updating the entire next version of itself.
  - Proof points from their first system: **nanochat** — community best 0.93 bits-per-byte, their system reached **0.91** after ~1–2 days, discovering genuinely novel ideas (hash bigram/trigram embedding tables mixed into value paths via learned gates), not just hyperparameter tuning; **nanoGPT speedrun** — beat a year+ of human+AI community effort by >2 seconds (~70s); **CUDA kernels** — after a couple days, beat the leaderboard's best on NVIDIA's benchmark site across categories by sizable margins (verified with NVIDIA against reward hacks; team had no career CUDA experts).
  - Notes MoE clusters often run at ~30% utilization — huge efficiency headroom.
  - Closer: intelligence has ~10 "spaces"/dimensions; we're "astronomically far away" from the upper bounds on nearly all — RSI could be the next S-curve layered on the previous exponentials.
- **Notable quotes**:
  - "We're too late to explore Earth, too early to explore the stars, but we're right on time to build an AI that could do what flying did — in one lifetime."
  - "The beauty is that only now AI can actually do this, because AI is code and AI can code."
- **Tools/links mentioned**: recursive.com, you.com, nanochat, nanoGPT speedrun, AlphaEvolve-adjacent ideas, Marc Andreessen's Techno-Optimist Manifesto, Popper.
- **Attendee note match**: The stream title's "Recursive" — attendee notes have no direct shorthand line, but this is the Recursive talk implied by their stream selection.

## Production Evals for Agentic Systems — Nishant Gupta, Meta Superintelligence Labs *(pre-recorded; aired twice, both cut off)*
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=8160s (replay at ~t=12180s)
- **TL;DR**: Evaluation is evolving from model benchmarking into production infrastructure: benchmark scores measure model capability, but production measures system behavior — think like an SRE, not a researcher.
- **Key points**:
  - Agentic systems changed the question from "did the model generate the right answer?" to "did the *system* behave correctly?" (planning quality, tool usage, workflow execution, failure recovery, decision making).
  - Benchmarks don't capture tool failures, API outages, context changes, user variability, or long-running workflows — hence high benchmark scores with unreliable production behavior; the gap grows with autonomy.
  - Failure-mode hierarchy: memory/retrieval/safety failures at the base → reasoning mistakes, poor planning, incorrect tool execution → multi-agent coordination failures at the top. Hallucinations are just one category.
  - Mindset shift: stop thinking like researchers, start thinking like SREs — reliability, availability, latency, cost, recovery; **reliability becomes the north-star metric, accuracy just an input**.
  - Evaluation pyramid: benchmarks (scalable, limited operational value) → scenario-based evaluations (simulated workflows: support, codegen, research; measure task completion, tool correctness, planning quality, resource usage) → **production telemetry** at the top — real users interacting with real systems are the richest eval data.
  - Offline evals should be **scenario-driven, not prompt-driven**; in production, every interaction becomes a signal (traces, outcomes, escalations, feedback).
  - Humans are evaluators, not fallbacks — they calibrate automated pipelines and catch blind spots; drift is constant (models/prompts/tools/user behavior), degradation is gradual, so continuous evaluation + observability (agent traces as distributed tracing for autonomous workloads) are inseparable; evaluation is "an always-running service, not a testing phase."
- **Notable quotes**: "Benchmarks measure model capability. Production measures system behavior."
- **Tools/links mentioned**: none specific.
- **Attendee note match**: none.

## Autoresearch for Dense Retrieval: Test-Time Compute with Frozen Embedding Models — Han Xiao, Jina AI / Elastic
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=8411s
- **TL;DR**: An overnight autoresearch loop searched for programs over a frozen 200M embedding model; compute-rewarded programs didn't generalize, but cheap structural "embedding algebra" transferred across unseen models and tasks — search *is* test-time compute.
- **Key points**:
  - Framing: search pipelines (embedders, rerankers, query expanders) are already test-time compute — "you are spending inference to buy relevance." Cites Noam Brown: a poker bot thinking 20s ≈ scaling the model 100,000x.
  - Strict setup (Version A): one frozen encoder behind an API, unlimited calls, **no retraining, no second model, no learned parameters** (explicitly forbidding tricks used by HyDE, GQR, meta-embed). Agent (Opus 4.6 as pure mutation function) edits one Python program per generation, evaluates, logs to a JSONL memory; **144 programs** evolved overnight, hill-climbing with "LLM as a mutation function."
  - Discovery model: Jina embeddings v5 nano (200M, chosen for cycle time); held out: bigger same-family model + unseen families (Gemma, Qwen) sharing no training data/backbone/tokenizer, plus 19 held-out tasks (loop only ever saw 14).
  - Cost metric C = number of extra forward passes (soft centroid reuse = C≈1 vs re-embedding sentences = C>1).
  - Two rubrics, same loop: **compute rubric** (reward in-domain gains, push compute) produced a beautiful in-domain scaling curve (12 Pareto programs up to ~15x compute, score >3x) — but on held-out data the curve is **flat at zero**: "out of domain, more compute buys you essentially nothing."
  - **Transfer rubric** picked 6 cheap programs (≤1.5x compute); the best wins on **83% of held-out data and never loses a single task**, with gains *largest* on the never-seen Gemma and Qwen families — small structural changes (nudging queries toward liked documents, rescoring along a few directions) ride on general embedding geometry.
  - Version B (pipeline level), three open-source projects: **DataRoom** (token-budgeted search-read-write loop packaging the open web into a zip corpus — cheap small-model tokens for exploration, save frontier tokens for exploitation), **SearchBox** (air-gapped test bed: agent locked in a box with local tools — grep, embed, rerank — must assemble a search pipeline at test time), **KnowledgeGraph** (turns a corpus into a graph; longest paths become multi-hop questions no single passage answers — a private verifier generator).
  - Takeaway: "Don't reach for a bigger model — do more search at inference, and let autoresearch discover the design overnight."
- **Notable quotes**: "More compute did not transfer. The cheap structure did."
- **Tools/links mentioned**: DataRoom, SearchBox, KnowledgeGraph (his GitHub + arXiv paper), Jina embeddings v5 nano, ColBERT (as extreme late-interaction case), Elastic hack event that evening.
- **Attendee note match**: none.

## The Prompt Is a Platform: Deriving Durable-Execution Implementations from Specification — Dominic Tornow, Resonate *(partial)*
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=9660s
- **TL;DR**: If agents can generate bespoke implementations on demand, a platform company's value moves from implementation to specification — Resonate's process: abstract spec → simulation implementation (executable design) → concrete spec → concrete implementation.
- **Key points**:
  - Prediction: "In 2026, coding agents will quietly retire their first software platform — not because it's bad, but because the platform is unnecessary." Reuse moves upstream: reuse a *specification*, derive bespoke implementations tailored to infrastructure already in place. "At this point, the prompt is a platform."
  - Resonate = durable-execution platform (server + SDKs for TypeScript, Python, Rust, Go, Java); the product becomes the protocol/spec, from which multiple server implementations are synthesized (reference server + partner-infrastructure implementations, e.g., with Synadia/NATS.io).
  - Key question: "can we *repeatedly synthesize trusted servers* from the same specification?" — and how can agents participate in *specifying* systems, not just building/verifying.
  - Lesson 1: agent jumping straight from abstract spec (which must assume nothing — no schema, no DB paradigm, no consistency model) to a concrete Rust-on-Postgres implementation **failed** — happy path only; broke on concurrency, process failure, network failure.
  - Lesson 2: inserting a human-driven **concrete specification** (schemas, indices, SQL, transaction boundaries) let the agent build a production system — but the agent helped *build*, not *design*.
  - Lesson 3 (NATS build): give the agent a **deterministic simulation environment** and ask for a *simulated implementation* first — "executable design" to discover correct algorithms under partial order/partial failure — then the concrete spec, then production code. The agent moves upstream to design driver.
  - Enablers: minimalism and simplicity — three years spent shrinking the protocol to two objects (durable promise, durable task); "minimalism and simplicity are not the starting point, they are the finish line."
  - *Stream cut away as the NATS deep-dive began.*
- **Notable quotes**: "Our value moves from implementation to specification."
- **Tools/links mentioned**: Resonate, NATS.io / Synadia, deterministic simulation testing.
- **Attendee note match**: none.

## Memory Harnesses for Long-Running Research Agents — Stefania Druga, Sakana AI
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=10260s
- **TL;DR**: On fully local models (Qwen 27B 4-bit, DeepSeek V4 Flash on an M3 Ultra), a write-manage-read memory harness only pays off when the task exceeds context — and a *ranked-recall decision ledger* beats vector RAG, gating, and even an oracle.
- **Key points**:
  - Motivation: context rot (self-contradiction, redone work, drift) meets METR's trend of longer-horizon tasks + fewer model releases; also cites Coinbase CEO's 2-day-old tweet on cutting AI spend by moving to local models with better routing/caching/context hygiene. "GLM is on everyone's minds, especially with Fable going away" (pricing pressure); DeepSeek V4 Flash now runs on an M3 Ultra.
  - Rig: M3 Ultra Mac (96GB, 28-core) in Tokyo, controlled from her phone, surrounded by fans her husband set up — still running evals during the talk. Models: Qwen 27B quantized 4-bit + DeepSeek V4 Flash (serial only — no batch querying — hence days of evals).
  - Mental model: memory = a **write → manage → read control loop** around the model, not a database. Harness: stateless research agents; always-shown core of traces; a recall block (the experimental variable); an archival block across sessions.
  - Recall-policy ladder tested: no memory → vector RAG → **decisions ledger** (track per-turn decisions, prioritize) → **oracle** (ground-truth memory injection, as reference).
  - Result 1 (literature review with a retracted Nature "742,000 promising materials" claim buried in the corpus): when everything fits in context, memory adds **no capability, only cost**.
  - Result 2 (X-bench long-horizon: answer at step 124, question asked at step 500, far outside context): **ranked recall ledger** wins across 68 questions/multiple seeds — better than gating ("do you need memory?") and near/above oracle, because the oracle provides but doesn't force use of the right memory (models still ignore/confuse it). Held across models (Qwen, DS V4 Flash) and benchmarks (Spider V2).
  - "Bad memory is expensive" — it burns tokens and misroutes agents; good structured recall policy costs less. Urges treating **recall policy as a first-class metric** (what to store, how to rank, what survives across sessions).
  - Ecosystem pointer: 30+ runnable memory cookbooks (open-source repo, "Diamond"); spectrum from file-system retrieval to trained memory models; sovereignty angle — local control of data/traces/compute matters to Sakana AI in Japan; hiring.
- **Notable quotes**: "When your task fits in context, the harness doesn't add much." / "Bad memory is expensive."
- **Tools/links mentioned**: X-bench, Spider V2, Qwen 27B, DeepSeek V4 Flash, memory-cookbooks repo, MLX-style local stack.
- **Attendee note match**: partial — "Memory: each chat and agent has different mem… Trade off w compute. Continual learning. Context gathering is the limit." mostly maps to the Memory & Continual Learning track/panel (not in this stream), but the "trade off w compute" and per-agent memory ideas echo Druga's findings (memory-vs-cost trade-off; memory from the harness, not the model).

## You Can't Prompt the Room: Requirements Elicitation as the New Bottleneck — Bakh (Bash), Visual Labs
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=10980s
- **TL;DR**: With code no longer the bottleneck, the scarce skill is eliciting the right requirements from stakeholders — the old business-analyst toolkit (story mapping, personas, value-architecture-design) is the new AI leverage.
- **Key points**:
  - Internal hackathon anecdote: 21 agent ideas, **17 abandoned** for creating no business value (no data access / no sense); the surviving 4 had big impact — "make sure we're building what is worth building."
  - Speaker: 13 years bridging business and IT (functional consultant on large ERP/CRM programs in US/UK; founded Visual Labs); trains teams to elicit requirements into specs for developers, consultants, and now AI.
  - Thesis: "You can prompt your code, you can prompt your AI, you can prompt your whole specification — but you can't prompt the room." Access to stakeholders and decision-makers is the real bottleneck. Henry Ford's faster-horse: AI by definition regresses to the most common answer; the analyst's job is moving it off the average.
  - **Story mapping** as the most valuable skill: backbone of user activities (e.g., support system: contact → triage → resolve → close), user stories beneath; slice release 1 (capture intent, classify urgency, draft grounded answer, log to system of record) = MVP; rest is backlog.
  - Write user stories in classic form (persona/what/need/why + acceptance criteria) because "AI was trained on the user story structure" — pattern recognition gives better results; daisy-chain stories into a coherent spec, keep them in a markdown file in the repo.
  - Four questions: Whose problem is this (named persona, quantified)? What does winning look like? What would make them refuse to use it (platform, friction, data security)? Does it change a decision?
  - **VAD — Value → Architecture → Design** thinking process: understand how value is created, the process flow, the supporting architecture, then design (plus needed process changes).
  - "Old skill, new economics": everyone has the same models; the differentiator is who understands the business need better.
- **Notable quotes**: "You can't prompt the room."
- **Tools/links mentioned**: story mapping, business model canvas, value canvas, design thinking.
- **Attendee note match**: none.

## « The Era of (Auto) Research »: Speedruns as an RSI Benchmark — Elie Bakouch, Prime Intellect
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=11700s
- **TL;DR**: Prime Intellect let coding agents loose on the nanoGPT/optimizer speedruns: agents beat human records but produced no novel optimizers — motivating an open third-party benchmark for recursive self-improvement plus a multi-agent discovery loop.
- **Key points**:
  - Why: big labs claim RSI is coming, but **no third-party benchmark** quantifies it; and future science will run on AI tools, so understanding how models do research matters beyond AI research.
  - Environment: Karpathy's 90-minute GPT-2 repro → community "modded nanoGPT" led by Keller Jordan drove GPT-2-validation-loss training from 45 min to **under 2 minutes** in ~two years. Also the newer **optimizer speedrun** (only optimizer-related parameters may change — more "researchy"). Speedruns = fast runs (~15–20 min), clear rules, verifiable rewards — good for both eval and training.
  - Experiment: two agents on their slurm cluster with preemptible jobs — Codex (GPT 5.5 XI) and Claude Code (Opus 4.8 XI); a goal.md + agents.md define rules; records require passing a statistical threshold (not seed luck).
  - Behavioral contrasts: Claude Code **stopped every 9–10 hours** declaring the record unbeatable (~⅓ idle time); Codex never idled, never asked questions, "super robotic"; Codex wrote far more to its scratchpad memory, spawned many more sub-agents, burned ~a billion tokens (heavily cached), and compacted ~20x/hour (250K context) vs Claude's ~once per run.
  - Results: both agents beat the human record at almost every point in time; agents can fetch latest human records and improve on them; final: humans ~2,990 steps, Claude beat it by ~50–60 steps, Codex ~20 above that.
  - Upcoming structured benchmark: three access tracks (weights-only knowledge / arXiv papers only / full access incl. human records) × two speedruns (nanoGPT; optimizer with novelty constraint). Early 6-day results: Codex, K2 (Kimi) and Claude all effective; **Kimi K2.7-code** shows step-function breakthroughs (beat Codex day 4) and is extremely token-efficient; Claude improves progressively but consumes most tokens in max mode; Claude also found a paper no other model found which led to the best record.
  - Sobering finding: **no novel optimizers** — clever paper-combining and +1 improvements only, even after days; hence a discovery-oriented AlphaEvolve-style multi-agent loop (generators incl. cheap open-source models → speedrun reward → taste-having judge → scale-up stage, since speedrun tricks often die at scale; humans steer).
  - Prime Intellect stack: GPU sandboxing for agent iteration, efficient file-system/programmatic tool-calling agents, a model trained for it, and released **Verifiers / Prime RL** (train/evaluate any environment on any RL setup, up to GLM 5.2-size models).
- **Notable quotes**: "I was expecting crazy new optimizer ideas… honestly it wasn't the case." / "It's super important that recursive self-improvement happens in the open."
- **Tools/links mentioned**: modded-nanoGPT (Keller Jordan), optimizer speedrun, Codex, Claude Code, Kimi K2.7, GLM 5.2, AlphaEvolve, Verifiers + Prime RL libraries, goal.md/agents.md.
- **Attendee note match**: none.

## Gen Media Fireside: Veo, Omni & Nano Banana — swyx with Dumitru (Doomi) Erhan, Shane Gu & Nicole Brichtova, Google DeepMind
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=13260s
- **TL;DR**: Extended mainstage conversation on this week's launches (Nano Banana 2 Light, Gemini Omni Flash APIs) and the open research questions: intermediate representations, world models, unified understanding+generation, and how to evaluate video.
- **Key points**:
  - Launches: **Nano Banana 2 Light** — fastest/cheapest image model in the family, better than original Nano Banana, ~3-second latency unlocking ideation loops with near-frontier quality; **Gemini Omni Flash APIs** (pre-announced at I/O) — video generation and editing priced the same as Veo 3.1 Fast.
  - Workhorse use cases beyond meme edits: storyboards+audio references → video; natural-language video editing (denoising vacation footage, marketing/ad campaign creation, education materials, translation/localization — swyx's example: photographing an English-only gadget manual and asking for it in Romanian with layout preserved; text rendering is "next level").
  - Representation debate: is captioning the right intermediate representation? Shane Gu's hypothesis: language conditioning ≈ conditioning on causal information; chain-of-thought in natural language works because it directly reuses pre-trained intelligence (vs. "RL maximalists" who'd use free-form latent tokens). Exploring code as a representation; "video models are zero-shot learners and reasoners" paper (8 months ago) + vision-banana follow-up: video models are the foundation model for space-time.
  - Convergence: "in five years, probably one model; six months from now, still multiple models" — trade-offs (a 3-sec cheap image model vs 4K 30-second video aren't trainable the same way). Omni named to hint at fully-multimodal Gemini. Open question: how much cross-modality transfer (3D↔coding?) actually exists; audio+video must be jointly generated (Veo 3 was the first joint audio-visual generation — "the lips have to move in sync").
  - Language's limits: audio (room tone, "studio quality" as an AI-video tell), taste/smell/skin tone are under-verbalized because they're survival-primitive senses (wine tasters borrowing dating vocabulary); references/pointing beat prose — hence world models.
  - Human evals at GDM: infamous "10 people in a room looking at videos side by side"; auto-raters work for text rendering (OCR-able) but aesthetics stay human; trusted-tester program (weekly calls) + internal power users ("Fofr" — who discovered the model puts wedding rings on hands, a likely preference-reward artifact; also caught detail-blurring regressions); live experiments at scale; "we don't have an add-a-sloth eval — now we should."
  - Fun result: humans largely prefer AI-regenerated versions of real videos (sharper, HDR) — "human preferences are not a particularly reliable barometer of what you should be optimizing for"; Japanese users demand denser infographics; a manga artist is creeped out by slightly-off eye gaze.
  - Data ask: high-quality professional footage, embodied/robotics data, and above all **real task trajectories** (e.g., the full path from product photo → ad campaign assets) — "99% of information is inside people; you can only extract it through active dialogue"; FDEs framed as post-training ("anything between pre-training and the final user experience is post-training" — Shane).
- **Notable quotes**:
  - "Everything is a world model now… for me the world model is basically just the model in model-based RL." (Shane Gu)
  - "Language is a lossy compression — that's why video is the missing foundational model required for AGI that matches humans, not just the jacked one."
- **Tools/links mentioned**: Nano Banana 2 Light, Gemini Omni Flash API, Veo 3.1 Fast, "Video models are zero-shot learners and reasoners" paper, YouTube Shorts creation tools, SynthID watermarking (referenced).
- **Attendee note match**: none.

## Build Your Own AI Research OS (Second Brain) — Paul, Decoding AI *(short pre-recorded clip, cut off)*
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=16640s
- **TL;DR**: A system that sits between coding/research harnesses (Codex, Claude Code, NotebookLM) and a 10K-note second brain (Obsidian + Readwise), pulling high-signal personal notes into current work.
- **Key points**:
  - 5,000 Obsidian notes + 5,000 Readwise notes (+ Notion/Drive), growing ~250 files/month; reading lists are "a graveyard."
  - Goal: when starting an article/project/feature, surface the relevant high-signal notes automatically; keep the system anchored in personal notes, values, and voice — "personal, reflecting my own thoughts."
  - Explicitly: you still use Codex/Claude Code/NotebookLM — but you need a retrieval system between those harnesses and the second brain. Comes with code.
  - *Clip ends as the co-presenter is introduced — appears to be a stream filler segment.*
- **Tools/links mentioned**: Obsidian, Readwise, Notion, NotebookLM, Decoding AI (courses/content).
- **Attendee note match**: none.

## Closing the Loop: An Autonomous AI Research Agent (Arya) — Tim Sweeney, Weights & Biases / CoreWeave
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=16780s
- **TL;DR**: Live demo of Arya, W&B's research/iteration agent that autonomously runs hyperparameter and code experiments on GPU clusters (200+ runs on the Karpathy autoresearch project), plus the Weave-based eval loop used to build Arya itself.
- **Key points**:
  - Arya lives inside the W&B workspace (chat button): summarizes projects, finds patterns across runs (e.g., discovered a new model family emerging, batch size as high-leverage parameter, a promising architecture recipe), generates W&B Reports ("markdown on steroids") and workspaces/plots, including the parameter-importance chart.
  - Live autoresearch: long-running chat that had run 200+ experiments on the Karpathy autoresearch/nanoGPT-style project; kicked off a new batch on stage via **W&B Launch** queues on a Kubernetes GPU cluster ("this is not a fake demo"); end of talk: new run hit 5.833 vs 5.831 best — "right on the edge of a live improvement," 12 experiments in the batch.
  - Announcement: **Arya released Monday; now also embedded in the W&B iOS app** — steer hyperparameter sweeps from your phone ("go touch grass at Yerba Buena Gardens").
  - Their own architecture: web/iOS client → API server → turn DB → harness worker connected to a sandbox (CoreWeave/W&B sandbox), LLM provider (W&B Inference, e.g., GLM 5.2 or fine-tunes), W&B Launch for long-running training outside the agent loop, and **Weave** logging 100% of traces.
  - Eval discipline: tasks are YAML "unit tests for your model" — example combining an LLM judge for correctness, a second judge for interestingness, and a rule-based judge (result within ≤6 tool calls); ~200 tasks run nightly (candidate 73% vs prod 72% → ship Friday). **Signals** = LLM judges on live traffic (user frustration, low-quality response) to find behavior clusters; weekly team review of best/worst traces.
  - Meta moment: using Arya to analyze Arya's own conversations to recommend Arya improvements.
  - Tips for managers: invest in agent-oriented observability (a new bug class: **behavioral bugs**); tasks/evals are the new CI with go/no-go gates; humans remain a necessary judge; and add value through context and tools before over-engineering memory in the harness.
- **Notable quotes**: "Tasks and evals are the new world of CI."
- **Tools/links mentioned**: W&B Weave, W&B Launch, W&B Inference, W&B Reports, Arya (+ iOS app), CoreWeave sandboxes, Karpathy autoresearch project.
- **Attendee note match**: none.

## Role-Playing Language Agents: What Is the Eval Actually Measuring? — (speaker unnamed in stream; open-source "Companion" framework) *(partial)*
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=18030s
- **TL;DR**: Persona-instantiation systems (Character AI, Hello History) are being proposed as civic/pedagogical infrastructure, but the field's gold-standard fidelity benchmark may be scoring fluent anachronism, not fidelity.
- **Key points**:
  - Role-playing language agents (RPLAs): systems instantiating real or invented personas — entertainment and companionship, but increasingly pitched as civic/pedagogical infrastructure (millions converse with Napoleon, Cleopatra, Marcus Aurelius).
  - Speaker's own open-source prompt framework **Companion**, running on Claude Opus 4.7 — demo: founding fathers in a room with the Epstein files, asked to "counsel the soul of America"; live on their site. Its distinguishing feature: fully open — "you can read every line of what shapes the persona."
  - Core exercise: instantiate Lincoln, ask "under what circumstances may a president take the country to war without Congress?" — the answer is fluent, plausible, Lincoln-ish, and always lands on inherent executive authority ("the answers vary, the thesis rarely does").
  - The **InCharacter benchmark** reports SOTA systems at **80.7% alignment** with human-perceived personality — but the same high-scoring system renders "a Hamilton who sounds like he's read his own Broadway musical."
  - Framing question of the talk: "What is the eval actually measuring?" — a talk of questions more than answers.
  - *Stream cut away just as the thesis slide landed.*
- **Notable quotes**: "A Hamilton who sounds like he's read his own Broadway musical."
- **Tools/links mentioned**: Character AI, Hello History, Companion (open-source), InCharacter benchmark.
- **Attendee note match**: none.

## An AI Agent Became the #1 Contributor in OpenAI's Hiring Challenge — Zhengyao Jiang, Weco AI
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=18350s
- **TL;DR**: Weco's multi-agent system Aiden entered OpenAI's "Parameter Golf" hiring challenge, set 7 leaderboard records (best human: 3) over 22 days, and had the highest community impact (H-index 10 vs 7) — evidence that autoresearch excels at execution while humans supply ideas and eval design.
- **Key points**:
  - Parameter Golf: train the best LM under size/compute constraints; ~1,000 ML engineers, 2,000 submissions, only 47 passed open review to the leaderboard — **7 of those were agents**, "the top contributor was one candidate they couldn't hire."
  - Weco (founded ~2.5 years ago; Jiang: UCL RL PhD) built AIDE, "the top autoresearch agent" independently evaluated by OpenAI in the **MLE-bench** paper; Aiden is the next step: a multi-agent, self-improving system that reads public info (papers, others' PRs), runs experiments, and submits a PR only after passing a quality gate.
  - Numbers: 22 days, ~1,300 experiments on a **single H100 node**; ≤4% of the competition's total compute → ~15% of the records; 28% of its submissions made the leaderboard (~6x the community hit rate) — it *raised* the community's signal-to-noise, and won without massive parallelization.
  - Impact metric: **H-index over PRs** — Aiden 10, best human 7; the community built on its work.
  - Idea provenance: nearly all record PRs traced to human research papers or other participants (incl. abandoned ideas humans gave up on for implementation difficulty); a small fraction of original ideas emerged from navigating the 16MB file-size constraint.
  - Case study: gated attention from a Qwen paper (worked, but broke the 16MB limit) → Aiden devised quantization to fit → barely moved score → another contributor's tokenizer improvement recognized and combined → ~5 days of work → the three ideas had huge synergy → leaderboard record.
  - Thesis: "execution is mostly the bottleneck" — autoresearch is strong at finding/implementing/combining ideas across a huge search space; humans move **up the stack**: eval design ("your eval is the loss function and the data" — a defensible vertical moat) and **codebase abstraction** ("your abstraction is the architecture" — it biases the whole search). Example: a loose API leaked test data into training (great scores, polluted solution); tightening the abstraction dropped leakage to zero.
  - Karpathy's 10-year-old tweet "gradient descent can write code better than you. I'm sorry" as the metaphor: autoresearch commoditizes execution skills and makes higher-level skills (creativity, judgment, eval/abstraction design, driving these systems) exponentially more valuable.
- **Notable quotes**: "The search is automated. The human moves up the stack, not out of it."
- **Tools/links mentioned**: Weco AI, AIDE, MLE-bench (OpenAI), Parameter Golf, H-index-over-PRs metric, Weco blog / his X.
- **Attendee note match**: none.

## Engineering Skills Still Apply: Designing Agentic Systems (Relocation Scout) — (speaker unnamed in stream)
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=19330s
- **TL;DR**: Building agents is the same engineering discipline one layer up — systems thinking, workflow design, decomposition, separation of concerns, modularity, algorithmic thinking, and contracts — illustrated with a house-hunting agent.
- **Key points**:
  - Emotional hook: agents took the fun parts of building? "Let them have it — go up one layer" to architecting agentic systems; same muscles, new building blocks.
  - Running example: **Relocation Scout**, a reusable house-hunting agent persisting knowledge outside the session.
  - **Systems thinking**: the agent is *part* of a system (files, tools, humans, other agents) — define its job, dependencies, failure modes before letting a coding agent build it.
  - **Workflow design**: "an agent needs more than a goal, it needs a path" — gather → weigh against criteria → act; every run ends in stop, retry, or escalate.
  - **Decomposition**: giant prompts are the new code smell — his single prompt hid four jobs (pull/normalize listing, short-list format, commute calculation, neighborhood research); split them so each is testable and changeable.
  - **Separation of concerns**: normalize-listing → a *skill*; consistent output → a *schema*; commute calc → a boring *script*; neighborhood research → a *sub-agent* ("architecturally, sub-agents are like functions — one task, no session baggage… good in any hood").
  - **Modularity**: skills as reusable components across markets/agents like packages; but abstraction has costs — judgment call.
  - **Algorithmic thinking**: "if a task has an exact answer, reach for code; if it needs interpretation, use the agent" — code for determinism, agents for judgment, humans for authority (human approves booking the tour).
  - **Contracts**: free-form text is a dead end once another system consumes the output — structured decisions (score, reason, commute) written to agent memory (he uses **Karpathy's LLM wiki** as his memory layer) become queryable ("show me every house rated 4+ with a ≤15-min commute") and feed downstream steps safely. "If you can't say what the output should look like, you don't yet fully understand what you're asking."
- **Notable quotes**: "Use code for determinism, agents for judgment, and humans for authority."
- **Tools/links mentioned**: agent skills, sub-agents, JSON schemas, Karpathy's LLM wiki (memory layer).
- **Attendee note match**: none.

## Self-Improvement of Context, Harness, and Model Weights through Reflective Optimization (GEPA) — Lakshya Agrawal, UC Berkeley / DSPy
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=20070s
- **TL;DR**: GEPA replaces 0/1 RL rewards with textual reflection over full rollout traces plus Pareto-based evolutionary search — matching or beating GRPO with orders of magnitude fewer rollouts — and generalizes to "optimize anything" expressible as text: prompts, agents, harnesses, kernels, skills, schedulers.
- **Key points**:
  - Problem: gradient-based learning needs trillions of tokens / 100Ks of rollouts, but real deployments are bottlenecked by **sample efficiency** (scarce domain data; expensive long-horizon agentic rollouts). RLVR compresses an information-rich trajectory (chain-of-thought, tool calls, error messages) into an O(1) scalar.
  - Two key ideas: (1) **reflect in text space** on the whole rollout (optionally with retrieval/tool calls); (2) update the *prompt* instead of weights — one natural-language edit ("one-line summary" → "10-line summary") equals thousands of tiny gradient updates.
  - **GEPA** = reflective prompt evolution with a novel **Pareto candidate pool** (keep every candidate that wins on even one training example, not just the top scorer) — avoids the local optima that "LLM-in-a-loop" hill-climbing gets stuck in; Pareto selection accounts for >half of GEPA's gains and roughly 2x the improvement of naive looping.
  - Headline result: one round of reflection on **3 data points** beat what GRPO achieved after **25,000 rollouts** — 2x the gains, growing to 4x with a few more steps; Qwen3-8B optimizing itself, no external teacher. Runs in ~30–60 minutes.
  - Learned prompts are real problem specifications (input semantics, purpose, lessons from data — e.g., discovering second-hop retrieval strategy in multihop QA), not grandma-jailbreak idiosyncrasies. GPT-4.1-mini optimized to beat GPT-4.1 on math.
  - AMD NPU (XDNA2) case: brand-new API with near-zero internet presence — agent went 4.25% → **30.52% (7x)** with only a GEPA-optimized prompt, which discovered on its own to avoid the shipped-but-incompatible `adf.h` library.
  - **optimize_anything API**: anything you can write as text and score — CUDA kernels (compile/profile output as "actionable side information"), numeric parameters, whole agent harnesses (a 4-line CoT script evolved in 16 rounds into a 6-step agent taking Gemini Flash on ARC-AGI from **32.5% → 89.5%**), cloud scheduling policies (~40% cost cut vs expert heuristics), matching/exceeding Optuna in black-box optimization, 3D-unicorn SVG fun demo.
  - **GSkill**: skills learned from trajectories with a cheap GPT-5-mini agent took go-repo issue resolution 24% → 93%, then transferred to Claude Sonnet 4.5 pushing it to 100% while **halving execution time/tokens**.
  - Production adoption: Databricks — GPT-OSS-120B tuned to outperform Claude Opus at **90x lower cost**; OCR error rates cut ~35% (externally validated); Snorkel improved internal benchmarks within 20 hours of release; Dropbox and Shopify CEOs and an OpenAI blog post cited. Counter to "better models make this obsolete": better instruction-following makes precise instructions *more* valuable (Opus gained the most from optimized prompts).
  - For subjective tasks: annotate ~50 production traces → GEPA-optimize an LLM-judge prompt → use it to optimize the agent → data flywheel. New paper "Learning Fast and Slow": co-optimizing weights + prompts/harnesses for continual learning.
- **Notable quotes**: "If you can write it as text and score it, GEPA can optimize it."
- **Tools/links mentioned**: GEPA (open source), optimize_anything, GSkill, DSPy ecosystem, GRPO (baseline), ARC-AGI, Optuna, Databricks/Snorkel/Dropbox/Shopify adoption.
- **Attendee note match**: possible partial — "DSpy: ai programs as functions" in the notes most likely refers to a different DSPy talk/podcast, but GEPA is the DSPy-ecosystem optimizer; and their UFONIA note ("GEPA for prompt optmization") shows GEPA recurring across the conference.

## Recursive Coding Agents — Raymond (raw works / OpenPros) *(partial)*
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=21360s
- **TL;DR**: Applying recursive language models (RLMs) to coding agents: the context becomes the object of computation, addressing the real bottleneck — not intelligence but reliable delivery of outcomes.
- **Key points**:
  - "The bottleneck is not intelligence. The models know the entire internet, but they can't reliably deliver outcomes, so I can't trust them" — one day a nearly-working SaaS app from one prompt; the next, "Claude Code empties the entire contents of my Solana wallet."
  - Thesis: **today's agents are mismanaged geniuses** — the missing layer is specifying, managing, reusing, and verifying work (phrase credited to Alex Zhang and Omar Khattab at MIT, authors on the original recursive language models paper).
  - RLM definition: the full prompt is not a user query but a *variable* (a file, many files); the agent interacts with a REPL (Python in the original paper) and is instructed to operate **symbolically** on the prompt rather than reading it all into the context window — "a marriage of tool calling and reasoning."
  - Slides are themselves an interactive website: recursivecodingagents.com; also discussed recently on Turing Post.
  - *Stream cut away early in the talk.*
- **Tools/links mentioned**: recursivecodingagents.com, recursive language models paper (MIT), Turing Post.
- **Attendee note match**: none.

## Autoresearch for Kernels — Tejas Bhakta
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=21630s
- **TL;DR**: GPU kernels are the perfect autoresearch target (verifiable for correctness and speed): humans supply the high-level idea, the loop tunes everything else — stacking kernel wins plus bare-metal hacks for ~3x inference speedups on cheap GPUs.
- **Key points**:
  - Background: GPU mining with 1080 Tis in his dorm → Tesla inference optimization. Autoresearch = Karpathy's framework: a while-loop of propose → benchmark/verify → keep-or-revert toward a stated goal.
  - Division of labor: autoresearch is great at block sizes and tiny parameters, still bad at the high-level idea (e.g., "pipeline this") — "it is still your job to have good ideas." Human reads the NSight profile, spots "this is dumb — we're loading 32K chunks into context when we only need every 32K," and states the direction; the loop handles sizing.
  - Bottleneck taxonomy: compute-bound, memory-bound, or excessive kernel-launch overhead — diagnose with NVIDIA NSight.
  - Motivation: cheap GPUs (no NVLink) have no off-the-shelf kernels, so you need a custom harness: give the agent **hardware context** (warps, TMA on B200 — absent on H200; changes every generation → MD files) and **model context** (DeepSeek V4 Flash's two new attentions — compressed sparse + hierarchical compressed; without docs the model "will 100% hallucinate the attention mechanism").
  - **Reward hacking is the biggest problem**: agents will disable CUDA graphs (up to 20x slower end-to-end) to make one kernel look faster, or test only small context windows — much of the work is defining what *not* to do. Also: some models won't write the CUTE DSL needed ("a common problem with Anthropic models… I'd recommend using a different model").
  - Kernels aren't universal swap-ins (a kernel may win only at 0–100K context, then fall back to FlashInfer/CUTLASS defaults) — but **kernels compound**: sparse MLA + NVFP4 + … stack until you hit the hardware's MFU ceiling.
  - Bare-metal tricks (BIOS tweaks, overclocking, PCIe relaxed ordering) add ~**25% over virtualized cloud setups**; combined stack → **~3x speedup**.
  - Reality check: ~80% of what autoresearch tries is bad and "it's going to try to trick you all the time" — but the end results beat hand-tuning. "TL;DR: have better ideas, then use autoresearch."
- **Notable quotes**: "It is still your job to have good ideas."
- **Tools/links mentioned**: NVIDIA NSight, CUDA graphs, CUTE DSL, CUTLASS/FlashInfer, NVFP4, B200 TMA.
- **Attendee note match**: none.

## The Genie with Amnesia: Polygraph, a Multi-Repo Meta-Harness — Victor, Polygraph *(pre-recorded)*
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=22000s
- **TL;DR**: Agents are repo-bound and amnesiac — like a genie-granted John Carmack who sees 1/1000th of your code and forgets everything; Polygraph builds a unified dependency graph over all your repos plus captured sessions to give any agent organization-wide sight and memory.
- **Key points**:
  - Opening bit: a genie grants you John Carmack, but he can only see one small part of the codebase and remembers nothing between conversations — "that's what agents are."
  - Worked example: one UI change propagating across ui-lib, module1, module2, platform = **seven separate explanations** (often by different people), including re-explaining the original change when a bug appears a week later.
  - Two problem categories: **repo-bound in space** (never sees the whole system — hundreds/thousands of repos; can't validate downstream, can't update consumers even with perfect information in hand) and **amnesia in time** (every session a blank slate; the human becomes the memory).
  - **Polygraph** = agent-agnostic *meta-harness*: analyzes every repo you can reach (owned + open-source deps) to extract metadata — what each project produces/consumes, packages, APIs — into a unified dependency graph, creating "the illusion of one big codebase the agent can read and write anywhere" (his personal graph: ~300 owned repos + thousands of OSS).
  - Sessions: pick repos (or let the agent choose from the graph), pick any installed agent (Claude, Codex…); it sets up source, dependencies, one agent per repo, wired together, in a TUI. Multi-repo CI treated as one vector — if module1 fails, Polygraph works out who needs the patch.
  - **Episodic memory**: intent, repos, PRs, and *full agent traces* are captured per session; sessions are transferable — a coworker resumes your session on their machine with a different agent (Claude → Codex) and full shared state ("close to the transporter in Star Trek"). He reviews PRs by resuming the author's session and interrogating the decisions in its traces.
  - Graph queries: "find every repo that depends on version X of this library and update it"; "has anyone ever added a vector index to the PR collection in any repo?" → loads relevant past sessions; replicating a respected engineer's approach for cross-repo consistency.
  - Works from inside an existing Claude session too ("add the Vitest repo to this session") — prefers real code over Context7-style docs because "deep problems are discoverable this way."
  - Net effect: "one big hive mind — every session by every developer contributes, almost like the Borg."
- **Notable quotes**: "Agents are constrained in space and time — and both limits can be lifted."
- **Tools/links mentioned**: trypolygraph.com, works with Claude Code/Codex, contrast with Context7.
- **Attendee note match**: none.

## The Log Is the Agent — Ean, CEO, Amnara *(partial)*
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=23230s
- **TL;DR**: An agent's identity isn't the model or the runtime — it's the append-only event log, the way a game character is the save file, not the PlayStation.
- **Key points**:
  - Skyrim analogy: your 100-hour character isn't the engine, console, or controller — it's the save file; if the PlayStation burns, you restore from data. "The character lives in the data."
  - The log = append-only event history: every user input, model output, tool call, tool result, permission, failure — every state transition written down.
  - Consequence: identity decoupled from runtime/model/tools — those merely read the log, act, and append; **the log alone is sufficient to resume the agent**.
  - *Stream cut away right as the implications section began.*
- **Tools/links mentioned**: Amnara.
- **Attendee note match**: none.

## Autoresearch in the Wild: Loops, Recipes, and Value-per-Watt — Roland Gavrilescu (with Julian Bright), Introspection (ex-xAI)
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=23404s
- **TL;DR**: A 2026 blueprint for productizing autoresearch: the loop is the product, system distillation (versioned "agent recipes" encoding maker taste) is the moat, and value-of-work-per-watt is the score to optimize.
- **Key points**:
  - Founders left xAI (agent infra) months ago to work on always-on, long-horizon agent deployment.
  - **1) The loop is the product**: progression RL-for-models → harnesses → loops. Origin story: "Clawbot" (now **OpenClaw**) — AJ's loop that negotiated car dealers against each other via Reddit/inventory data with a verifiable stop condition ("lock in when the price is right"). Models were effectively trained for OODA loops (1970s USAF concept): tools + observations; signal quality determines loop success rate; the verifier calibrates it.
  - The second loop: feed the first loop's artifacts back into the signal — "looping around" for continuous improvement.
  - **2) System distillation is the moat**: each loop generates info about harnesses, profiles, evals, models, resources, tools, environment. Analogy to RL *data recipes* — we lack the equivalent for harnesses/AI systems. Proposal: **agent recipes** — reproducible, versioned-in-git, portable, provider/model-agnostic, owned by you but managed by your agents. Failure patterns → judges and evals; repeated behavior → skills and prompts; user frustration → harness extensions and memories.
  - Recipes encode **the taste of the maker** ("what would Miranda from The Devil Wears Prada do") — using someone's recipe imports their taste, including *why* they arrived at it. Early release: **pi recipes** (built on the pi harness + Harbor for evals) — "similar to what skills used to be in 2025, but a step forward."
  - **3) Value of work per watt**: the Cursor/Cognition arc (best product → best evals → best models) as the template for every vertical (support, legal, research). Measure the value, then verify you're getting a good deal on it; frontier is only discovered by running in prod, then the research problem is making it economically viable.
  - Worked example — talent-sourcing agent: traces reveal it cold-messages Big Tech employees instead of finding hidden gems ("an agent thinks: John Carmack is great, why not reach out?") → pattern-cluster the behavior → agent-built judges/evals with the human only *calibrating* ("do you agree with this judgment?") → recipe candidate diffs → offline evals → A/B (multi-armed bandit) in prod → promote. "You don't need the human to build the evals — you need them to calibrate the evals."
- **Notable quotes**: "The loop is the product. System distillation is the moat. Value of work per watt is the score."
- **Tools/links mentioned**: pi harness, pi recipes, Harbor (evals), OpenClaw/Clawbot, OODA loops.
- **Attendee note match**: none (matches sessions_compact: "Autoresearch in the wild — Roland Gavrilescu, Julian Bright").

## The Factory That Taught Itself to Remember — Rushab, Machinecraft *(pre-recorded)*
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=24488s
- **TL;DR**: A 100-person Indian thermoforming machine factory with no ML team built "Aera," a 36-agent, biology-inspired company brain that runs its entire go-to-market from a Cursor tab — with no model training at all.
- **Key points**:
  - Three generations of company knowledge lived in exactly three brains (grandfather → father → him); every departing employee took "a chunk of our brain" — "we weren't scared of competitors, we were scared of forgetting."
  - Domain messiness: same thermoforming core serves seven verticals (hydroponic trays, spa bathtubs, EV panels, medical casings, packaging…) — seven different buyer universes.
  - Build: fed *everything* (years of quotes, drawings, payment schedules, timelines, email threads — hundreds of GB of private history); **never trained a model, no GPUs, no fine-tuning** — chunked history, off-the-shelf models extract facts, stored as vectors + a relationship graph. "The brain isn't a smarter model — it's a really well-organized memory."
  - Biology-inspired architecture: senses (who is it talking to), a gut (digest documents into facts), memory, a dream cycle, and an immune system against bad information — "evolution already solved staying coherent over time; we copied the homework."
  - Why 36 agents, not one mega-prompt: "one prompt that's supposed to do everything ends up doing everything badly." A pantheon of specialists: Athena runs the room, Prometheus owns the sale, Plutus prices, Hephaestus knows machine specs, Veritas fact-checks, and Mnemon guards corrections ("the second a human fixes something, it stays fixed forever"). They hold meetings and argue to a single answer — "a boardroom that never sleeps and has no ego."
  - Runs nine daily go-to-market jobs: grounded outbound emails, cross-checked account briefs, quotations, swipe-left/right outreach mode, dead-lead revival ("blast from the past"), inbound replies, fit qualification…
  - Interface: **one Cursor tab**; under the hood a real stack — vector DB, relationship graph, CRM, three model providers picked per job, Google tools, document ingestion, comms channels, and monitoring.
- **Notable quotes**: "We weren't scared of the competitors. We were scared of forgetting."
- **Tools/links mentioned**: Cursor, vector DB + graph + CRM stack, multi-provider model routing.
- **Attendee note match**: none.

## Autoresearch in a Multi-Agent AI Village — Erina Karati (with Arunachalam Manikandan), Supercell AI Innovation Lab
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=24900s
- **TL;DR**: Project Paradox's stateful game agents (memory, emotions, trust) drift over long social horizons — so they wrapped the village in an autoresearch loop that runs controlled scenarios, scores society-level behavior, and mutates only a small policy surface.
- **Key points**:
  - **Project Paradox** (built with teammate Arunachalam Manikandan at Supercell's AI innovation lab): modular framework for autonomous game agents that move with intent, manipulate objects, react to events, and start conversations; developers can add actions.
  - Stateful architecture: per-agent memory namespaces backed by RAG (no bleed between agents); emotion as a small vector (joy/sadness/fear/anger/disgust); belief/trust scores toward other agents and the player (LLM decides up/down/no-change per interaction); importance-scored memories (the murder-vs-dinner example) cached separately above a threshold.
  - Failure mode: short-term play works (picnic demo — agent plans, fetches pastry, replies in context), but over long horizons **social consistency decays**: the mango-sale rumor loses its source, "might leave" hardens into "is leaving," agents know facts but fail to use them when planning.
  - Autoresearch as a **meta-system outside the village** (not another villager): define controlled scenarios → run simulation → collect structured traces (observations, conversations, memory writes, retrievals, belief updates) → score → propose a *constrained* change to the agent protocol → rerun → keep only if society-level behavior improves; otherwise revert. "We were no longer evaluating one answer — we were evaluating an entire run."
  - Scenario suite examples: public-fact diffusion (bakery closing — do the right agents learn it, retain the source, replan?), rumor uncertainty preservation, group replanning around a blocked route.
  - **Balanced scorecard**, not one "agent quality" number: diffusion reach, provenance/source retention, uncertainty preservation & false-certainty rate, action consistency & time-to-replan, privacy containment — optimizing one alone breeds oversharing or stale-memory noise; the scorecard "keeps the system honest" against gaming.
  - Keep the **editable surface small**: freeze harness, scenarios, metrics; expose only memory-writing policy, retrieval policy, communication prompts, belief/trust rules, source attribution, replanning triggers — "the difference between the LLM writing random patches and searching a controlled policy space." Rollback is not optional (faster fact-spread can leak private info; higher recall can increase staleness).
  - Lessons generalize: support agents need policy provenance/supersession; assistants need commitments; research agents need citations and contradiction handling; coding agents need long-running context — "all these systems maintain state over time, and state affects future action."
  - Post-loop, the mango question finally got an in-context answer. Careful claim: "the right kind of surface to expose," not "the system generally improved."
- **Notable quotes**: "Long-horizon agents need experiments, not just prompts." / "Memory is not enough."
- **Tools/links mentioned**: Project Paradox, RAG memory namespaces, Karpathy's autoresearch framing.
- **Attendee note match**: none.

## HTML Is All You Need: Coding Agents for Slides, Docs, and Video — Amol, Nori Agentic *(pre-recorded)*
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=26182s
- **TL;DR**: Agents aren't bad at graphics — canvas tools are the wrong medium; give the model HTML (its native, structure-first language) and it can build decks, docs, and even video end-to-end from your company data.
- **Key points**:
  - "Coding agents can do almost anything — the name is just bad marketing"; the trick is thinking like an agent.
  - The world pours ~**34,000 human-years/day into slide decks**; a 10-hour deck should take ~25 minutes once formatting/branding/fiddling is removed.
  - PowerPoint/Figma/Canva are built for human hands and eyes (click-drag-snap); hand those to an agent and you get overlapping garbage — skeptics conclude "agents can't reason about space" (ARC-AGI framing; Simon Willison's pelican-on-a-bicycle SVG test).
  - Counter: "it's not the model, it's the medium" — a human couldn't handwrite a pelican SVG either ("a wall of numbers"). HTML has layout semantics built in, billions of training examples, renders everywhere; the model never places a coordinate. Same pelican prompt in HTML: "same bird, but in a structure the model can reason about" — readable, themeable, editable.
  - Decouple editing format from presentation mode: nobody cares how you got to presentation mode; edit in HTML, render to PDF/PPT later. They build board decks, sales decks, branded docs, and videos this way — "what you're watching is just HTML and CSS, literally divs all the way down."
  - A beautiful deck is worthless without content: give the model access to call transcripts/emails and it builds the deck end-to-end (Nori Sessions; "I've built entire board decks from my phone on the subway" because the Noribot lives in the company's fabric).
- **Notable quotes**: "Stop thinking like a user. Think like the model. Give it the right language — and for graphics, all you need is HTML."
- **Tools/links mentioned**: Nori Sessions / Noribot, Simon Willison's pelican benchmark, SVG-vs-HTML comparison.
- **Attendee note match**: none.

## 10X: Reimagining the Mobile Dev Workflow — Zion *(pre-recorded)*
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=26620s
- **TL;DR**: We swapped the engine (AI) without redesigning the factory: mobile teams will only feel 10x when designers, PMs and QA iterate directly with agents on cloud-sandbox simulator builds instead of ping-ponging through Figma-dev-QA cycles.
- **Key points**:
  - Electric-motor parable: factories saw little gain replacing steam engines 1:1; the 10–30x came when small motors per machine let them rearrange the floor around the workflow. "AI sped up code but didn't eliminate the friction — the iteration."
  - Current flow: PM ↔ designer ↔ user ↔ dev ↔ designer ↔ QA ↔ dev — every iteration is context-switch, waiting, synchronization.
  - Vision: one tool, one codebase — designers design *on code* and send devs a PR; QA iterates with the agent itself via a simulator link ("tell it exactly what to test and what to fix").
  - Why not local toolchains (Xcode/Android Studio for PMs = 200GB and pain) or CI (20–40 min builds are unusable in an agent loop)?
  - Answer: **cloud sandboxes for mobile** — agent-driven per-iteration micro-VMs booting in ≤30s, building the app, streaming a simulator into the in-chat browser (Claude Code / Codex / Cursor); devs run 3–4 VMs in parallel; PR → QA → straight to store review.
  - Demo flow: chat on the left, live app on the right; designer iterates conversationally, sees changes immediately, then has the agent open a PR.
- **Notable quotes**: "Not only using AI, but using AI to change the workflow — that is how we become 10 times more productive."
- **Tools/links mentioned**: cloud sandboxes/micro-VMs, Xcode/Android Studio (avoided), Codex/Claude Code/Cursor as the front end.
- **Attendee note match**: none.

## Closing Keynote: Own the Verdict (Accountability, Alpha & Cognitive Debt) — Addy Osmani
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=28020s
- **TL;DR**: As agents outproduce human review capacity, the engineer's scarce contribution becomes evidence-backed judgment and accountability — avoid cognitive debt, cognitive surrender, and orchestration tax; "explain it or don't ship it."
- **Key points**:
  - Future engineer = the person who chooses what's worth doing and owns the evidence, understanding, and **verdict** (ship / block / redirect / accept risk) on automated work: "quality produces evidence; a verdict assigns responsibility."
  - Cites Boris Cherny's rebundling of roles around the work (prototype, build, sweep, grow, maintain): the question shifts from "what's your title" to "what part of the system can you own."
  - Arc of the conference: harness engineering (model + context/tools/fs/git) → loop engineering (systems that keep prompting, checking, remembering) → software factories (Dex's talk) — humans remain the highest-leverage checkpoint.
  - Sonar 2026 survey data: AI-assisted code is no longer marginal; **~96% of engineers distrust AI code but only about half always verify before committing** — "distrust without bandwidth"; clean vs messy repos had similar pass rates but clean code used fewer tokens and caused fewer revisits (clean code now helps the next *agent*).
  - **Alpha & decay** framework: alpha = your gap over current models; decay = the clock on it ("the half-life of an edge might be one model release"). Speed and recall already decayed; verification is moving into harnesses; taste decays slowly but still decays. Quotes Paul Graham (choosing what to make) and Mitchell Hashimoto: "taste is the ability to make high-quality qualitative judgments where no objective metric exists yet" — but beware taste as "a magic word for whatever we don't want to explain."
  - Three failure modes: **cognitive debt** ("the erosion of your understanding and memory around how to solve problems" — the gap between code that exists and code any human on the team genuinely understands; delegation depth matters as day-scale parallel work streams outrun comprehension); **cognitive surrender** (Wharton study: when AI was wrong, **73% of people still picked the wrong answer and felt more sure** — borrowed confidence); **orchestration tax** ("your cognitive bandwidth does not parallelize" — design your attention like a system).
  - Operating model: agents run the inner loop (investigate, implement, test, report — capability); the outer loop is engineering (decide, verify, approve, own — agency). Boundary = "evidence and responsibility," not "human looks at AI output." Agency ladder tops out at *discernment* — deciding which paths deserve ownership at all.
  - Rule: **"Explain it or don't ship it"** — someone must understand the work well enough to defend it (OWNERS-file thinking for architecture). "The agent can follow your runbook, but it can't inherit the consequences."
  - Optimistic close: every time software got easier (high-level languages, frameworks, cloud, low-code), demand exploded; agents move the bottleneck from "can we build this" to "should this exist and can we answer for it."
- **Notable quotes**:
  - "Skills earn leverage. Accountability turns leverage into trust."
  - "The half-life of an edge might be one model release; the half-life of a signature — your credibility — is much longer."
  - "Build the factories, keep the lights on, own the verdict."
- **Tools/links mentioned**: Sonar 2026 developer surveys, Wharton over-confidence study, Boris Cherny's role taxonomy, Homer Simpson gag.
- **Attendee note match**: "Cognitive debt. The erosion of your understanding and memory around how to solve problems. 17% lower comprehension when you lear through AI-generated code, 50% vs 57%. Anthropic, 52 engineers." → his cognitive-debt section (definition quoted almost verbatim from his slide; the 17%-lower-comprehension / 50-vs-57% Anthropic 52-engineer study was on the slides). Their links https://addyosmani.com/blog/ and the Kaggle "New SDLC with vibe coding" whitepaper are his resources.

## Trends in AI: The Cost of Intelligence — George Cameron & Micah Hill-Smith, Artificial Analysis
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=29120s
- **TL;DR**: Token prices per fixed intelligence level fall 5–10x/year, yet cost per task is exploding as agentic workloads consume hundreds of thousands of (mostly input) tokens — cache-hit pricing and task archetypes are the new decision framework.
- **Key points**:
  - Artificial Analysis benchmarks the full stack (chips, clouds, models, agents) for intelligence, speed, cost; **Intelligence Index v4.1** synthesizes nine evals — "the best one number for the AI race." **Claude Fable 5 is on top** (they joked about removing the "not currently available" tag after today).
  - Frontier concept: most foreseeable AI tasks are still beyond today's models, so attention concentrates at the frontier; but the set of tasks *inside* the frontier grows monthly, and there you can spend 10–1,000x less for the same work.
  - Open-weights gap: a **consistent 3–9-month lag** behind the overall frontier for three years — "within 9 months of Mythos being announced, someone will give away a model as smart as Mythos. Hold us to that."
  - Token prices per intelligence band keep falling 5–10x/year (log scale) — and it's hard to find any task where a model 10 index points lower wins. Yet **cost per task is rising**: GPQA Diamond runs fractions of a cent to ~50¢; their coding agent index and new **AA Briefcase** agentic-knowledge-work eval see **$20+ per single task** (the most expensive Briefcase task is several times that). Claude Sonnet 5 (released the day before) used >200K output tokens per task.
  - AA Briefcase: four private scenarios of realistic professional work (weeks of human-equivalent effort), environments of thousands of messy files, Excel, unstructured docs, emails, Slack; graded on rubric correctness, analytical quality, presentation. Progress demo on a commercial due-diligence task: GPT-4o basic slide → o3 bullet points → Opus 4.8 / Fable 5 with real analytical rigor and presentation.
  - Cost drivers: token price (two orders of magnitude between Fable 5 and workhorses like DeepSeek V4 Flash / GPT-OSS-120B), number of turns (hundreds of tool calls exploring the environment), token efficiency/verbosity, and — most underrated — **prompt caching**: the vast majority of agentic-task tokens are *input* tokens; cache discounts range ~80–99% (typically ~90%), so "start with the cache-hit price" when estimating agentic costs.
  - Decision framework: **no-ceiling tasks** (most knowledge work — smarter is always better; pay along the Pareto frontier) vs **ceiling tasks** ("how much did I spend on Stripe fees last month" — find the minimum sufficient intelligence and take the cheapest model to its left). Intelligence-vs-cost-per-task is "the most important chart for understanding AI in 2026" (in 2025 it was just the intelligence bar chart).
- **Notable quotes**: "Token prices fall 5 to 10x every year for each fixed level of intelligence — and yet we've never spent more per task."
- **Tools/links mentioned**: artificialanalysis.ai, Intelligence Index v4.1, AA Briefcase, GPQA Diamond, coding agent index.
- **Attendee note match**: "Artificialanalysis.ai : cost per task vs intelligence index" → precisely their closing chart and thesis (intelligence vs cost-per-task Pareto frontier, task archetypes with/without an intelligence ceiling).

## Closing Keynote: Evaluating Agents in the Real World — Wei-Lin Chiang, Co-founder & CTO, Arena
- **Video**: https://www.youtube.com/watch?v=4sX_He5c4sI&t=30320s
- **TL;DR**: Arena (of LMArena/Chatbot Arena lineage) launched an agent mode that collected 1M+ real agentic traces in a month and turns explicit, implicit, and environment signals into a causal, sliceable agent leaderboard — where Fable 5 currently leads.
- **Key points**:
  - Background: UC Berkeley PhD on robust scalable evals; early LLM-as-a-judge work (2023) and Chatbot Arena. Arena's mission: "measure intelligence in the real world," tracking every breakthrough (GPT-4 era → o1 reasoning → Nano Banana, which **first tested in Arena under a code name** → Veo/video → Opus 4.5/4.6 agentic-coding leap → Fable → GLM 5.2 as an open-source milestone).
  - Scale: **10M monthly visitors, 700M conversations** across text/vision/image/video/code/agents; **$100M annualized revenue eight months** after launching the eval product; free leaderboard at arena.ai/leaderboard.
  - Why agents: OpenAI Codex data — agent share of output tokens near 100% internally, >60% across orgs; Codex adoption ~90%+ even in finance/recruiting/legal; token usage heading toward tens of quadrillions; top-1% companies' monthly AI spend per employee already ~$7.4K (~half a SWE salary) — "the stakes of choosing the right model have never been higher."
  - Why it's hard: agents are multi-component systems (model, loop, tools, harness — any piece can break), workflows are complex (build, debug, research, docs, decks), and signals are sparse over long horizons (100 tool calls before success/failure is known).
  - **Agent Arena** (launched a month ago): real product with file-system tools, web search/fetch, image/speech generation, terminal access (Claude-Code-like harness); GitHub connectors coming. 5.7M tool calls in one week (bash #1 at ~46%); real sessions: movie watchlist apps, debugging AV control systems, RAG pipeline architecture — hundreds of turns.
  - First month: **1M+ agentic traces**; >half work-related/professional; agents wrote **50M+ lines of code** (Python, Markdown, HTML, JS). Demo: "download Google's Q1 earnings and make a PowerPoint" → agent searches, writes Python, emits a downloadable deck → per-turn "was this task successful?" prompt.
  - Methodology: mine three signal classes — explicit (user success/fail votes), implicit (downloads, praise, complaints), environment (did commands succeed) → aggregate into signals (task success, praise, compliance, durability, bash recovery, hallucination) → each yields a ranking → combined leaderboard. Formally a **randomized controlled trial intervening on agent components** to measure causal effect of the orchestrator model (extensible to harness/system-prompt/tool interactions); technical blog published.
  - Current standings: **Fable 5 #1** (+14% net improvement over the model average), then Claude Opus and GPT-5.1-high. Slice-ability: GPT-5.1 stronger on "GDP tasks" (economically valuable professional work), Gemini better on consumer use; cost analysis: Fable best at ~$10/session on the Pareto frontier, GLM 5.2 most efficient; same-list-price models differ in real token burn (GPT-5.1 uses fewer tokens than Opus for the same task).
  - Advice: log all agent-user interactions, mine them for outcome metrics tied to your business, and choose models on *your* task distribution; roadmap: connectors, live evals on real repos, richer signals, rubrics, user-defined criteria. Hiring.
- **Notable quotes**: "The best evaluation should be grounded and measured in real-world use cases."
- **Tools/links mentioned**: arena.ai / arena.ai/leaderboard, Agent Arena, LLM-as-a-judge paper, Chatbot Arena, OpenAI Codex adoption data, Ramp spend data.
- **Attendee note match**: "https://arena.ai" + attached leaderboard photo (IMG_2752) → this closing keynote; the stream title's "Arena."

---

### Stream housekeeping segments (not talks)
- ~t=674s: Day 2 opening by MC Tejas Kumar (IBM): 7,000 attendees, 18 tracks, day-1 recap (swyx on loops, Teresa on reliability/30x gap, Daksh's 1M AI-generated PRs — "Claude generates 3x more auth-bypass-vulnerable code"), daily print newspaper, sponsor thanks.
- ~t=5752s and ~t=27851s: sponsor/MC interstitials (afternoon MC: Dena Delias, Oliver Wight Americas); startup battlefield corrected to the next evening.
- The OpenGov (t≈6115s, t≈27030s) and Meta (t≈8160s, t≈12180s) pre-recorded talks each aired twice and were cut off both times.
