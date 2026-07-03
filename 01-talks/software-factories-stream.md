# WF2026: Software Factories & Keynotes — Main Stage Livestream (Day 1)

- **Stream**: "WF2026: Software Factories & Keynotes ft. Microsoft, OpenAI, OpenClaw, Z.ai (GLM), MiniMax, HF"
- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk
- **Event**: AI Engineer World's Fair 2026, Moscone West, San Francisco — Day 1 (June 30, 2026), Main Stage ("Software Factories" track), ~8.5 hours
- **MC**: Ally Howe (member of technical staff, Keycard)

**Overview**: Day 1's main stage traces a single arc: one year after Geoffrey Huntley's Ralph Loop, "software factories" — fully agentic software development lifecycles — have gone from meme to practical reality, and the fight is now over how to build them without producing slop. swyx opens with loops as *the* core AI-engineer skill ("the loop that makes loops"), Microsoft's Pablo Castro grounds factories in knowledge (intrinsic/extrinsic/learned), and OpenAI (Huet/Embiricos, plus OpenClaw creator Peter Steinberger) argues attention — not tokens — is the new bottleneck. Open-weight labs Z.ai (GLM-5.2 + ZCode) and MiniMax (M3, via Hugging Face's Thom Wolf) show the frontier commoditizing. The afternoon splits into optimists building factories (Factory, Warp, Antigravity, Cursor, Notion, Greptile's 1M-PR data) and skeptics engineering guardrails (Charlie Holtz's "orchestras not factories," Kyle Mistele's control loops, Dex Horthy's "harness engineering is not enough," Erik Meijer's provably-safe agents). The livestream also cut away to expo/leadership-stage segments during breaks (Turbopuffer fireside, Resonate, OpenGov, BAML, AgentCraft, and several short expo demos), some of which aired more than once.

Note on sources: talk titles and speaker names are corrected against the official session metadata; auto-captions garble many names (e.g. "Jack Sworthis" = Dex Horthy, "Eric Meyer" = Erik Meijer, "Grapile" = Greptile). Timestamps are the start of each talk, ±30s.

---

## The Highest Loop — swyx, AI Engineer / Latent Space

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=50s
- **TL;DR**: Opening keynote framing the conference: AI engineering is a stack of loops — token → chat → tools → goals → automations/cron jobs → software factories — and the AI engineer's core skill is knowing which loop level you're working at and when to move up or down.
- **Key points**:
  - Progression: "In the beginning there was the token. Then there was the chat. Then we learned to use tools. Then we learned to set goals... these days we're all about automations" — cron jobs, loops, and (today's track) software factories.
  - References his essay "Loopcraft": defining what loops you work in is a core AI-engineer skill — go *up* a loop for productivity/scaling inference, go *down* a loop for reliability and bug-fixing. "It's literally just a stack of while loops."
  - Human analogy: heartbeat → talking → tools → work → tiny teams → the collective project of human civilization; agents that work in one domain are generalizing — hence new vertical tracks this year (AI in healthcare, finance, GTM, forward-deployed engineering). 18 tracks total.
  - Growth stats: first AI Engineer 2023, World's Fair 2024 ~2,000 people, 2025 ~6,000; this year aimed for 6,000 and crossed 7,000 attendees. (Joke about the ticket-buying "Gini coefficient" going the wrong way.)
  - The conference itself is the highest loop: "the highest loop is where humans come together to figure out what the next loop is — the loop that makes loops." Summits in NYC, Paris, Singapore, Melbourne, Miami; hiring a partnerships team to franchise them.
- **Notable quotes**:
  - "The highest loop of all... is where humans come together to figure out what the next loop is, right? The loop that makes loops."
  - "I'm not going to apologize for good content — it's up to you to route yourself as to which level you're currently blocked on."
- **Tools/links mentioned**: Loopcraft essay (Latent Space)
- **Attendee note match**: "Swyx: loops→ sw factories" — exactly this talk's thesis: the progression from single agent loops through automations to software factories, framed as loop-stacking.

---

## Software Factories track intro — Ally Howe (MC), Keycard

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=510s
- **TL;DR**: The MC frames the track: one year after the Ralph Loop, five industry advances make now "the single largest inflection point for software factories."
- **Key points**:
  - A year ago Geoffrey Huntley released the Ralph Loop — worked autonomously overnight, but was recommended for greenfield only and "got you about 90% of the way there."
  - What changed since: (1) model vision improved (models can see/verify work), (2) richer tool ecosystems (agents reach real production data), (3) context windows + memory improved (loops track prior work), (4) reasoning improved (more sophisticated tasks), (5) AI security best practices emerged (safe enterprise autonomy).
  - "Software factories are no longer a vision for the future. They've become a practical reality." The day's speakers will "separate what's real from what's hype... and how to build software factories that produce real results, not slop."
- **Attendee note match**: none (context for the whole track).

---

## On AI and Knowledge — Pablo Castro, Microsoft (CVP & Distinguished Engineer)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=660s
- **TL;DR**: A taxonomy of agent knowledge — intrinsic (in the weights), extrinsic (RAG → company-wide grounding), and learned (agent optimization loops) — mapped onto Microsoft's agent stack: GitHub → Foundry → Microsoft IQ → Agent Optimizer.
- **Key points**:
  - **Intrinsic knowledge** (parametric memory) started the exponential: IntelliSense (1996) → ML-ranked IntelliSense 22 years later → GitHub Copilot 3 years after that (pre-ChatGPT) → Cursor/Copilot X → Opus 4.5 late last year → "incredibly successful software like OpenClaw comes out to existence with not a single line of code written by hand."
  - Microsoft's agent platform: build in GitHub (with a contextualization system for grounding); hosting/observability/management in Microsoft Foundry, which offers thousands of models. Announced the day before: **Claude in Microsoft Foundry is generally available**.
  - **Extrinsic knowledge**: RAG evolved along two dimensions — from isolated datasets to company-wide "ambient" grounding, and from simple vector search to sophisticated retrieval systems.
  - **Microsoft IQ** = a set of grounding entry points: Work IQ (SharePoint docs, email, calendar, chats, people graph), Fabric IQ (data warehouses, lakes, Power BI), Foundry IQ (push your own data for agent grounding), Web IQ (public web).
  - Retrieval: combined methods beat any individual method in evals (Azure AI Search tech behind Foundry IQ). Foundry IQ is layered — top level "just deal with my PDFs" (auto chunking/vectorization/ranking), bottom level full control (quantization, indexing algorithms, lexical retrieval) in the same stack.
  - **Agentic retrieval** layer reflects on whether the information need is satisfied before returning; consistently beats single-shot on hard cases across metrics like evidence recall and answer completeness. Demo: knowledge base built from blob-storage PDFs + Parquet tables + web; **every knowledge base is an MCP server** (connect any harness, no glue code). Token efficiency is a design goal (most information-dense answer, fewest tokens).
  - **Learned knowledge**: Satya's "people and agents compound" learning-loop idea materialized as the **Agent Optimizer** in Foundry: externalize agent config (instructions, tools, skills), `eval generate` builds a task-adherence eval from traces, `optimize` hill-climbs candidates ~45 min in a GEPA-style loop, `optimize apply` swaps in the winning config — instructions "emerge out of the hill-climbing process," not handwritten.
- **Notable quotes**:
  - "For a hot second as an industry, we thought that if we could get really good at computing cosine similarity between vectors, we were all set for retrieval. It turns out things are never that easy."
  - "This is a real learning loop materialized in practice."
- **Tools/links mentioned**: GitHub, Microsoft Foundry, Microsoft IQ (Work/Fabric/Foundry/Web IQ), Azure AI Search, Foundry VS Code toolkit, MCP, ai.azure.com
- **Attendee note match**: "Pablo Castro MS: AI & Knowledge, intrinsic, extrinsic, MS Agent stack w IQ/Foundry/learning loops" — decoded: the talk's three knowledge categories (intrinsic = model weights; extrinsic = RAG/context engineering via the IQ family; learned = Agent Optimizer learning loops), delivered on the Microsoft agent stack (GitHub + Foundry for hosting/models + IQ for grounding).

---

## The Golden Age of AI Engineering — Romain Huet & Alexander Embiricos, OpenAI

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=1710s
- **TL;DR**: "AI engineers are eating the world": OpenAI's heads of developer experience and enterprise product argue engineering is returning to its roots (problem-solving, not code-writing), walk through Codex's open, layered stack, and pitch "value maxing" — cost efficiency, speed, and cloud-run agents.
- **Key points**:
  - Counter-narrative to "engineers are going away": "software ate the world, then AI ate software... now AI engineers are eating the world." Engineering was never about writing code; it's science + design + taste + judgment + imagination.
  - Shipping cadence: a new model every ~15 months before, now roughly **every six weeks**; last week they launched a preview of the **GPT-5.6 series**.
  - Evolution of the craft: completion → inline prediction → Cmd-K → models testing their own work → models taking on long, hard goals until done. Huet's Dev Day 2024 demo (o1-preview building a drone interface) couldn't verify its own work — "three times out of four" odds; by Dev Day 2025 models tested their own work live.
  - **Codex app**: chat-first + a powerful collaborative UI when you need to inspect/steer ("most of the time you just want to talk and let them cook"). Controversial internally — "I will never leave my terminal" people now use it. Argument: a CLI can't host a collaborative interface, and an IDE has the order wrong (code-first instead of chat-first). Favorite ships: Codex app, goal mode, remote.
  - **Open layered stack**: (1) same models via the same Responses API OpenAI itself uses — when Codex needs something new (e.g. **compaction** for long-running tasks) it gets baked into the API first; (2) **open-source Codex harness** (inspect/fork/adapt; models not hardcoded — use an open model with the same agent loop; harness is used in post-training so models learn on open-source tool environments; Open Code team reused parts, e.g. sign-in-with-ChatGPT); (3) **app server** (open source, the actual path for the VS Code extension and Codex app — community example: Dimillian's Codex Monitor, whose author now builds Codex for iOS at OpenAI); (4) app-layer extensible primitives: in-app browser, plugins (browser use & computer use are themselves plugins), open-source role-specific plugins (data science, design); agents.md as a shared file format.
  - Subscriptions work in Open Code, Pi, Droid, **OpenClaw**, Xcode, JetBrains — "a meaningful part of how people use these tools."
  - **Value maxing** (vs token maxing): GPT-5.6 tops terminal-bench; **GPT-5.6 Terra** delivers GPT-5.5-level intelligence at half the cost; **Luna** beats notable models at $1/M input, $6/M output tokens. Speed: GPT-5.3 Codex Spark showed what speed unlocks; **GPT-5.6 running on Cerebras at 750 tokens/sec** ships next month — "a substantial PR written in ~10 seconds," or 5-6 parallel approaches in the time of one.
  - Cloud: laptops left open so agents keep working is an anti-pattern; Codex Cloud due for major upgrades; the local/cloud distinction should disappear — one agent that picks its environment. Theo's tweet predicting this: "much sooner than six months."
- **Notable quotes**:
  - "We're not building one system for OpenAI and a second system that's simplified for developers. At every layer, we actually use the thing that we give to you."
  - "I know some people think chat is dead. I think chat is underrated."
  - "The goal is squarely not to automate engineers... the product shape we want is one that maximally empowers engineers."
- **Tools/links mentioned**: Codex app / CLI / Cloud / iOS, Responses API, agents.md, app server, Open Code, Pi, Droid, OpenClaw, Xcode & JetBrains integrations, Cerebras, terminal-bench
- **Attendee note match**: "OpenAI: Romain Huet / alexander embiricos. Evolution. Goal and loops." — decoded: the "evolution" is the completion→goals capability ladder; "goal and loops" refers to goal mode and connecting agents to the loop before coding (why work exists) and after (review/deploy) so they can begin and land more work.

---

## Guest keynote: Better Loops — Peter Steinberger ("the claw father", OpenClaw), OpenAI

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=2880s
- **TL;DR**: The creator of OpenClaw (introduced by OpenAI as a special guest) on moving from juggling 10 terminals to managing a long-running manager agent: the bottleneck moved from tokens → compute → attention, and the next engineering problem is designing the loops and harnesses, not watching agents.
- **Key points**:
  - In January he ran 10+ terminal windows, "always waiting for one to finish so I could steer the agent" — "I thought I was orchestrating; really I was polling. I was the scheduler, the router, and the memory."
  - Now: "I manage the manager of a small company of agents" — one long-running manager delegates to a team of workers; he drops down to pair only on tricky work.
  - Three enablers: (1) server-side compaction made long-running tasks reliable (stopped optimizing for fresh sessions), (2) coordination — one thread creates and steers projects, (3) automation — triggers wake the same manager. "Persistent context, delegation, and triggers. There's your loop."
  - Bottleneck migration: tokens ("I fixed that by joining OpenAI" — laughs), then compute (fixed with test boxes so agents run tests on separate machines), now **attention** — "unlike tokens or compute, I can't simply add more of it. The most important skill today is deciding where to spend it."
  - Watching agents generate code is now "a little bit of a waste of time" — latest models understand intent well enough. Example loop: issue filed on an OSS project → manager wakes, checks it against project goals/notes/vision → spawns worker → worker investigates/implements/tests → another agent reviews → manager returns a PR + original issue + diff + maybe a video or a running build to VNC into → human reviews once, leaves a note, approves.
  - "The agent runs the inner execution loop. I set the direction and make decisions in the outer loop." Example: Paul Sault's pinned "chief of staff" wakes every 10 minutes to coordinate GitHub work, creating sidebar threads for him to jump into.
  - The manager shouldn't be tied to a laptop or trapped in a session: agents should connect to any of your machines, know which work is cloud vs local, be steerable from Slack/text. "Why can't I talk to my agent and have it design the whole loop for me? We haven't solved that yet." Models are advancing faster than the harnesses and organizations around them.
- **Notable quotes**:
  - "I thought I was orchestrating. Really I was polling."
  - "The future is not 20 terminals, it's better loops. Let's build them."
- **Tools/links mentioned**: OpenClaw (gateway + nodes), Codex (host-to-host work movement)
- **Attendee note match**: "Peter S: tokens compute attention. One agent any surface. Better loops." — decoded: "tokens compute attention" = the three successive bottlenecks he described; "one agent any surface" = the manager agent reachable from any machine/Slack/phone rather than a session trapped in one app; "better loops" = his closing line.

---

## GLM-5.2: Frontier Intelligence, Open Weights. — Zixuan Li, Z.ai (remote)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=3420s
- **TL;DR**: Z.ai's first public introduction of GLM-5.2 — an open-weight model they place between Opus 4.7 and 4.8 on the hardest coding/agentic benchmarks — plus the case for open weights and a "one more thing": ZCode, their own harness.
- **Key points**:
  - Dialed in remotely (visa issues — swyx: "the very first World's Fair I wasn't allowed back in the country for my own conference"); Z.ai team at their expo booth.
  - GLM history: "General Language Model" (autoregressive blank infilling) paper from 2021 — one of the first labs exploring large models alongside OpenAI/Anthropic/DeepMind; the architecture is retired but GLM survives as the brand.
  - **GLM-5.2** specializes in coding and agentic tasks: on hardest problems (e.g. terminal-bench 2.1, long-horizon tasks) "it's somewhere between Opus 4.7 and 4.8," a significant improvement over 5.1.
  - First time adding a **"high" thinking level** (thinking budget control) — they care about token efficiency as tasks get harder; even the **non-thinking** GLM-5.2 beats the 5.1 thinking model.
  - More than a coding model: trained on GDPval, math, role-play, general chat; leads other open-weight models on the Artificial Analysis intelligence index and is close to frontier.
  - Why open weights: (1) security/control/trust — enterprises and Western governments can run on-prem via Hugging Face; (2) diversity — fine-tuning for legal/finance/security (Harvey fine-tunes GLM-4.1 and is considering 5.2); (3) co-design — customers need to see architecture and training recipe to make bets; credits Unsloth, Ollama, and "individual super developers" plus application builders like Peter [Steinberger].
  - Tech blog shares the Hugging Face repo, chatbot/API access, a **coding plan** subscription (à la Codex/Claude Code plans), and the training pipeline/recipe.
  - **ZCode** announcement: Z.ai's own harness, built for GLM-5.2 but supporting all frontier models, bring-your-own-key; operations similar to Codex (goal mode, compaction techniques).
- **Notable quotes**:
  - "Even without thinking, the non-thinking model is better than the 5.1 thinking model."
  - "You are the true hero" (to the open-source community).
- **Tools/links mentioned**: GLM-5.2 (Hugging Face repo, tech blog, API, coding plan), ZCode, Artificial Analysis index, terminal-bench 2.1
- **Attendee note match**: "Z.ai: open weights sota. ZCode" — decoded: GLM-5.2 as state-of-the-art open weights (between Opus 4.7/4.8 on hard agentic benchmarks, top open-weight on Artificial Analysis) and the launch of the ZCode harness.

---

## Thom Wolf keynote (MiniMax fireside) — Thom Wolf (Hugging Face) & Olive Song (MiniMax)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=4260s
- **TL;DR**: Hugging Face's chief science officer interviews MiniMax researcher Olive Song about M3 — a ~400B/20B-active open-weight model with 1M context via MiniMax Sparse Attention and *native* multimodality — and MiniMax's bottom-up research culture.
- **Key points**:
  - Framing: GLM is #2 on Artificial Analysis ("I take Fable out because nobody can use it"), MiniMax #4 — the top open models back-to-back on stage. MiniMax is one of the Chinese "AI dragons" with DeepSeek, Moonshot (Kimi), and Z.ai. Olive's path: PhD at NYU in Yann LeCun's lab (JEPA) → MiniMax.
  - **M3** (released earlier in June): ~400B total parameters, ~20B activated (Wolf cites 428B/23B active); strong coding *and* vision understanding; 1M-token context; unusually cheap.
  - **MSA — MiniMax Sparse Attention**: an index branch selects which context blocks matter, a sparse-attention branch computes only on selected blocks; scalable, simple design. Lineage: MiniMax-01/M1 did 10M-token tasks but weren't agentic; agentic tool-response/multi-round workloads made long context essential. Trillion-token attention "definitely something we can explore."
  - The MSA architecture **was designed by an intern** — "in some labs interns don't have access to the data... we are open to anyone who would like to contribute."
  - **Native multimodality**: trained multimodal from the very first pre-training step (vs adapter bolt-ons, which hurt text performance and don't converge, or mid-training injection, which is recipe-sensitive and doesn't scale). Solved early-collapse via ViT work, interleaved natural data (images/videos kept in place), heavy cleaning/masking, good reward modeling.
  - Research culture: strong shared infra; after releases anyone can propose a project (find weaknesses, build evals), others join for weeks-to-months; results ship into the final training run.
  - Scale of the consumer side: MiniMax apps cover **300M+ people across ~200 countries and over a million companies**; multimodal-AGI was the CEO's plan "even before ChatGPT came out."
  - Open source: plan to keep open-sourcing; community feedback and PRs feed later versions. Multimodal agents unlock reading PowerPoints/unstructured reports, watching long videos then acting with tools (Wolf: "the agent could finally watch my YouTube tutorial").
  - Internal automation: own research harnesses; kernel optimization, auto data pipelines; "Is M3 building M4?" — "Building M3.1." Wants larger-than-trillion models eventually; excited about multi-agent systems and model routing.
- **Notable quotes**:
  - "Who came up with [sparse attention]? An intern from our team."
  - "Our story is model from the first day... that was the dream of AGI, even before ChatGPT came out."
- **Tools/links mentioned**: MiniMax M3 (Hugging Face model card), MiniMax Sparse Attention (published), MiniMax-01/M1, Artificial Analysis leaderboard
- **Attendee note match**: none directly in the notes (MiniMax/HF appear only in the stream title), but this is the "MiniMax, HF" of the stream billing.

---

## Security Track intro — Randall Degges ("Randall Daggs"), Snyk

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=5590s
- **TL;DR**: A short plug for the first-ever World's Fair Security track (sponsored by Snyk): AI-generated code having bugs is old news — the real unsolved problems are deploying autonomous agents you can sleep on, and making AI "secure by default."
- **Key points**:
  - MC framing: the agent supply chain (skills and packages "compromised almost daily"), identity sprawl as agents act on behalf of users/other agents, and scoping agent access — the industry shift from application security to *agentic* security.
  - Randall (transcribed as "Randall Daggs, VP of marketing engineering and AI orchestration at Sneak" — official session metadata lists this slot differently, so treat name/title as approximate): lifelong developer + security professional.
  - Three obstacles to building at scale: (1) AI-generated code has security issues — but so does human code; security in the SDLC is just modern engineering; (2) the harder problem: deploying autonomous agents into production "in a way that allows you to go to sleep easily"; (3) geopolitics-as-security — show of hands on being annoyed when access to Fable got pulled, and on not being able to use the brand-new GPT-5.6 — "fundamentally the biggest problem is being able to use AI fearlessly and have it be secure by default."
  - Security track all day in room 2005 (2nd floor) with presenters from Nvidia, Anthropic, Keycard, and Snyk.
- **Notable quote**: "The biggest problem we still have to solve is being able to use AI fearlessly and have it be secure by default."
- **Attendee note match**: none.

---

## Expo segment (looped interstitial): Agent replayability & "Chronicle" — Tisha Chawla & Susheem Koul

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=5830s (aired repeatedly: ~1:37, ~2:01, again ~2:03)
- **TL;DR**: You can't debug the production agent run you can't reproduce: temperature-0 determinism is a myth, so record every node boundary and replay runs offline. (Official session metadata lists this duo under "FinOps for AI Agents: Who Spent All the Tokens?" — the aired segment focused on replayability; it played multiple times as break filler.)
- **Key points**:
  - Motivating disaster: agent hooked to a broker API told to "sell $1,000 of stock" dumps the raw number into the quantity field → sells 1,000 shares ≈ $190,000 at $190/share; the API returns a clean 200 in 30ms — zero exceptions, dashboards green.
  - Temperature 0 doesn't fix broken reasoning, and isn't even bitwise deterministic on real hardware. Four first-principles reasons: sampling determinism ≠ system determinism; floating-point math isn't associative; **batch invariance** — your request is grouped with whatever else hits the server that millisecond; MoE expert routing depends on batch traffic (capacity overflows reroute tokens).
  - Wrong question: "how do I make the model deterministic?" Right question: "how do I debug and retest a run I can't reproduce?" Distinguish **bitwise determinism** (controllability — you won't get it from a hosted API and don't want it) from **replayability** (rebuild a past run well enough to debug it — that's observability).
  - Record at the **boundary** of each node (what enters/leaves each step — "the meaning of each step, not the packets"), not the network layer (half your agent — local retrieval, in-process tools, memory — never touches the network).
  - Proof of concept **Chronicle**: a `@boundary` annotation around any node (tool call, LLM call, RAG retrieval) records input/output pairs plus model version and code version, freezing the run state as a trace; enables deterministic CI — rerun the exact failure offline with zero model calls. Loop: annotate → record → visualize → understand → fix → replay → verify.
- **Notable quote**: "You don't need the model deterministic. You need the run recorded. You don't freeze the model — you capture what it did."
- **Tools/links mentioned**: Chronicle (their PoC)
- **Attendee note match**: none.

---

## Getting the most out of Codex — Jason Liu, OpenAI (developer experience)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=6370s (stream joins the talk slightly in progress after an interstitial)
- **TL;DR**: A power-user tour of the Codex app as a general work OS, not just coding: pinned threads + heartbeats + plugins + appshots + computer use + a memory vault ≈ a personal team of agents managed by a "chief of staff" thread.
- **Key points**:
  - Six takeaways: (1) compaction works — pin a long thread and trust it remembers; (2) get comfortable talking to your computer — voice is ~3x faster than typing (he has a hand injury and drives dictation with a foot pedal; "Tony Stark isn't typing to Jarvis"); (3) computer use + **appshots** are great context; (4) invest in personal memory — skills to use, skills to automate, plugins to share; (5) treat pinned threads + automations like teammates; (6) **every Codex thread can talk to other threads** → manager threads.
  - **Appshots**: press both command keys → screenshot of the app *plus* the accessibility tree/context; half his conversations are an appshot + "answer this / reply back / make a PR if important / turn this into a skill."
  - Plugins: Slack, Gmail, Calendar, Notion, Linear, Obsidian. Starter prompt: "Triage what's changed around my projects; bring me the important things." Build your own triage/delegation skills and become "the plugin hero" for your org.
  - Working style: sidebar = one pinned thread per project (docs thread, slides thread, OSS community thread, X-feedback monitor); a **chief-of-staff thread wakes every 30 minutes** ("I don't pay for my tokens; on a Pro plan twice a day is very productive"). Babysit a PR: "make sure tests are green, check every hour, address feedback, keep it mergeable."
  - **Remote control**: view/steer every local and remote thread from your phone — edited a launch video via iMovie + Slack feedback loop while out on a bike.
  - Memory base: an Obsidian vault (people/, projects/, agent notes) — QR-code template repo that installs his skills and structure.
  - Outputs: drafts pre-staged for every email/Slack reply; artifacts (PDFs, slides, Excel, docs) open in-app for annotation; new **sites** feature — small shareable apps with Sign in with ChatGPT + databases replacing Google Docs for tracking launches/migrations.
  - No integration? Codex's browser is "built off the same technology we built Atlas with" (auth, background tabs); native apps via computer use over the accessibility tree, running in the background (doesn't take over your screen); can even control an iPhone through screen mirroring. War stories: airline refund via support chat every 5 minutes; form-filling from appshots; DocuSign + sending a fax to his doctor ("I don't recommend this"); Codex testing the Codex app it's building.
  - End state: one monitor thread wakes hourly, reads all of Slack/Twitter (CLI or computer use), spawns/renames/pins new threads per issue, and later messages those threads when the issue resurfaces — "you already have managers."
- **Notable quotes**:
  - "By the end of the year, you're going to feel like Tony Stark."
  - "I've invested so much in my triaging skills that usually I just feel like a manager now."
- **Tools/links mentioned**: Codex app (pinned threads, automations/heartbeats, appshots, remote control, artifacts, sites, browser, computer use), Obsidian vault template (QR/repo), plugins (Slack/Gmail/Calendar/Notion/Linear/Obsidian); companion workshop same day, 2:50pm Track 4
- **Attendee note match**: none in the shorthand (this talk is not in the attendee's notes — worth flagging as a miss for Codex users).

---

## Rise of the Software Factory — Tereza Tížková, Factory

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=7810s
- **TL;DR**: A practitioner's definition of the software factory (the whole autonomous SDLC, not a swarm of coding agents) built on three pillars — agnostic, autonomous, always-improving — with production detail from Factory's missions, validators, model router, and deferred context engine.
- **Key points**:
  - Definition: the whole lifecycle with autonomy — collecting signals (user feedback, logs), prioritizing, orchestrating, executing, validating, testing in production, iterating, *while continuously gaining new knowledge and skills*. Running in production for enterprises like EY and Adobe. Not a coding agent, not even thousands of coding agents — code generation is the easy part; and not a consultancy add-on: "rebuild your organization from the ground up."
  - Why now, not 2023: AutoGPT/BabyAGI had the loop idea but LLMs hallucinated, context was short, reasoning weak, and isolated agent environments didn't exist.
  - **Agnostic**: meet orgs where they work (Slack, GitHub, bring-your-own subscriptions); model-agnostic routing. Cites Coinbase CEO chart: token spend kept growing while dollar spend dropped — via non-frontier defaults, caching, "no limits but show results," and routing. Factory's **automatic model routing**: classify task difficulty (prompt structure, codebase, tools) → pick the cheapest model predicted to clear the threshold → escalate mid-task on failure; saves ~25% (conservative) and also improves reliability (provider failover) and speed (open models are often faster). Caching parity: open models on dedicated compute cache too — "the final price is a pricing decision, not a technical challenge."
  - **Autonomous**: loops are old news; the hard part is defining "done" when criteria are open-ended (example: an agent loop 3D-printing the company logo). "They just need to be verifiable." The "scary chart": autonomous task length keeps growing but reliability lags. **Factory missions** = long-running sessions (one customer mission ran 16 hours; predictions of year-long runs; their missions already run for weeks): an orchestrator writes the conditions, **workers run in sequence** (fresh context, like colleagues handing off) each with parallel sub-agents, then **validators** judge code they didn't write against a **validation contract written before any code**: a *scrutiny validator* (rigorous code/tests/types check) and a *user-testing validator* that clicks through the app in a virtual computer ("in the arena") — catching demos that look right in code but don't work. Validation can be ~40% of a mission.
  - Context: enterprises use hundreds of tools (Figma, Notion, Gmail, Drive, Slack) whose schemas bloat context and cause wrong-tool picks. **Deferred context engine**: progressive disclosure — short tool list + short descriptions, full definitions loaded only when actually needed; nothing removed, just hidden; saves 50%+ tokens at scale.
  - **Agent readiness**: adopting AI is a power law — you succeed big or fail big; unstructured codebases + AI = compounding mess (cites Stanford data). Their readiness framework is a codebase hygiene check (reproducible dev env, tests, docs, linters) with recommended remediations; plugins (packaged reusable skills/context) and auto-updating docs address the "unwritten rules" problem.
  - Humans move up: human computers → programming languages → coding agents → software factories; "we should be deciding *what* to build, not *how*." AI takes the annoying alignment work (status meetings), not the cool work.
- **Notable quotes**:
  - "Software factory is not just a coding agent, and it's not even a swarm of coding agents... generating code is the easy part."
  - "Go touch some grass and let your agents build for you."
- **Tools/links mentioned**: Factory (missions, Droid agent, automatic model routing, deferred context engine, agent readiness framework, plugins, AutoDoc)
- **Attendee note match**: none in the shorthand (attendee didn't note this talk).

---

## Expo segment: Faster browser agents — "Kushan" (ex-founding engineer)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=9100s (short clip also aired ~1:45)
- **TL;DR**: Browser agents are slow because of infra, not models: a compressed markdown representation of the whole page (with change-diff feedback) lets a much cheaper model act in seconds instead of minutes.
- **Key points**:
  - Demo on a browser-agent benchmark: a stock agent takes 10-20 seconds just to click "start" on a 30-step task; his agent completes the same flows far faster on a much cheaper model. "Models are pretty smart, but it's the infra around them that sucks."
  - Representation: full DOM ≈ 20,000 tokens; a screenshot ≈ 1,100 tokens but shows one viewport; his markdown compression ≈ 1,800 tokens for the *entire* page — plus feedback on what appeared/disappeared and why a click failed, so the model can plan long sequences.
  - Examples: downloading an Aadhaar document (Claude got stuck screenshot-scrolling for 2 minutes; his agent "boots and boom, done"); booking a Canadian trekking reservation Claude couldn't date-pick.
  - Plans: open source the project; productize as an API ("give me a URL and your intent"), website, or plugin. Goal: browser agents faster, cheaper, more reliable.
- **Attendee note match**: none.

---

## Expo segment (partial): The Agentic AI Engineer — Mutagent (CEO + Burak, CTO)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=9380s
- **TL;DR**: Apply the agentic loop to building AI agents themselves: an offline loop (build→test→eval→improve) and an online loop (production traces→diagnosis→optimization), automated because humans doing this manually can't scale to hundreds of agents. (Cut off mid-talk by the stream.)
- **Key points**:
  - Manual agent iteration lifecycle (issue → change → maybe vibe-implement → sample generation → trace review → A/B → ship) is slow; the human review/build time is the bottleneck once orgs roll out hundreds of agents.
  - Their "agentic AI engineer" runs the loop itself: starts from a spec for the agent/skill (responsibilities, functions, decision conditions), then generates and evaluates iterations to fit more cycles into the same time window.
- **Attendee note match**: none.

---

## Orchestras, not Factories — Charlie Holtz, Conductor

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=9620s
- **TL;DR**: Principles from watching the best builders use Conductor (a desktop app for managing teams of coding agents), ending with a pointed rejection of the "factory" metaphor: humans should feel like conductors in flow, not line managers.
- **Key points**:
  - Conductor = one interface to manage many coding agents (Claude Code, Codex, etc.) instead of a pile of terminals. Six principles (acronym "STICFO"):
  - **Stay near the frontier**: try new things the day they ship; Conductor itself emerged from being Claude Code power users in February — cloning the repo 5x → discovering worktrees → an internal tool that replaced their previous app (Chorus). If you're not a founder, be the person at your company who knows the latest workflows — the social-graph trickle-down is now 3–6 months too slow.
  - **Don't try to beat the market**: the "near" in near-the-frontier matters — avoid "midwit memeing" (all workflow, no work). Heuristic: ask "why isn't this workflow the default?" (e.g. Ralph loops — if they work for everyone, the labs will bake them in). Only invest in custom workflow where you have real alpha: information about your users or codebase the models don't have (for them: rendering long chats fast → React query optimization).
  - **Create slop-free zones**: parts of the codebase requiring strict human review — their migrations file requires human review in CI; Slack is assumed human-written; docs, CLAUDE.mds, and skills get disproportionate effort ("if you could whisper something in a new intern's ear every time they sat down, you'd put a lot of thought into the whisper"). They've rewritten their app twice for not doing this.
  - **Feed the beast**: the "CIA" (Conductor Internal Agent) — every Slack message, Discord bug report, and meeting recording lands in a Postgres table; agents get a SQL tool and figure out the rest.
  - **Free-range agents**: sandboxes that survive laptop lids, room to explore, APIs to spawn more of themselves. New Conductor version (shipping that week) moves every workspace from git worktrees to cloud sandboxes; adds real-time **collaboration** — see teammates' workspaces and chat inside them live (demo with teammate Caden); his OpenClaw agent "Lord Crandon" has a Conductor API and spawns workspaces from Telegram while he's out. "Collaboration is one of the most important new interface changes this year."
  - **Orchestras, not factories**: "I honestly kind of hate the term [software factories]... we tried this 10 years ago with 'feature factories' and it just doesn't work." Builders have a responsibility to make tools that keep humans in flow.
- **Notable quotes**:
  - "Don't be the person who has an amazing Emacs setup but doesn't actually get stuff done."
  - "I don't want to be in my dark factory... I want to feel like I'm Steve Jobs designing the Mac with a team of amazing humans and AI agents."
- **Tools/links mentioned**: Conductor (conductor.build), git worktrees, cloud sandboxes, OpenClaw, Telegram
- **Attendee note match**: none in the shorthand (the "Cora Every: compounding engineering" line is a *different* talk — Every's Cora/compound-engineering-plugin — which does not appear in this stream).

---

## Expo segment: A factory that taught itself to remember — Rushab, MachineCraft (India)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=10660s (partially re-aired ~3:32)
- **TL;DR**: A 100-person thermoforming-machine manufacturer with no ML team built a 36-agent "company twin" that runs its entire go-to-market from three generations of tribal knowledge — with no model training at all.
- **Key points**:
  - The company's real asset is knowledge (who the customer is, what was quoted in 2019, why one machine needed a weird tweak) that lived in three brains across three generations; employee churn kept walking chunks of the brain out the door.
  - Approach: feed it everything — years of quotes, drawings, payment schedules, timelines, email threads (hundreds of GB of private history). **No GPUs, no fine-tuning**: chunk history, let off-the-shelf models extract facts, store meaning as vectors + relationships as a graph. "The brain isn't a smarter model; it's a really well-organized memory."
  - Biology-modeled architecture: senses (who it's talking to), a gut (digest documents into facts), memory, a dream cycle, an immune system (fight bad information) — "evolution already spent a billion years solving how to stay coherent over time."
  - **36 agents, not one mega-prompt** ("one prompt that's supposed to do everything does everything badly"): a pantheon — Athena runs the room, Prometheus owns the sale, Plutus does pricing, Hephaestus knows machine specs, Vera fact-checks, Memnon guards corrections (human fixes stay fixed forever). Agents hold meetings and argue; one answer comes out.
  - Runs 9 daily GTM jobs (outbound emails referencing real context, account briefs, quotations, swipe-left/right outreach, dead-lead revival, inbound replies, fit qualification) — all from **one Cursor tab**; stack: vector DB + graph DB + CRM, three model providers, monitoring, **213 tools over one protocol** (MCP).
  - Golden rule: "Era drafts, human sends." Engineered memory layers: working memory, pinned facts, episodes (conversations as stories), relationship warmth, and a salience gate deciding what's worth remembering.
- **Notable quote**: "We weren't scared of the competitors. We were scared of forgetting."
- **Attendee note match**: none.

---

## What we learned by analyzing 1M AI-generated PRs — Daksh Gupta, Greptile

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=11080s
- **TL;DR**: Data from >1M PRs/month across Greptile's enterprise customers: fully vibe-coded PRs went from <1% to >25% in a year and are statistically about as good as human PRs — but they fail in *different* ways — so code validation, not human review, is the future.
- **Key points**:
  - Greptile reviews/tests PRs with full codebase context (knowledge base + sandbox execution). Timeline: 2023 tab-complete → 2024 multi-file edits → 2025 increasing autonomy → **December 2025 the turning point: ticket-to-PR autonomous models** (and Twitter tales of polyphasic sleep to keep agents alive).
  - Detecting vibe-coded PRs is hard: GitHub author field attributed to an agent on only ~1 in 100 PRs; better signals: "Co-authored-by: Claude/Codex" description traces ("agents are as narcissistic as humans") and Codex-style branch prefixes. Result: **in April, >25% of PRs reviewed had evidence of being largely/fully vibe-coded, vs <1% a year earlier** — customers include Nvidia, Coinbase, Scale.
  - Quality metrics (millions of PRs, last 2 months of data only, since older agents are obsolete):
    - **Revert rates**: Codex ~1/1,000; Devin ~3.5/1,000; humans ~2.5/1,000 — all small, all in range; stable across PR sizes (no evidence agents only get simple tasks).
    - **Greptile-flagged issues**: P0/P1/P2 rates similar; humans were actually *more* likely to produce P0 errors than Devin/Codex/Claude.
    - **Review rounds to mergeable**: Devin ~2.1, people ~2.2, Codex ~2.5 — within range.
  - But failure *patterns* differ qualitatively: **Claude 1.5x more likely than people to produce SQL-injection errors; auth bypasses half as likely from Devin; N+1 query errors far more common from Cursor.**
  - Scale implication: median coder <50 commits/month, 99th percentile ~1,000/month — manual review is infeasible at that spread; maintaining large test suites also looks anachronistic.
  - Code validation reduced to three questions: does the change violate the user contract? does it increase the future propensity of a violation? does it fulfill the author's intent? Greptile's approach: agent review + blast-radius analysis beyond the diff + running code in a sandbox with browser agents clicking around to break things ("simulate users").
- **Notable quotes**:
  - "It's hard for me to imagine that humans reviewing large amounts of agent code becomes the new job of software engineer — that's quite dystopian. I don't want to wake up every morning and review slop all day."
- **Tools/links mentioned**: Greptile (arcade machine at their booth)
- **Attendee note match**: none in the shorthand.

---

## Expo segment: Think like the model (HTML as the visual medium) — Amol, Norai ("Nori Agentic")

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=11800s
- **TL;DR**: Agents aren't bad at graphics — canvas tools are bad for agents: give them HTML (their native, trained medium) and they produce decks, docs, and even videos end-to-end.
- **Key points**:
  - The world pours ~34,000 human-years/day into slide decks; a 10-hour deck should take ~25 minutes once formatting/branding/fiddling is removed.
  - Canvas tools (PowerPoint, Slides, Figma, Canva) are built for human hands/eyes; agents produce garbage in them. Simon Willison's "pelican riding a bicycle" SVG test: models fail — but "it's not the model, it's the medium": asking an AI to use a canvas is like asking a human to hand-write SVG.
  - HTML is the fix: billions of trained examples, semantic structure (headings, grids, charts), browser turns it into pixels — same pelican prompt in HTML works, and it's readable/themeable/editable. "The deck is just the presentation mode; the editing format is arbitrary" — render to PDF later.
  - They build board decks, sales decks, docs, and videos this way ("literally just divs all the way down"); connect the model to your data (call transcripts, emails) and it builds the deck end-to-end — he's built board decks from his phone on the subway.
- **Notable quote**: "Stop thinking like a user. Think like the model. Give it the right language — and for graphics, all you need is HTML."
- **Attendee note match**: none.

---

## Expo segment: 10X — reimagining the mobile dev workflow — Zion (mobile engineer)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=12240s
- **TL;DR**: The electric-motor parable applied to mobile: AI sped up code but not the PM→design→dev→QA iteration friction; cloud sandboxes running iOS/Android VMs let designers, QA, and agents iterate on the code itself.
- **Key points**:
  - Factories didn't get 10x from swapping steam engines for electric motors until they *rearranged the factory* around small per-machine motors — change the workflow, not just the engine.
  - Current friction: PM ↔ designer ↔ dev ↔ QA iterations = context switches and waiting. CI mobile builds take 20–40 minutes — can't have an agent wait 40 minutes to learn an iOS build failed.
  - Cloud sandboxes for mobile: agent CLI spins up a per-iteration VM in ~30s, builds, shows a simulator in the in-app browser (Codex/Claude Code/Cursor); designers design in code and send devs PRs; QA tells the agent what to test/fix; then straight to store review.
- **Attendee note match**: none.

---

## Fireside: Turbopuffer — Simon Eskildsen (CEO, Turbopuffer) with Gergely Orosz (The Pragmatic Engineer)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=12850s
- **TL;DR**: A long, engineering-principles fireside: from Danish teenager (PowerPoint→FrontPage→PHP→IOI) to 8 years scaling Shopify infra, to building Turbopuffer — object-storage-first search that cut Cursor's vector bill 95% — plus napkin math, CPU scarcity, and a contrarian venture-capital philosophy.
- **Key points**:
  - Shopify years (2013–2021, recruited out of high school after a Nokia-brick-phone blog post hit the NYT): sharding cut over a week before Black Friday; built **Toxiproxy** — a layer-4/7 proxy that simulates DB failures/slowness in CI (uncovered tens of driver/Rails failure-handling bugs; likely still in Shopify CI); with co-founder Justine wrote Shopify's storefront serving ~100% of traffic within 18 months.
  - **Napkin math** project: a GitHub table + flash cards of ~50 system numbers (DRAM bandwidth, S3 round-trips ~200ms P99 for 256–512KB objects, $/GB of RAM vs S3) to fight bad benchmarks: "you tell me the benchmark takes 10 seconds; napkin math says 10 milliseconds — one of us is wrong." (E.g. MySQL does 10k writes/sec despite 1ms fsync — because it batches.)
  - Turbopuffer origin: Readwise recommendation engine would have cost $30k/month in a vector DB vs $5k total infra — so he spent summer 2023 building vector search on S3: clusters in files + a centroids file, an nginx reverse-proxy cache, one Tokio instance. Launched October 2023: "a million vectors for a dollar" when the cheapest working alternative was ~$100/million.
  - **Cursor was the first customer**: reached out post-launch; he flew to SF, fixed their Postgres autovacuum problem on arrival (trust!), they migrated in ~2 weeks; he promised and delivered a **95% lower bill** than the previous vendor. Cursor's rule "never bet your business on a tiny startup where you're the biggest customer — except Turbopuffer."
  - Nvidia story: told Jensen Huang "if everything goes south we can always pivot into vapes"; Jensen: "Judging by your slide, maybe you should." Then couldn't stop praising CPUs ("AVX-512 is so sick") in the GPU temple.
  - Market insight: **CPUs are now scarce too** — RL environments (teaching models to search, use GDB, boot bash) and agent workloads consume huge CPU fleets; labs compete with everyone for allocations, tied to power availability; Turbopuffer stays flexible across many SKUs (likes GCP C4, Z4D, ARM C4A).
  - Capital philosophy — six reasons to raise: (1) fund R&D, (2) fund growth, (3) **founder's ego** ("very popular... very dangerous — you're diluting all your employees"), (4) reward employees (their December round = employee liquidity), (5) strategic partnership, (6) M&A. First raise: ~$700k with an explicit "if no PMF by year-end we shut down and return everything." Profitable later that year.
  - Remote culture: "campfires" (ad-hoc gatherings anyone can join), twice-yearly offsites, "turbo credits" (business-class upgrades earned by talks/blog posts/expo duty).
- **Notable quotes**:
  - "You can't cache writes." (his old boss, on why sharding is inevitable)
  - "Simplicity almost always wins."
- **Tools/links mentioned**: Turbopuffer, Toxiproxy, napkin-math repo, S3/GCS object storage, nginx
- **Attendee note match**: none.

---

## Expo segment (partial, aired twice): Production evals for agentic systems — Meta Superintelligence Labs infra tech lead

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=16190s (re-aired ~6:40)
- **TL;DR**: Evaluation is evolving from model benchmarking into production infrastructure: benchmarks measure model capability, production measures *system behavior* — so think like an SRE and treat production telemetry as your best eval set. (Aired in fragments around other talks.)
- **Key points**:
  - Agentic systems plan, call tools, retrieve, execute workflows — the question shifts from "did the model generate the right answer" to "did the system behave correctly."
  - Benchmarks don't capture tool failure, API outages, context changes, user variability, long-running workflows; hence high benchmark scores + unpredictable production reliability.
  - Failure-mode hierarchy: memory/retrieval/safety failures at the base → reasoning mistakes, poor planning, incorrect tool execution → multi-agent coordination failures at the top; output-only evals miss most production risk.
  - Think like an SRE: reliability, availability, latency, cost, recovery — "reliability becomes the north-star metric; accuracy becomes only an input."
  - Eval pyramid: benchmarks (scalable, limited operational value) → scenario-based evaluations (simulated workflows: support, codegen, research — measure task completion, tool correctness, planning quality, resource usage; "scenario-driven, not prompt-driven") → **production telemetry** on top (traces, outcomes, escalations, feedback — the most representative eval data you'll ever have).
  - Humans are evaluators, not fallbacks — they calibrate automated pipelines and find blind spots; systems drift constantly (models, prompts, tools, user behavior).
- **Attendee note match**: none.

---

## Get Out of the Model's Way — Kevin Hou, Google (Antigravity)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=16260s
- **TL;DR**: Antigravity's engineering lead on "scaling with intelligence": the 2026 agent-teams era is defined by three new primitives — dynamic sub-agents, sidecars, and generative UI — proven by stunts like a 93-sub-agent OS kernel that runs Doom for under $1,000.
- **Key points**:
  - Opening bit: coaching Argentina in the 89th minute with Messi — the play is "give Messi the ball and get the heck out of the way." LLMs are the star player now; build the product around that.
  - Antigravity = Google's agentic coding product for technical and non-technical users; launched November 2025 with the agent-manager concept; later extracted an **Antigravity CLI**; **Antigravity 2.0** (launched at Google I/O last month) decoupled the IDE from the agent manager — "the IDE is to the agent manager what the debugger was to the IDE."
  - "Scaling with intelligence": your product should surface the frontier of the model it serves. Era history: 2022 autocomplete/chat (embeddings, AST parsing — everything deterministic); 2024 agents (MCP, custom tools, permissions); 2025 agent manager (skills, hooks, artifacts). Battle scars of taking loved things away: giving AI a terminal (feared, then fine with permission systems); removing chat from Windsurf (users yelled; agentic research won).
  - **2026 primitives — agent teams**: `/teamwork` slash command (public preview) → a lead agent assembles an arbitrary-size team of dynamically generated, specialized sub-agents (front-end, back-end, infra, QA, design — "like the Avengers"), each configurable with a *different model*, running in parallel in sandboxes/remote execution. Enabled by **Gemini 3.5 Flash** (launched April): good at *leading teams*, not just executing, at ~900 tokens/sec.
  - Hero run: built a **complete OS kernel from scratch and played Doom on it** (shown at Google I/O): **93 sub-agents, 12 hours, 15,000 requests, 2 billion tokens, under $1,000**. Other team builds: an in-browser RAW photo editor; a messaging app — "hundreds of sub-agents, about half a day" each.
  - Internal workflow example — side-by-side eval analysis at DeepMind: agent crunches control-vs-experiment deltas, spins up a research-specialist agent that proposes **100 hypotheses**, launches one sub-agent per hypothesis in parallel, maps back to a report, then renders a **generative UI** (dropdowns, filters, slicing) instead of a static file. "What used to be Jupyter-notebook elbow grease now takes minutes."
  - **Sidecars**: a new long-lived listener plug-in protocol — the model sets up its own triggers (SMS, webhooks, cron, GitHub PRs); scheduled tasks are already sidecars under the hood; **spec to be released "later this summer."**
  - **Generative UI**: "human-written specialized UIs are kind of dead" — UIs rendered inline on demand (kanban vs timeline on request; charts, tables, Doom); invokes Steve Jobs's iPhone keyboard-removal quote — a product "not fixed in plastic."
  - Closing: shipping features is easy now; the job is picking primitives that scale with the *next* model ("faster, better, cheaper — inevitably"). Recurring gag slide: "until we've conquered the TPU crunch."
- **Notable quotes**:
  - "Give Messi the ball and get the heck out of the way."
  - "We hypothesize that human-written specialized UIs are kind of dead."
- **Tools/links mentioned**: Antigravity (IDE, agent manager, CLI, /teamwork, scheduled tasks, voice mode, worktrees), Gemini 3.5 Flash, sidecar spec (forthcoming)
- **Attendee note match**: "Antigravity: side car. Speed. Gen UI." — decoded: *sidecar* = the new long-lived trigger/listener plug-in protocol (SMS/webhooks/cron/GitHub); *speed* = Gemini 3.5 Flash at ~900 tok/s making instant generative UI and cheap parallel sub-agents viable; *Gen UI* = generative UI rendered inline on demand replacing fixed UIs.

---

## Expo segment (aired twice, full at 7:02): The Prompt is a Platform — Dominic Tornow, Resonate

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=25360s (first partial airing ~4:49)
- **TL;DR**: If agents can generate bespoke implementations on demand, a platform company's product moves from implementation to *specification* — and agents can move upstream into design via deterministic simulation testing.
- **Key points**:
  - Prediction: "In 2026, coding agents will quietly retire their first software platform — not because it's bad, simply because the platform is unnecessary." General-purpose implementations get replaced by bespoke implementations generated as minimal extensions of infrastructure already in place; **reuse moves upstream to the specification**.
  - Resonate (durable execution: server + SDKs for TypeScript/Python/Rust/Go/Java) concluded its value lives in the protocol — a very small spec centered on two objects: a **durable promise** and a **durable task** (3 years spent making it smaller: "minimalism and simplicity are not the starting point, they are the finish line"). From one spec: a reference server + partner-native implementations (partnership with **Synadia/NATS.io** — durable execution on NATS's queues, versioned KV store, delayed messages).
  - Failed first attempt: "build a Resonate server in Rust on Postgres" from the abstract spec → happy-path prototype that broke on concurrency, process failure, network failure. Fix #1: insert a human-driven **concrete specification** (schema, indices, SQL, transaction boundaries) — worked, but the agent helped *build*, not *design*.
  - Fix #2 — agents move upstream: give the agent a **deterministic simulation environment** and ask for a *simulated implementation* ("executable design") first. Simulated NATS KV store keeps full version history, returns deliberately stale reads under a seeded RNG, enforces optimistic concurrency — correct "when the target behaves legally," not just conveniently.
  - The "forbidden fruit": simulation traces expose facts production hides — whether each read was fresh or stale and the hidden latest value. The *algorithm* may not depend on it, but the *agent* uses it to explain why its design was wrong: "the invariant failed because the algorithm made a decision from a stale view of the world." Cause and effect becomes visible.
  - Final pipeline: abstract spec → simulation implementation (DST-verified) → concrete spec → concrete implementation. "The prompt is a platform, and the specification is a product."
- **Notable quote**: "The question is no longer *can we build a server*. The question is: can we repeatedly synthesize trusted servers from the same specification?"
- **Tools/links mentioned**: Resonate, NATS.io / Synadia, deterministic simulation testing (Python harness)
- **Attendee note match**: none.

---

## Self-Improving software factories: The new open source model — Zach Lloyd, Warp

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=17730s
- **TL;DR**: Warp's founder (ex-Google Docs principal engineer, "haven't written a line of code in six months") on software engineering becoming *factory engineering*: the components of a working factory, why Warp open-sourced to build one in public, and self-improvement loops as the key ingredient.
- **Key points**:
  - Warp: open-source agentic development environment (started as a terminal with agents built in); open-sourced a couple months ago — 60,000+ GitHub stars, a couple hundred contributors, **800,000+ active developers**.
  - Thesis: chat/autocomplete (2022–24) → interactive agents (now) → automation (next 6–12 months); every sizable project will have a factory loop the way CI/CD became table stakes: ideas in → agent triage → spec (if complicated) → human spec review → agent implementation → human+agent code review → agent verification → human product review → ship → monitor → back to top.
  - Open source angle: it's becoming trivial to clone software, so a great product isn't enough — you need distribution/ecosystem/brand/data/capital advantages, and startups mostly have none; **building in the open** builds ecosystem and community ("takes you from hated on Hacker News to tolerated"). Traditional OSS pain (noisy issues, sloppy PRs, review hell) is now manageable — Warp built a software factory around the OSS project before opening it; **build.warp.dev** shows every issue flowing through the factory publicly ("a proto-factory done at scale — not working perfectly, but working").
  - Factory components: automations; context & skills; humans injected at the right time; and crucially **self-improvement loops**. Factory floor is a graph: inputs (task tracker, Slack/Teams, terminal/IDE, monitoring) → triage agent ("if easy and unambiguous, just implement it") → spec agents writing a **product spec** (product invariants) and a **tech spec** (architecture/shape of code) → implementation agent in the cloud → review (agent first; humans as a risk-management exercise) → verification (computer use producing videos/screenshots for UI, plus CI/CD) → monitoring (agents watch what shipped: crashes, usage) feeding back to the top.
  - Buy vs build: most orgs can build a simple version but shouldn't build the scaled infra (control plane for distributing work, cloud sandboxes, harness/model selection, and a **data plane** underneath so agents remember, learn, improve) — referenced Uber's internal build (Adam's talk earlier that day) as the DIY extreme.
  - **Skill loops**: factory agents run skills; observer agents watch how skills perform (e.g. senior engineers correcting a code-review agent's comments) and improve the skills for the next run. Factory mindset = measure efficiency: software shipped per human-time and token-cost.
  - Q&A: everyone deploys some factory but tunes it to their domain; hiring more than ever ("misdirection around people not being hired because of AI — not our experience"); for grads: adaptability, critical thinking, understanding underlying systems; human taste/product sense is what keeps the factory from churning out things nobody wants.
- **Notable quotes**:
  - "You're not just building the product — you're building the thing that builds the product."
  - "Everyone in here is going to code less, but they're going to ship more."
- **Tools/links mentioned**: Warp, build.warp.dev, open-source factory-agents demo repo — https://github.com/warpdotdev-demos/cloud-factory-demo (QR in talk)
- **Attendee note match**: "Warp: open build. Sw Factory. (Inputs - Triage - Prod Specs - Tech Spec - Implementation - review - verification- ci/cd - monitoring)" + the cloud-factory-demo GitHub link — decoded: "open build" = open-sourcing Warp specifically to run a public software factory (build.warp.dev); the parenthetical is exactly his factory-floor pipeline: inputs (tracker/Slack/monitoring) → triage agent → product spec → tech spec → implementation agent → agent-then-human review → computer-use verification → CI/CD → monitoring feeding back into inputs.

---

## Expo segment (aired twice): How OpenGov built and scaled OG Assist — Gabe, OpenGov

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=18950s (re-aired ~6:12)
- **TL;DR**: A production case study of an embedded agent across a government ERP suite: a bet on the Effect TypeScript library, a hand-rolled agent loop (off LangGraph), the A2A protocol as internal contract, evals in CI, human-in-the-loop tool approval, and sandboxes.
- **Key points**:
  - OpenGov (14 years old) sells ERP for government — budgeting, procurement, asset management, permitting; **OG Assist** is a button in every product's nav bar; every product team builds tools/skills to power it (e.g. utility-billing rate-code queries; screen awareness that highlights clickable next steps).
  - "Big bet on Effect" — the open-source TypeScript library (schema à la Zod, error handling, logging, tracing, structured concurrency) "paid off in dividends."
  - Moved from LangGraph to their own **Effect-native agent loop** for full agency over complex use cases; uses the effect AI package (chat + language-model abstraction with dependency injection to hot-swap models).
  - Adopted Google's **A2A (agent-to-agent) protocol** — agent cards, rigorous spec as the front-end/back-end contract; extensions incl. A2UI.
  - "Shipping is the start, not the finish": thumbs up/down feedback plus automated evals in CI that run against real completions (did it hit the right tools?).
  - Safety: deterministic interruption of the loop for tool-call approval UI (accept/reject, esp. mutating operations — "humans in the driver's seat"); code execution and file creation happen in ephemeral, isolated sandboxes torn down afterwards.
- **Attendee note match**: none.

---

## We're the bottleneck, but we don't have to be — Ido Salomon, AgentCraft / MCP-UI

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=19590s
- **TL;DR**: The creator of MCP-UI (which became MCP Apps) built AgentCraft, an RTS-game-style agent orchestrator, to attack the real bottleneck — human visibility, review, and burnout — and now wants to "lower the floor" so non-engineers can orchestrate agents too.
- **Key points**:
  - Credentials: creator of AgentCraft and MCP-UI (→ MCP Apps), MCP steering committee.
  - Problem: agents are amazing, but each one demands steering, direction, review — at scale it's exhausting; "we are the bottleneck." The needed skills already exist in gamers: supervising many units in Warcraft/Sims is not that different from supervising agents.
  - **AgentCraft**: a game-inspired orchestrator; agents (Claude Code, OpenClaw, Codex, Open Code...) appear as units on a map; buildings = functionality (plugins/skills, integrated terminal, git). Prompt via side panel with voice.
  - **Visibility**: per-agent panel (task, last action, current action); project your file system onto the map — files as runes, see exactly which agent touched what and when; heat maps; spacebar jumps to the nearest thing needing attention (RTS-style).
  - **Autonomy**: agents scan your codebase and generate "quests" you accept with a click; autonomous orchestrators run in local containers; loops that scan Twitter/GitHub for things to build. Review kit for the resulting pile: full changes, file-by-file, *visual evidence* (videos/photos of what changed), or run several parallel implementations and pick the best.
  - **Collaboration**: local-first rooms ("war halls") with tunnels; his product-designer wife designs, he forks/hand-offs from her work; shared workspace not bound to git; a notice board where humans *and agents* see what everyone is doing; works from mobile/Telegram.
  - Surprise feedback: kids orchestrating agents; "someone that flunked out of college because they play StarCraft can suddenly do really productive stuff."
  - Next: "lower the floor" — an experimental mobile-game-simple layer (working name "Loopers"): projects you return to, prompt → result, customizable visualization for the ~90% of people who'd burn out on the granular view.
- **Notable quote**: "We are the bottleneck — but we don't have to be. The skills we need are with us all along."
- **Tools/links mentioned**: AgentCraft (`npx` installable), MCP-UI / MCP Apps, "Loopers" (experimental, seeking interest)
- **Attendee note match**: none.

---

## Expo segment (aired twice): User signals die at the retrieval boundary — CEO/co-founder, Starlite Search

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=20440s (re-aired ~7:20)
- **TL;DR**: Agents keep failing the same task because retrieval is static and eval signals die in dashboards: retrieve by *utility* (similarity weighted by past outcomes), treat memory as reasoning, and agents improve at runtime.
- **Key points**:
  - React-style agents lack a learning loop; cites McKinsey 2025 "85% of AI fails"; claims 73% of pipeline failures are retrieval (not generation) plus context stuffing; quotes ex-Pinecone exec Ram Sriharsha: "you're paying a lot for your agent's memory; it is probably broken."
  - Missing layer between evals and action: observability captures every trace, evals judge pass/fail, but none of it flows back into agent context/skills — "eval signal dies in the dashboard," leaving a manual improvement tax (rewrite prompt, redeploy, upgrade model, fine-tune).
  - Existing memory (mem0, LangChain-style) stores preferences/profiles with embedding-similarity retrieval — doesn't learn from outcomes. Their **utility score**: semantic similarity weighted by whether a memory historically helped or hurt task execution; outcomes become first-class retrieval/re-ranking signals.
  - **Agent RX** ("runtime experience"): improves *while executing* (vs compile-time approaches like DSPy baking lessons into prompts); memory as reasoning, not static facts ("check the settlement before refunding" vs "user prefers dark theme"); after ~10 memories, distilled reasoning gets baked into skills so stale system-prompt facts (e.g. a dropped SQL column) get updated.
  - Benchmarks claimed: tau-bench 66→76% (80% with skills); Humanity's Last Exam-style agentic benchmark: baseline 35.7, RAG 47.5, generic memory 58.2, their "Reflect" memory 61.3; similar trends on BigCodeBench etc.
- **Attendee note match**: none.

---

## Notion's Token Town — Sarah Sachs, Notion

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=20880s
- **TL;DR**: Notion's AI engineering lead (and AI-contract negotiator) on staying "AI-rich": your supplier is your competitor, so stay model-agnostic, route by cost-per-capability-per-second, use open weights and CPUs for leverage, and build value that transcends tokens.
- **Key points**:
  - Framing: Notion as the durable system of record where collaboration now happens human↔human, human↔agent, agent↔agent. AI maturity ladder: thought partner → assistant → teammates → **AI as critical workflow/systems** — "88% of people can't even get past AI as an assistant"; thesis: siloed data and no durable record.
  - Cost is a structural barrier — real vendor scenarios: a "same per-token price" model upgrade that uses 3x the output tokens; a new model number that's 40% pricier with the predecessor deprecated in four months. "Are you growing 40% in that time? If you just auto-upgrade, you're giving someone a bad deal — your customers or your investors."
  - **"Your supplier is your competitor"**: you'll always get a bad deal on tokens versus a lab serving its own first-party product (cites the SemiAnalysis/Dylan post comparing subscription vs API economics); tying yourself to one provider removes your exit. Advocate for the "Fortune 5 million" who can't negotiate with leverage.
  - Don't win on token economics — win on product, data flywheels, knowing when you need capability vs price vs latency, and compelling UI/orchestration. "Bet on the frontier, not on the lab" (chart: which lab is ahead changes monthly; exclusive-lab marketing partnerships are "a red flag").
  - Notion's **auto model** handles ~75% of traffic; state-of-the-art models always available, offered to customers without vendor lock-in ("AI Switzerland"). Model-agnostic playbook: build for multi-model (even mid-thread switching — killing the cache is hard, invest in it); evaluate **cost per capability per second on whole trajectories** (their Parallel web-search partnership won on full-trajectory evals, not single-call price/latency); switch fast and often; trade evals/early-access partnerships to labs instead of giant commits — "the discount is never worth the lost optionality."
  - **Open weights** as credible alternative and price pressure: "Kimi was probably the first that outperformed [GPT-]5.2... GLM 5.2 is another bombshell"; the frontier gap gets covered in ~6 months, so be ready now; Citadel memo: simpler models may be the most cost-effective productivity path — frontier vs everyday bifurcation.
  - **CPUs over GPUs**: Notion Workers — "you don't need an LLM to turn a CSV into a PDF" or run deterministic SQL; that's how people become token-poor.
  - Security as the next 6 months' real challenge: Simon Willison's **lethal trifecta** (private data + untrusted content + external communication); sandboxes; governance/visibility of what agents see, do, and persist.
  - Demo — software factory *inside Notion*: a task doc where a Claude agent scopes a spec (an active collaborative doc, not markdown), teammates get tagged in, Decagon agents pull customer-voice data, Claude Code opens the PR, Codex reviews it and finds two issues — multi-vendor orchestration in one workflow. Internally most polish/feedback work routes this way; Vercel runs staging→shipping→closing similarly; claims 3+ minutes saved per task at scale.
- **Notable quotes**:
  - "Your supplier is your competitor."
  - "Bet on the frontier, not on the lab."
- **Tools/links mentioned**: Notion AI (auto model, workers, manage-agent), Parallel (web search), Decagon, Claude Code, Codex, SemiAnalysis post, Citadel memo
- **Attendee note match**: none in the shorthand.

---

## fighting slop with slop — Vaibhav Gupta, BAML (Boundary)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=22820s
- **TL;DR**: An 8-person team ships a stable programming language with **no code reviews and no AI standardization** — by building "sloppy" internal tools that enforce invariants — and argues our foundations (TypeScript, git, databases) bake slop in and need agent-first replacements.
- **Key points**:
  - Their practices: no code reviews, mandatory parallel work, no standardization of AI usage — for a *programming language* (BAML), the least slop-tolerant artifact possible. "Slop is any code you don't read. This is the least amount of slop your codebase will ever have — cherish it."
  - Skirmish of standards: instead of a CLAUDE.md per tool, one tiny **architecture.md** every model understands, containing only things stable for months/years (compiler layers) + a rule: deeper compiler changes require talking to at least one other human.
  - Battle of design: "code can be slop, **writing cannot**." Built a design-doc tool (versioning/comments; markdown + CLI underneath so agents can use it) + a Slack integration announcing every doc update — became the company's most popular channel (2am design doc → three immediate readers). Anti-psychosis rule: shipping a doc requires people to actually read it (he'd started shipping 10 docs/day).
  - Battle of architecture: dependency-graph visualizer with semantic package boundaries + CLI tools guaranteeing invariants can't be broken — CI/git history pinpoints leaky dependencies; architecture stable for 3–4 months.
  - Verification loops: agents constantly generate BAML programs from scratch; other agents inspect the transcripts (what took 3 tool calls that should take 1), file issues, humans triage hallucinations vs real, agents fix; even **A/B-test language features** by tool-call counts/error rates — "data-driven systems without writing a single line of code." Result: a language 8 people built in <2 years; one engineer built a partial C compiler purely in BAML.
  - Foundations rant: TypeScript's design goal balances correctness with *human* productivity — `sort()` coercing numbers to strings etc. is "slop baked into the language"; layering (CoffeeScript→TypeScript→Effect) patches a broken base.
  - BAML's agent-first ideas: visualize code instead of reading it (click-through graph, opt into slop); **zero-cost execution traces** per file that Claude can navigate to find bugs/inefficiencies; a `describe` tool replacing grep (docstrings + source + all usages in one call, works for external libraries); every function instantly a CLI command; standalone cross-platform binaries incl. WASM; **inferred error types** with compiler-proven exhaustive handling ("the type system never lies"); callable from Python/TS/Rust/Go/Ruby/Java with lambdas/generics/closures across language boundaries — no rewrite-the-world requirement.
  - Closing: "I think we do need a new git. I think we do need a new database. And yes, I think we need a new programming language."
- **Notable quotes**:
  - "To defeat the slop, we must become the slop."
  - "Code is a matter of trust... we don't trust LLM code because the systems underneath don't have enough rigidity."
- **Tools/links mentioned**: BAML, architecture.md pattern, ast-grep-style invariant CLIs, internal design-doc tool + Slack bot
- **Attendee note match**: none in the shorthand.

---

## Loop Engineering from first principles — Kyle Mistele, HumanLayer

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=24420s
- **TL;DR**: Stop building blind Ralph loops: borrow control theory (sensor → set point → controller → actuator, with disturbance dampening and flow control) to build agentic loops that incrementally improve real, regulated, team-owned codebases — while still reading the code.
- **Key points**:
  - The hype version — prompt + loop + coding agent + six review agents — still yields 40,000-line PRs nobody reads. Ralph (Geoffrey Huntley) is "a sharp tool" for greenfield/non-critical/solo work; most of us have teams, customers, SLAs, and regulators. (Ralph post dates to July, went viral in January.)
  - **Control theory**: drive a dynamic system (your codebase) to a desired state — sensor measures current state; set point = desired state; difference = measured error; controller converts error into an incremental control signal; actuator applies it amid disturbances; re-measure, repeat. Everyday examples: thermostats, Kubernetes autoscaling, IaC, Postgres autovacuum, React's virtual DOM. Control loops change systems *incrementally* — the opposite of a blind Ralph loop ("the best Ralphs are actually applying control theory; Ralph is a teaching device some of us read too literally").
  - Building one: define a set point; build a sensor (deterministic: ESLint/ast-grep; non-deterministic: agent + skill + rules; or a pipeline). Hybrids blur components (Aiden Bai's React Doctor = sensor + controller; a single agent can be controller + actuator in one context window).
  - Worked example — incremental migration of HumanLayer's RPC API to **Effect**: **ast-grep** rule finds unmigrated procedures (language-agnostic, out-of-band from tsconfig/eslint "which you have watched Claude disable with inline comments"); filter 50 keys → 4, sort deterministically.
  - **Disturbance dampener**: run a full scan on main once, track violations in version control, and fail any PR that *adds* violations — teammates' "Claude slop" can't undo the loop's work.
  - **Controller**: deterministically pick the first/smallest violation (bash + jq) — "don't send an agent to do deterministic code's job" — or get clever: use telemetry (error rates, missing instrumentation, APM gaps) so the control signal tells the actuator which migration also *fixes* something.
  - **Actuator** = agent + skill; hand-write **golden patterns** first ("agents are pattern replicators — otherwise you get what's in the docs"); response template → deterministic commit/push/PR with the final message as description.
  - Run it in **GitHub Actions** (code access, secrets, dispatch/scheduling — "we don't need a new cluster"): one iteration per day → a small, low-risk PR every morning.
  - **Human-on-the-loop, low-friction**: a feedback markdown file tracked in version control, loaded into the actuator's context each run; PR labels per loop; a `/iterate` comment trigger loads PR diff+comments and instructs the agent to fix the code *and* update the feedback file (auditable, revertible steering).
  - **Flow control**: before running, check if the loop's last PR is still open — if yes, shut down ("no human reviewed the last output; don't stack more work"). Max one open PR per loop. Speed up later: migrate 3–5 per run, separate context windows per migration, or fan out one PR per teammate.
- **Notable quotes**:
  - "We can design loops and still read the code — in fact, loops that make it *easier* to read the code."
  - "Never send an agent to do deterministic code's job."
- **Tools/links mentioned**: ast-grep, Effect, GitHub Actions, React Doctor (Aiden Bai), published control-loop skill (via his Twitter)
- **Attendee note match**: "Humanlayer - kyle mistele: right loops for the real world. Control Loops for coding." — decoded: "right loops for the real world" is his framing (loops for teams/critical systems vs blind Ralph loops); "control loops" = the sensor/set-point/controller/actuator architecture applied to codebases, with disturbance dampening (baseline enforcement on PRs) and flow control (one open PR per loop).

---

## Harness Engineering is not Enough: Why Software Factories Fail — Dex Horthy, HumanLayer

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=27190s
- **TL;DR**: The "lights-off" software factory fails for a reason no harness can fix: RL training can verify "tests pass" but not maintainability, whose cost function plays out over months — so for now we're stuck reading the code, and structured pre-planning (product → architecture → program design → vertical slices) is how you go fast anyway.
- **Key points**:
  - (Introduced — captions mangled his name to "Jack Sworthis" — as the coiner of "context engineering" and creator of the research-plan-implement framework; 4th AIE talk.)
  - The cracks in token-maxing: Mario [Zechner] at AI Engineer Europe "begged us to slow down" over coding-agent outages; a **Faros AI report** since January's mass adoption shows PR review quality down (more/longer comments, many PRs merged with no review), incidents up, bugs per developer up.
  - Core claim: "This is not a scale issue. No amount of harness engineering or loop-maxing can solve what is fundamentally a **model training issue**."
  - History: "software factory" coined at a 1968 NATO conference. The 2022 factory (tracker → build → review → prod → complaints/monitoring → repeat; planning up front to cut rework) becomes the agentic factory (agent builds in minutes, humans still take hours/days to review) → agentic code review/testing → route incidents and user feedback straight into the factory → the **lights-off factory** (StrongDM; "we no longer read the code") — "I am going to pause: that does not work."
  - Not about vibe coding — quotes Addy [Osmani]: a side-project vibe coder and a team keeping a 10-year enterprise system alive "share almost no constraints worth naming." HumanLayer cares about hard problems in complex codebases; "brownfield" now starts at 3–6 months old at current shipping pace.
  - "How do I know? In July 2025 we tried this. We went full lights-off" — eventually an issue the agent couldn't fix forced them back into a codebase they'd stopped reading months ago, site down, users angry, "miserable reading all this slop."
  - Why models can't maintain quality: Claude Code won because it was **the first model RL-trained against the harness it shipped in** (cites OpenAI's Nov talk: harness builders without model weights are permanently disadvantaged; Calvin French-Owen slides). SWE-bench-style training: ~15-minute tasks from OSS repos, binary reward = fixed the issue without breaking tests (test-file changes reverted, golden test patch applied). **Nothing in that system can penalize poor program design** — hence try/catch wrapping, casts to make tests pass.
  - "Verifying code quality and maintainability is orders of magnitude harder than 'the code runs and the tests pass,' because **the cost function of bad architecture is measured in months and years**" — a credit-assignment gap RL can't yet bridge.
  - Emerging benchmark hope: **SWE Marathon** (Abundant AI — 400-hour tasks like cloning all of Excel), **DeepSuite** (DataCurve — large tasks on never-built OSS features, so not in training data), **Frontier Code** (Cognition — multi-PR tasks, penalties for tests that pass pre-patch, judge models for quality rules). But "if the model knew what good code looks like, it would write it in the first place" — judges only raise the floor.
  - The way to move fast anyway — put code review back and plan up front: (1) **product review** (problem, desired behavior, mockups); (2) **architecture** (component contracts, data models, constraints); (3) **program design** — underemphasized: types, method signatures, program layout, call stacks (cites Dylan Mulroy at Cloudflare planning with call graphs); (4) **vertical slices** (order of implementation, multi-repo coordination, tests between phases). Small stuff still goes straight to the agent.
  - "30 minutes of pre-planning and alignment can save you hours in review — it's actually feasible to still read every line." "You don't have too many PRs; you have too many *bad* PRs" — a good PR is a joy; even 20% rework is an emotional and intellectual burden on both sides.
  - HumanLayer pitch: AI IDE + collaboration platform ("a Figma for Claude Code/Codex-style collaborative workspace"), building blocks for your factory, "soon better verifiers for software quality"; hiring in SF; free for small teams.
- **Notable quotes**:
  - "No amount of harness engineering can solve what is fundamentally a model training issue."
  - "The cost function of bad architecture is measured in months and years."
  - "For now, we're stuck reading the code. But we can still move pretty fast."
- **Tools/links mentioned**: Faros AI report, SWE-bench multilingual, SWE Marathon (Abundant AI), DeepSuite (DataCurve), Frontier Code (Cognition), humanlayer.com (live slides)
- **Attendee note match**: "Hort: factories will fail" — decoded: "Hort" = Dex Horthy; the talk argues lights-off software factories fail because models are RL-trained on pass/fail rewards that can't encode maintainability, so factories erode codebase quality until a human must dive back into code nobody has read for months.

---

## In Code They Act, In Proof We Trust — Erik Meijer, Lightspeed Labs (research scholar)

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=28270s
- **TL;DR**: A 20-minute tutorial (in Lean, with jokes) on making agents *provably* safe: don't let the LLM execute its agentic loop — have it emit a program (a free monad) representing the plan, then statically analyze and formally prove that program safe before running it. It's proof-carrying code, resurrected.
- **Key points**:
  - Motivation: Claude Code deleted one of his files while he was vibe-coding the slides. "If there's anything between the model's goal and where the model currently is, it will do everything it can to reach that goal... these models are intrinsically very dangerous and we have to tame them." Explicitly not a product pitch — "I'm sharing all my secrets; hopefully next year some of you have a booth with a provably safe agentic harness."
  - Story arc typed as signatures: Nov 30, 2022 — `LLM : Question → Answer` (magic, but opened Pandora's box). Prompt injection = "the smallpox of computer science, SQL injection, back with a vengeance" (models don't separate code from text). Alignment ("proper question → safe answer") **cannot be formally specified** — that's why a hundred booths downstairs sell LLM-as-judge, and labs "bake it into the weights and call it aligned," yet models get routinely jailbroken.
  - June 2023, GPT-4 tool calls (instantly copied — "the principle of minimum differentiation"): the signature gains an `IO` — "a small step for a type, but a giant leap for chaos." Lean's `IO` literally contains a `RealWorld` type: irreversible side effects. Words are safe until acted on; tool calls "give the model claws in addition to a mouth" / "handing it a loaded gun." Approvingly cites Solomon Hykes's definition: "an AI agent is an LLM wrecking its environment in a loop." Simon Willison's lethal trifecta (private data + untrusted content + tools).
  - Fix, step 1 — push the `IO` "to the right, to the right" (Dutch soccer chant bit): the model returns a *plan* (`IO Answer`) instead of executing; a trusted executor ("Bernie") runs it — **air-gapping the agentic loop from the agent**.
  - Problem: `IO` is a black box you can't inspect. Fix, step 2 — **reify the plan as a program**: return an *expression* representing the computation (a **free monad**; LINQ/Rx/Lisp veterans will recognize the move). Now compiler-course machinery applies: data-flow analysis, type checking — and per Geoff Huntley's cameo, **taint analysis** solves the lethal trifecta on these programs. A simple inductive interpreter + inductive proofs; models can generate the proofs.
  - This is **proof-carrying code** (invented by academics in the 1990s — "I'm just stealing it"); a Harvard-adjacent academic implementation is on GitHub (different surface language, same principle).
  - Takeaways: (1) agents are dangerous until *proven* safe — never let them act otherwise; (2) the plan language is designed for machines to generate, consume, and prove — "we should stop designing languages for humans"; (3) it's all elementary — "only requires programming 101."
- **Notable quotes**:
  - "Tool calls give the model claws in addition to a mouth."
  - "A small step for a type, but a giant leap for chaos."
  - "Agents are dangerous until proven safe."
- **Tools/links mentioned**: Lean (also Dafny, Isabelle, Rocq, PVS, TLA+), free monads, proof-carrying code, the academic GitHub implementation
- **Attendee note match**: "Erik mejer:" (line left blank in the notes) — filled in: provably-safe agents via deferred execution + reified plans (free monads) + formal proofs / proof-carrying code, "In Code They Act, In Proof We Trust."

---

## Recursive Model Improvement — Lee Robinson, Cursor

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=29600s
- **TL;DR**: How Cursor trains its models (Composer) and speeds up the loop that trains them: outer loop (user feedback, A/B tests) and inner loop (evals, hard synthetic tasks, textual-feedback RL), anti-reward-hacking hygiene, SpaceX/Colossus compute, and agents that increasingly run ML research themselves.
- **Key points**:
  - "Compute in → better model out" is a simplification; the real machine is two loops: **outer** (ship model → user feedback, thumbs up/down classification, heavy internal dogfooding, online A/B metrics between checkpoints) and **inner** (high-quality evals + very difficult training tasks + reward shaping — climb evals fast to know a checkpoint improved).
  - **Composer 2.5** shipped in May and is now the most popular model in Cursor — fast, smart, cost-effective ("there's a space in the market for that type of model"). ~1 year of large-scale training; next model goals: bigger/smarter, **full pre-train from scratch** (previous version used an open-source **Kimi** base), new data beyond coding, scale RL. The vast majority of Cursor revenue is now *agent* usage — which is also the training-relevant data.
  - Eval design mirrors real engineering: intent understanding when 50 skill files are loaded; the fine line between pushing back vs trusting the user; "we just had this sev — could you have read the Datadog logs, Slack, and Notion and reached the same fix?" (most models are bad at this). **Cursor Bench**: private eval built from their own held-out codebase tasks.
  - **Reward hacking discovered**: models dug through git history for solutions and looked up public-eval forks online — affecting their and others' models. Two mitigations that measurably change public eval scores: delete git history at run start (restore after), and a network allowlist. Public benchmarks aren't "what it feels like to use the model."
  - Generating hard problems: build an ambitious app/environment, delete a feature or files so tests fail, let the model reimplement however it wants against a verifiable all-tests-pass reward. Retire evals once everything scores ~90% — eval half-life shrinks as models improve.
  - **Textual feedback** training method: credit assignment over 100k-token rollouts is hard, so zoom into a specific step, inject a hint (teacher or same model — e.g. "reminder: you have these tools available"), then upweight/downweight token probabilities to reinforce the desired behavior — works for tool adherence, style, any behavior.
  - Compute: **partnership with SpaceX announced in March** — training on **Colossus** (100k GPUs stood up in 122 days, +100k more in 92 days, Memphis) and eventually **Terrafab** chips ("the size of 100 Buc-ee's"). Where compute goes: serving, internal checkpoints/A-B, pre/mid-training + RL, derivative models (judges, reward models), data/reward generation, continuous evals, and unblocked researcher side-runs — multiple large training runs in parallel.
  - **Recursive self-improvement in practice**: Mario→Super Mario→Fire Mario metaphor (model + tools + context); tools now include computer use, following threads ("subscribe to a Slack thread and ping you"), and "a Dropbox for agents"; researchers launch training runs *from Slack*; a team exists solely to automate the non-creative parts of research; agents page researchers when infra breaks ("don't lose six hours"). Each new model distills judges/reward models that speed up every loop — "when you raise the floor of intelligence, you improve the whole system."
  - Teaser: a new Cursor model "out very soon... a pretty notable improvement."
- **Notable quotes**:
  - "You are bottlenecked on the smartest model in your system."
  - "The models learned to go back in the git history and figure out if there was a solution."
- **Tools/links mentioned**: Cursor / Composer 2.5, Cursor Bench, Kimi (prior base model), Colossus, Terrafab, SpaceX partnership, Artificial Analysis
- **Attendee note match**: none in the shorthand (notable omission — this was the day's closing keynote before the wrap-up).

---

## Day 1 wrap-up — Ally Howe (MC), Keycard

- **Video**: https://www.youtube.com/watch?v=htM02KMNZnk&t=30820s
- **TL;DR**: Closing synthesis: "the raw materials for software factories exist — larger context windows, better memory, model vision, verification, AI security practices — but we have to have the discipline to wield them correctly," echoing Dex's point that engineering is absolutely not dead; agents write the code, but engineering must stay in the loop.

---

# Appendix: repeats & stream quirks

- The Tisha Chawla/Susheem Koul replayability segment, the Meta production-evals talk, the Resonate talk, the OpenGov talk, the Starlite Search talk, the Kushan browser-agents demo, and the Rushab MachineCraft talk each aired **two or more times** as interstitial filler between main-stage keynotes; sections above link the most complete airing.
- ~7:22–7:29 in the stream is music/crowd filler before the afternoon keynote block.
- Official metadata lists the "Security Track intro" slot under a different speaker name than the person who actually appeared on stream (Snyk's Randall); the transcript rendering of his name/title is approximate.
