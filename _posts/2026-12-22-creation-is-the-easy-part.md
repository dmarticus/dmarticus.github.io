---
title: "Creation Is the Easy Part"
layout: post
published: false
tags: [ai, engineering, software, reflection, work]
post_summary: "Producing code with models is mostly a solved problem. What still moves the needle for me now: outcome skills over output skills, prompts that fit in a tweet, obsessing over the validation loop, and pushing myself to be more ambitious."
---

In late October, Justin Duke published [*1890*](https://www.jmduke.com/posts/1890.html) – named after the U.S. Census report declaring the American frontier closed – about realizing he suddenly had very little left to say about his day-to-day LLM setup. After a year of monthly dispatches on workflows and tools, the models had gotten good enough that he stopped tinkering. No elaborate context rituals, no bespoke agent incantations; just a frontier model, a straightforward harness, and more time than ever spent on internal tools and hard product problems.

That resonated with me. Earlier this year I was [iterating constantly on my setup](/2026/02/02/spinning-the-wheel.html), trying to squeeze cleaner first-pass code out of agents. Lately, almost all of that tinkering has evaporated. Creation – turning a clear idea into working code – feels mostly solved.

What _hasn't_ evaporated is the gap between spinning up agents and actually shipping ambitious, reliable work. My mental model for what still matters has collapsed down to four things:

1. **Outcome skills, not output skills.**
2. **Prompts short enough to fit in a tweet.**
3. **Obsessing over the validation loop.**
4. **Pushing myself to be way more ambitious.**

## Outcome skills, not output skills

When agent skills first started circulating on GitHub and Twitter, most of them were what I think of as _output skills_: long markdown checklists trying to teach the model how to write cleaner React, format prose without clichés, or follow someone's rigid twelve-step TDD ritual.

I've mostly soured on those. Every model generation makes half of those instructions obsolete, and the other half quietly calcifies into superstition nobody wants to delete. As Justin pointed out in *1890*, modern models rarely need you to micromanage how they write code.

Skills still matter a ton to me, though – just a completely different kind. My former PostHog teammate Andy Maguire wrote a great breakdown of this in [*How I use skills for everything*](https://posthog.com/blog/how-i-use-skills-for-everything). Andy isn't using skills to teach the model coding tricks; he's using them as portable, versioned context systems oriented around _outcomes_:

- **Living project trackers** (`HANDOVER.md`, open issues, rolling changelogs) that agents read at the start of a session and update at the end, so work compounds across days and surfaces.
- **Maps of messy systems**, like a warehouse skill with entity diagrams, join keys, and SQL recipes verified against real tables.
- **Runbooks that learn**, where every production investigation appends the new failure class so the next agent debugging an incident doesn't start from zero.
- **Daily drivers and scheduled scouts** that check live API and CI state first, surface what's stuck, and kick off follow-up tasks to get PRs across the line.

That distinction – _output skills_ vs. _outcome skills_ – clarified why some skills feel like dead weight while others feel indispensable. Instructions for how to produce an artifact age poorly. Shared operational memory about what's true in your system, what bit you last week, and what "done" looks like only gets more valuable as models get stronger.[^stop-hooks]

[^stop-hooks]: A closely related rule I scribbled in my notebook earlier this year: anything that isn't "generate more text" should be mediated by a deterministic script or tool inside the skill, rather than prose instructions hoping the model remembers every step.

## My prompts fit in a tweet

Back in March, I wrote about [hitting diminishing returns on long prompts](/2026/03/24/agentic-failure-modes.html) when trying to pre-specify UI polish. At the time, I thought of that mostly as a frontend quirk. Now it's how I prompt almost everything. If a prompt wouldn't fit in a tweet, I treat it as a smell.

Part of this is just capability. Models are much better at reading a repository, tracing call sites, and finding the right seams on their own than they are at following a five-paragraph implementation recipe I wrote from memory. When I over-specify the _how_, I usually anchor the agent to my first, shallowest guess at the solution.

The bigger reason is diagnostic. When I catch myself writing a wall of text in a prompt box, one of two things is usually broken upstream:

1. **Durable context is missing from the environment.** If I have to explain how our test database works or which service owns billing invariants in my prompt, that knowledge belongs in the repo, the harness, or an outcome skill – not trapped in one chat thread.
2. **I haven't actually figured out what I want yet.** As I wrote in [*Optimizing for Human Wisdom*](/2026/10/13/optimizing-for-human-wisdom.html), writing prose and talking to coworkers is how I find the right frame. Once the frame is crisp, the prompt is tiny.

## Creation is solved; optimize the validation loop

To be clear, saying "creation is the easy part" can sound perilously close to the Twitter take that [anything built on a $200/month pro plan is worth `$200 × months`](https://x.com/ollyrobot/status/2132634879250645452) because anyone else with $200 can clone it. As `@ollyrobot` pointed out in that thread, that take has the exact same energy as the famous 2007 Hacker News comment dismissing Dropbox as a weekend `curlftpfs` + `SVN` script. Confusing "a model can emit a working prototype" with "anyone can sustain a reliable product" misses where all the real engineering went. Two people with the same $200 subscription don't end up in the same place – because open-loop code generation is the cheap part, and almost all of the compounding value lives in the verification system and operational context wrapped around it.

When an agent can produce a thousand-line diff in two minutes, anything your environment can't verify automatically gets dumped onto a human reviewer. Without fast, mechanical backpressure, you stop being an engineer and become the world's slowest compiler, linter, and QA department.

A bunch of the sharpest engineering writing this year has converged on the exact same realization from different angles:

- **Feedback loops invert what's "easy" and what's "hard."** In [*What's Easy Now? What's Hard Now?*](https://brooker.co.za/blog/2026/05/18/whats-easy-whats-hard.html), AWS's Marc Brooker compares coding agents to op-amp circuits, where a tight feedback loop extracts high precision from an imprecise component. His counterintuitive conclusion is that systems software – say, a RocksDB-style storage engine – will actually prove _easier_ for agents over the long run than an ergonomic photo-editing web app. A storage engine has unambiguous specs, property tests, simulators, and benchmarks an agent can hill-climb against without human intervention; a consumer UI's feedback loop is stuck waiting on slow, squishy human taste.
- **Every agent mistake is a harness bug.** In [*My AI Adoption Journey*](https://mitchellh.com/writing/my-ai-adoption-journey), Mitchell Hashimoto coined "harness engineering" around a simple rule on Ghostty: anytime an agent makes a mistake, engineer a tool, filtered test runner, screenshot script, or repo rule so it can verify its own work and never repeat that mistake. OpenAI's Codex team [pushed the same idea to an extreme](https://openai.com/index/harness-engineering/) – shipping roughly a million lines of internal product code across ~1,500 PRs with zero manually typed lines – by treating every agent stumble as a prompt to build deterministic custom linters, browser checks, and observability hooks directly into the agent's inner loop.
- **Verification harnesses compound in ways code review can't.** Datadog's research team [wrote a wild breakdown](https://www.datadoghq.com/blog/ai/harness-first-agents/) of building a Redis-compatible server (`redis-rust`) and a Kafka-compatible streaming engine (`Helix`) with agents by stacking TLA+ specs, 5-second deterministic simulation testing (DST) runs across 10 million fault-injected seeds, bounded Kani proofs, and shadow production traffic. DST caught a write-ahead log bug – in-memory truncation happening before disk sync under an injected disk fault – in seconds, after unit tests passed and in a spot human review would easily miss. Once correctness was locked in by the harness, the agents hill-climbed `Helix` to ~93% of peak disk throughput. As the authors put it, code review becomes a bloom filter rather than the source of correctness: less like reading every line of a diff, and more like reading `EXPLAIN ANALYZE`.
- **Keep noisy plumbing out of the context window.** Spotify's platform team [shared a similar lesson](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3) from running their background agent ("Honk") across thousands of services: they wrapped build systems behind opaque MCP verifiers (and stop hooks) that strip thousands of lines of Maven/CI output down to just the actionable errors, paired with an independent diff-vs-prompt judge that vetoed ~25% of runs where the agent wandered outside scope before an engineer ever had to look at the PR.

That's basically all I think about when I'm setting up a project or a workflow now: _what feedback can the agent get in ten seconds without asking me?_ Types, fast isolated tests, deterministic simulations, visual diffs, preview environments, production telemetry – every layer you add raises the ceiling on how far an agent can run unattended.

## Pushing ambition and creativity

Once creation is cheap and your validation loop can hold the floor, the binding constraint stops being technical capacity. It becomes your own imagination – and, more uncomfortably, your habits around what feels "reasonable" to attempt.

Felix Rieseberg wrote a great piece recently called [*How to be more ambitious: A tutorial for humans with models*](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/). Setting aside raw speed (doing the same ticket faster, which is table stakes), he breaks ambition with models into three directions:

- **Altitude:** Moving up a level of abstraction from the task to the outcome. Instead of asking an agent to fix a crash, wire up crash reports, git mappings, and OS VMs so you can ask it to _keep the app crash-free_.
- **Depth:** Refusing shallow approximations. Insist on raw data instead of pre-digested summaries, real statistical models or profilers instead of markdown vibes, unreasonable targets (ask for 200ms, not 5 seconds), and an external judge rather than letting the model grade itself.
- **Range:** Pulling in disciplines and tools you'd never touch if you had to learn the mechanics from scratch – which was the exact unlock behind me building [*Isometric Seattle*](/2026/11/11/isometric-seattle.html) on top of LiDAR and Google's 3D Tiles despite having zero background in GIS or graphics pipelines.

Felix closes with a point from psychology about _self-efficacy_ – citing George Dantzig famously solving two open problems in statistics because he arrived late to lecture and assumed they were homework. Most of our instincts about what's "too big to try on a Tuesday afternoon" were calibrated in a world where trying meant spending two weeks writing boilerplate just to find out your idea sucked.

Lauren Tan (`@poteto`) compressed the whole ethos into [a single tweet](https://x.com/poteto/status/2126754224843473374) a few weeks ago:

> your prompts should feel a little delusional
>
> • make this 100x faster  
> • delete half the codebase without breaking anything  
> • turn every bug we've ever fixed into a property test  
> • find all implicit invariants, formally prove them or find counterexamples

Look closely at why every single one of those prompts works. Every one of them fits in a tweet. Every one of them aims unreasonably high. And every single one of them _bakes the validation loop right into the ask_ – a benchmark, an existing test suite, a property runner, a formal checker.

That's the whole game right now. Put durable operational context into outcome skills, build a validation loop tight enough that the agent knows when it's lying to itself, and then write two-sentence prompts that feel a little delusional.[^next-up]

*This is the latest in an unplanned series about AI-assisted development. Previously: [Spinning Plates](/2025/11/07/spinning-plates.html), [Racing Towards Bethlehem](/2025/11/24/racing-towards-bethlehem.html), [Spinning the Wheel](/2026/02/02/spinning-the-wheel.html), [Contra Yang, et al](/2026/02/21/contra-yang-et-al.html), [Agentic Failure Modes](/2026/03/24/agentic-failure-modes.html), [Messy Fusion](/2026/06/21/messy-fusion.html), [Optimizing for Human Wisdom](/2026/10/13/optimizing-for-human-wisdom.html), [Moving into AI Product Engineering](/2026/11/19/moving-into-ai-product-engineering.html).*

[^next-up]: I left the day-to-day harness mechanics out of this one on purpose – I probably have a separate post in me soon on moving off Conductor and living in T3, in the spirit of Justin's follow-up [*Shūden*](https://www.jmduke.com/posts/shuden.html).
