# Creation Is the Easy Part — distilled outline

*(Alternate title ideas: "Outcome Loops", "Tweet-Sized Prompts", "After 1890", "Another Take on Working with Models")*

## Raw draft (from Apple Notes)

Another take on working with models, tldr:
- skills still matter, but I don’t think about output skills, think more about outcome skills. reference https://posthog.com/blog/how-i-use-skills-for-everything 
- I write short prompts (Should fit in a tweet)
- All I think about is optimizing validation loop; creation is basically solved
    - come up with specific examples here AGENT YOU DO THIS, DO RESEARCH ON PEOPLE TALKING ABOUT THIS, DON'T COME UP WITH IT YOURSELF
- creativity, ambition, push boundaries. reference https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/ and https://x.com/poteto/status/2126754224843473374

plus https://www.jmduke.com/posts/1890.html
plus https://x.com/ollyrobot/status/2132634879250645452 (`$200 pro plan` clone take = the 2007 HN Dropbox `curlftpfs` comment)

and then i probably have a future post about T3 in the vein of https://www.jmduke.com/posts/shuden.html

---

## Core claim

- Like Justin Duke wrote in [*1890*](https://www.jmduke.com/posts/1890.html), the "frontier" era of endlessly futzing with prompt craft, token limits, and output-shaping rituals has mostly closed.
- Producing working code from a clear direction is basically solved.
- What still creates real leverage has collapsed down to four things:
  1. **Outcome skills over output skills** (portable operational context & state, not prompt incantations for *how* to write code)
  2. **Short prompts** (if it doesn't fit in a tweet, either durable context is missing from the repo/skills or I haven't finished thinking)
  3. **Tightening the validation loop** (engineering fast, automatic backpressure so the environment catches mistakes before a human ever looks)
  4. **Pushing my own ambition and creativity** (asking for unreasonable things once the loop can hold the floor)

## 1. Opening: *1890* and the end of workflow tinkering

- Justin Duke's [*1890*](https://www.jmduke.com/posts/1890.html) (Oct 27, 2026) opens with the 1890 Census declaration that the American frontier line no longer exists, and admits he has very little left to say about his day-to-day LLM setup:
  - Stopped micro-managing context and agent-specific incantations once frontier models (`Opus 5.5` / modern Codex) calcified.
  - Invoking a great model doesn't make you better at invoking a great model — improvement comes from investing in internal tools and thinking hard about product and technical problems.
- Connects to my own arc since [*Spinning the Wheel*](/2026/02/02/spinning-the-wheel.html) and [*Optimizing for Human Wisdom*](/2026/10/13/optimizing-for-human-wisdom.html): I used to spend real energy tweaking how agents generate code; now my workflow is way simpler on the input side and way more opinionated on everything around verification and scope.

## 2. Outcome skills, not output skills

- Reference: my former PostHog teammate Andy Maguire's [*How I use skills for everything*](https://posthog.com/blog/how-i-use-skills-for-everything) (Oct 20, 2026).
- **Output skills** (what most of the cottage industrypeddles): "magic spells" trying to teach the model *how* to write React, format prose, or follow a rigid 12-step coding ritual.
  - Models outgrow these every few months; they rot into "agent debt."
- **Outcome skills** (what Andy actually uses across 78% of his sessions): portable, versioned context and operational state oriented around keeping a real-world system or workflow healthy:
  - **Living project state** (`HANDOVER.md`, rolling 14-day changelogs, open issues/PRs updated by agents at the end of runs).
  - **System maps** (like `self-driving-dwh`: warehouse entity diagrams, join keys, and verified SQL recipes).
  - **Runbooks that learn** (`self-driving-debugging`: every production investigation extends the reference so the next agent doesn't start from zero).
  - **Daily drivers & scouts** (skills paired with scripts/schedules that check live API/CI state first and drive PRs or alerts toward a concrete outcome).
- Takeaway: don't write skills to micromanage how the model types; write skills so any human or agent can drop in, see what's true right now, and move an outcome forward.

## 3. Prompts that fit in a tweet

- Callback to [*Agentic Failure Modes*](/2026/03/24/agentic-failure-modes.html): I already noticed early on that mega-prompts hit diminishing returns and confused agents on fit-and-finish.
- Now that applies almost everywhere: most of my prompts could fit in a tweet.
- Why long prompts are usually a smell now:
  1. Over-specifying *how* locks a capable model into your first, shallowest guess at the implementation instead of letting it read the repo and find the right seams.
  2. If a prompt needs five paragraphs of caveats, either that context belongs somewhere durable (code, tests, `AGENTS.md`, or an outcome skill), or I'm outsourcing thinking I haven't actually done yet (cf. [*Optimizing for Human Wisdom*](/2026/10/13/optimizing-for-human-wisdom.html)).

## 3.5. Why "creation is cheap" ≠ "the `$200` pro plan clone take"

- Reference: [`@ollyrobot` quote-tweeting `@jonallie`](https://x.com/ollyrobot/status/2132634879250645452) (Dec 15, 2026):
  - `@jonallie`'s claim: *"anything that you can build as a single developer with a $200 pro plan can be cloned by someone else with a $200 pro plan. Thus, the intrinsic value of your product (as a software artifact) is $200 × months spent."*
  - `@ollyrobot`'s reply: *"this smacks of the famous hackernews dropbox comment to me"* (the 2007 `curlftpfs` + `SVN` dismissal).
- Why it belongs right before the validation-loop section:
  - Saying "creation is the easy part" sounds, on the surface, like agreeing with the `$200 × months` take — if generating code is solved, isn't everything trivially cloneable?
  - No, for the exact same reason `curlftpfs` wasn't Dropbox: **generating a plausible first artifact** is not the same thing as **verifying, operating, and iterating on software against messy reality**.
  - Two people with the same $200 subscription don't converge on the same software: one gets an unverified demo that rots on contact with edge cases; the other has the operational context, the validation harness, and the judgment to compound thousands of iterations without the system collapsing.

## 4. Creation is basically solved; all I care about is the validation loop (Researched practitioner examples)

- Core idea: generation without feedback is an open loop. If a human is the first thing catching broken builds, subtle regressions, or ugly UI states, you're just the world's slowest test runner.
- **Researched examples from across the industry:**
  - **Marc Brooker (AWS) — [*What's Easy Now? What's Hard Now?*](https://brooker.co.za/blog/2026/05/18/whats-easy-whats-hard.html) (May 2026):**
    - Compares coding agents to op-amp feedback circuits: feedback turns a flawed open-loop component into a precise instrument.
    - **The "Feedback Loop Hypothesis" inversion:** Building a RocksDB-class storage engine will be *easier* for agents than building an ergonomic photo-editing web app — because the storage engine has crisp safety/liveness specs, simulators, property tests, and benchmarks an agent can iterate against with zero humans, whereas the web app's loop is bottlenecked on slow, squishy human taste.
  - **Mitchell Hashimoto — [*My AI Adoption Journey*](https://mitchellh.com/writing/my-ai-adoption-journey) (Feb 2026) & OpenAI — [*Harness engineering*](https://openai.com/index/harness-engineering/) (Feb 2026):**
    - Hashimoto named Step 5 of his Ghostty workflow *"Engineer the Harness"*: anytime an agent makes a mistake, build a tool (screenshot scripts, filtered test runners) or repo rule (`AGENTS.md`) so the agent can verify its own work and never make that mistake again.
    - OpenAI's internal Codex experiment pushed the same forcing function (3–7 engineers shipping ~1,500 PRs and ~1M lines of code with zero manually typed lines) by wiring custom structural linters, browser navigation, and observability directly into the agent's inner loop.
  - **Datadog Research — [*Closing the verification loop: Observability-driven harnesses for building with agents*](https://www.datadoghq.com/blog/ai/harness-first-agents/) (Mar 2026):**
    - Built `redis-rust` and `Helix` (a Kafka-compatible streaming engine) around a verification pyramid: TLA+ specs, ~5-second Deterministic Simulation Testing (DST) runs across 10 million fault-injected seeds, bounded Kani proofs, and shadow production telemetry.
    - Concrete catch: DST caught a WAL bug (in-memory truncation before on-disk sync under an injected disk fault) in seconds — something unit tests missed and human review likely would too.
    - Once correctness was locked in by the harness, the agent hill-climbed `Helix` to ~93% of peak disk throughput and cut `redis-rust` memory by 87%.
    - Great line/framing: code review becomes a bloom filter rather than the source of correctness — less like reading every line of a diff, more like reading `EXPLAIN ANALYZE`.
  - **Spotify ("Honk") — [*Background Coding Agents: Predictable Results Through Strong Feedback Loops*](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3) (Dec 2025):**
    - Running unattended fleet migrations across thousands of services: wrapped build/test systems behind automatic MCP verifiers (and Claude Code stop hooks) that parse noisy compiler logs down to just the actionable failure lines, plus a separate diff-vs-prompt judge that vetoed ~25% of runs where the agent wandered outside scope.

## 5. Pushing ambition and creativity

- Once creation is cheap and the validation loop holds the floor, the real bottleneck is what you bother to ask for.
- **Felix Rieseberg (Anthropic) — [*How to be more ambitious: A tutorial for humans with models*](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) (Oct 13, 2026):**
  - Beyond *Speed* (doing the same ticket faster — table stakes), ambition breaks into three axes:
    - **Altitude:** Stepping up from the task to the outcome (going from *"fix this crash"* to wiring crash reports, git mappings, and OS VMs so the standing goal is *"keep our apps crash-free"*).
    - **Depth:** Insisting on expert-grade methods/tools, raw data instead of pre-digested summaries, unreasonable targets (ask for 200ms, not 5s), and an external judge rather than letting the model grade its own homework.
    - **Range:** Pulling in disciplines and tools you wouldn't normally touch economically (like my own experience using LiDAR + Google 3D Tiles for [*Isometric Seattle*](/2026/11/11/isometric-seattle.html)).
  - **Self-efficacy:** Rieseberg's point on George Dantzig (solving two open statistics problems because he arrived late and thought they were homework) and Roger Bannister's four-minute mile — our priors on what's "too big for an afternoon" are calibrated to pre-model engineering costs.
- **Lauren Tan (`@poteto`) — [Nov 28, 2026 tweet](https://x.com/poteto/status/2126754224843473374):**
  - *"your prompts should feel a little delusional: make this 100x faster / delete half the codebase without breaking anything / turn every bug we've ever fixed into a property test / find all implicit invariants, formally prove them or find counterexamples"*
  - **Synthesis / punchline:** Notice why every single one of Lauren's prompts works — each one fits in a tweet, aims unreasonably high, and *bakes the validation loop right into the ask* (a benchmark, an existing test suite, property tests, a formal prover/counterexample). Short prompt + real backpressure = license to be a little delusional.
