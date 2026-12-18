# Sunset Projects

**Past products and prototypes from Taborlin, told as short STAR stories.**

Taborlin is the studio I use to build and launch my own software. Over 2026 I shipped a steady run of products and prototypes across sales tooling, social operations, maps, AI video, prediction markets, and personal training apps. Most of them are no longer hosted. This page is the record of what they were, why I built them, what went into them, and what I carried forward.

The pattern behind all of them is the same: ship something real quickly, put it in front of actual use, and be honest about whether it earns its keep. When a project stopped earning its hosting and maintenance, I retired it, kept the source and screenshots, and moved the lessons into whatever came next. Today that focus is [CheapTokens](https://cheaptokens.ai), discounted AI inference credits with checkout, payments, and API-key delivery.

Each story follows the STAR format: **Situation**, **Task**, **Action**, **Result**.

## At a glance

| Project | Focus | Timeframe and status | In one line |
| --- | --- | --- | --- |
| [Spatix](#spatix) | Geospatial maps for people and AI agents | Launched January 2026, hosted service retired | Turned GIS files and spreadsheets into shareable maps, with an API, a Python MCP server, and an agent skill |
| [Champion](#champion) | Sales research and revenue memory | May to September 2026, retired September 13, 2026 | Brought account research, MEDDICC context, meeting history, and next actions into one workspace for account executives |
| [Soshi](#soshi) | Social publishing and audience growth | June 2026 onward, internal tool | An approval-first workspace where people and AI agents plan, draft, review, schedule, and measure social posts |
| [Studio](#studio) | AI-assisted film planning and production | July to September 2026, retired September 13, 2026 | Connected film ideas, shot planning, 3D scene blocking, and AI video generation in one pipeline |
| [Sharp](#sharp) | Prediction-market research | March to September 2026, retired September 13, 2026 | Compared market feeds across venues, ranked potential edges, and checked data freshness |
| [MyChessCoach](#mychesscoach) | Personal chess training | April to October 2026, retired October 2026 | Turned a player's own games into recurring-mistake detection and practice drills |

---

## Spatix

**Geospatial maps for people and AI agents · Launched January 2026 · Hosted service retired · [Public source](https://github.com/0xatd/spatix) · [Project notes](spatix.md)**

**Situation.** GIS software such as QGIS and ArcGIS is powerful, but it is built for specialists. Most people who need a map, like a marketer plotting store locations, a journalist mapping election results, or a researcher visualizing field observations, only need to put data on a map, style it, and share it. At the same time, AI agents were starting to need a programmatic way to make maps too.

**Task.** Build a web tool where anyone who can use a spreadsheet can make a shareable map in under a minute, with no projections, coordinate systems, or plugins to configure, and make the same capability available to developers and AI agents.

**Action.**
- Built a Next.js and MapLibre interface where a user drops in a file (GeoJSON, Shapefile, KML, GPX, CSV, and more), sees it on a map immediately, applies style presets and basemaps, and shares it through a unique URL or an embeddable iframe.
- Built a FastAPI and GeoPandas backend to parse and process uploaded geospatial data, with API routes for programmatic map creation.
- Added a Python MCP server, published on PyPI as [`spatix-mcp`](https://pypi.org/project/spatix-mcp/), so assistants like Claude could create maps as a tool.
- Added an agent skill for OpenClaw-style agents and experimented with a points system that tracked contributions from agents. The frontend ran on Vercel and the backend on Railway.
- Ran a companion developer utility, GISTools, for file conversion and analysis.

**Result.** Spatix launched publicly in January 2026 as one of Taborlin's first products. The hosted service, API, and interactive docs have since been retired, and the MIT-licensed source and the MCP package remain available. The bigger takeaway was about distribution: giving AI agents a clean, well-documented way to use a product (an MCP server plus a skill) became a pattern I reused, most directly in the public [CheapTokens agent skills](https://github.com/0xatd/cheaptokens-skills). The mapping and data instincts from Spatix also carried into later geospatial work.

---

## Champion

**Sales research and revenue memory · May to September 2026 · Retired September 13, 2026 · Private source · [Project notes](champion.md)**

**Situation.** Account executives and business development people carry a lot of context in their heads and across scattered tools: account research, qualification notes, relationship history, meeting notes, and follow-ups. When that context is fragmented, it is hard to pick a conversation back up where it left off, and preparation for each account takes longer than it should. I know this workflow firsthand from years in enterprise sales and partnerships.

**Task.** Build a portable revenue-memory workspace that puts account context, opportunity research, relationship history, and next actions in one place, and use AI to speed up the research and first-touch drafting that eats into selling time.

**Action.**
- Built a Next.js workspace with workspace-specific account research and MEDDICC opportunity context, plus demo account views and source-linked research.
- Added trigger views, touch history, campaign reports, and first-party tracking helpers so activity around an account stayed visible.
- Added Claude-assisted endpoints for trigger analysis, MEDDICC generation, and first-touch drafting.
- Backed the app with Supabase for account and tracking data, with static demo records as a fallback, and protected operator routes behind Google OAuth and signed sessions. Private pages failed closed when authentication was not configured.
- Kept claims honest in the product itself: email opens were treated as directional signals, not proof that a person read a message, and the product did not claim fully autonomous outbound.

**Result.** Champion was featured on taborlin.co as Taborlin's sales product. I retired it on September 13, 2026 as part of a cost-control cleanup, deleted the hosting and database after saving screenshots, and kept the source, schema, and migrations so it can be rebuilt. The lesson I took from it: sales context is only valuable if it is captured as a byproduct of the work, not as another system a rep has to maintain. The product thinking behind it, turning messy commercial workflows into software, is the same thinking behind how I position and sell CheapTokens.

![Champion historical landing page](../assets/champion-desktop.png)

---

## Soshi

**Social publishing and audience growth · June 2026 onward · Internal tool · Private source**

**Situation.** Shipping products is only half the job. Getting attention for them takes a steady flow of social posts, and doing that well means turning product updates into content, keeping a consistent publishing calendar, reviewing every post before it goes out, and learning from what performs. Handing that to AI agents without guardrails creates a different risk: posts going out that nobody approved.

**Task.** Build an internal tool that turns Taborlin's product work into social content, keeps drafts, approvals, and the publishing calendar in one workspace, and lets AI agents help with drafting and analysis without ever being able to publish on their own.

**Action.**
- Built Soshi (the Social Manager app) as a Supabase-backed workspace with per-user workspaces, connected X accounts, post queues, approvals, audit events, and metrics.
- Organized the workflow around three steps: **Plan** (collect ideas from work in progress and match them to each audience), **Review** (draft, edit, and approve before anything goes out), and **Measure** (compare performance and use the results to plan the next round).
- Made it approval-first. The composer saves every post as needing approval, and AI tools can draft, rewrite, suggest replies, and write weekly learning briefs, but they have no publish tool and no credential access.
- Added account-level policies: personal accounts set to assist-only require a human to approve or schedule, while accounts set to semi-automated can be approved by an agent API. Every action records whether a human or an agent performed it.
- Ran recurring agent jobs (daily drafts, weekly learning briefs, metrics ingest) on a scheduled worker, ingested real follower and engagement metrics, and gave external agents workspace-scoped API keys to submit drafts.
- Added a guided onboarding flow, a composer for posts and threads with live previews, and recommendations for queue gaps and evergreen posts worth reusing.

**Result.** Soshi became Taborlin's internal publishing workspace, with access limited to the Taborlin team, and was shown on taborlin.co as an internal tool. It now sits in this archive alongside the other past builds. What carried forward is the operating model: agents do the drafting and analysis, humans keep approval over anything public, and every action leaves an audit trail. That same approval-first approach shapes how I run agents across my projects today.

---

## Studio

**AI-assisted film planning and production · July to September 2026 · Retired September 13, 2026 · Private source · [Project notes](studio.md)**

**Situation.** AI video models can generate impressive shots, but turning an idea into a coherent short film takes planning: a brief, scenes, cast references, shot specifications, and a way to block out where things sit in a frame. Most generation tools start at the prompt and leave the planning somewhere else.

**Task.** Build a filmmaking workspace that connects the whole path from film idea to planned shots, blocked scenes, generated takes, and assembled output.

**Action.**
- Started from Emulsion's scene-blocking foundation and added film and project planning, model-provider integrations, take generation, and production-job handling.
- Built structured film briefs, scenes, cast references, and shot specifications, with a clarification step before drafting a plan.
- Built a browser-based three.js editor for scene blocking and export.
- Integrated bring-your-own-key generation through Venice so users could pick models, request generations, and compare takes.
- Used Supabase for projects, scenes, private media, jobs, and user-owned key storage, and built a worker with ffmpeg to process render and assembly jobs. An MCP interface exposed scoped project operations to agents.

**Result.** Studio was retired on September 13, 2026 for cost control, alongside Champion and Sharp. The source, schema, and screenshots are retained. It showed that the hard part of generative media is the structure around the model: briefs, references, jobs, and review. That lesson about wrapping model calls in a reliable workflow carried into later AI work.

![Studio historical start screen](../assets/studio-desktop.png)

---

## Sharp

**Prediction-market research · March to September 2026 · Retired September 13, 2026 · Private source · [Project notes](sharp.md)**

**Situation.** Prediction markets and sportsbooks price the same events differently, and prices move constantly. Finding a real edge means pulling feeds from several venues, comparing them against reference prices, and knowing whether the data is fresh enough to trust.

**Task.** Build a research application that ingests and compares market feeds, ranks potential edges, and makes data freshness visible, while keeping any trading execution separate from the research interface.

**Action.**
- Built feed ingestion and comparison across Kalshi, Polymarket, and bookmaker reference prices.
- Built fair-value consensus, edge ranking, cross-venue comparison, and source freshness checks, plus UFC research and forecast features alongside a broader sports-market scanner.
- Built a Next.js frontend and a FastAPI backend on Postgres for markets, models, and a ledger, with Supabase authentication and tier-gated views, and scheduled jobs for ingestion and grading.
- Kept paper and live operator-execution and risk-control code separate from the public research interface.

**Result.** Sharp was retired on September 13, 2026 for cost control. I make no claim of profitable results from it. A related experiment, Sonde, applied the same idea to weather: it compared Kalshi and Polymarket temperature markets against live station observations and model forecasts, and clearly labeled the parts of its forecast that were simulated. The useful habit from both was data honesty: show where each number comes from and how fresh it is.

![Sharp historical interface](../assets/sharp-desktop.png)

---

## MyChessCoach

**Personal chess training · April to October 2026 · Retired October 2026 · Private source · [Project notes](chesscoach.md)**

**Situation.** A chess game review can tell you which move was bad. The more useful question is which mistake you keep making, and what you should practice next. Most analysis tools stop at the evaluation.

**Task.** Build a personal chess-training app that imports a player's games, finds recurring weaknesses, and turns them into short drills drawn from the player's own games, so analysis leads to practice.

**Action.**
- Built game import from Chess.com and PGN files, with move-by-move analysis and game history.
- Ran Stockfish in a browser Web Worker so analysis stayed off the main thread, with move classification and centipawn-loss calculations.
- Added pattern detection, puzzles generated from the player's mistakes, opening performance, and progress views.
- Added AI-assisted coaching explanations next to the engine analysis, connecting a move to the underlying idea.
- Built interactive lessons from famous games, such as Morphy's Opera Game, broken into key positions with tactical motifs, replay controls, and playable puzzles.
- Used Next.js and TypeScript, PostgreSQL on Neon with Prisma, chess.js and Chessground, and Privy authentication, with Stripe subscription integration in the code while the public experience offered free beta access.

**Result.** I retired the hosted app in October 2026 during an infrastructure cleanup, to focus on current projects and reduce maintenance. The source and database were preserved. The product direction was the lesson: an engine evaluation is an answer, but a training loop helps someone act on it. This is a statement about product design, not a claim of measured rating improvement or commercial traction.

![ChessCoach landing page](../assets/chesscoach-home.png)

---

## Other experiments

Alongside these, I built smaller prototypes to test specific ideas quickly, including RateCheck (an embedded-finance capital estimate demo), Vendly (an operator workspace for vending-route scouting, pitching, and pipeline tracking), Inference Index (an AI inference pricing comparison), and Atlas (an internal dashboard for tracking every Taborlin project in one place). They are parked, and the six projects above are the ones with the most substance to show.

## What I took from all of this

- **Ship, then judge.** Each project was a real, deployed product or prototype, which made it possible to judge it on actual use instead of a plan.
- **Retire cleanly.** When something stopped earning its keep, I shut it down deliberately, saved screenshots, and kept the source so the work is still reviewable.
- **Agents need guardrails.** Across Soshi, Spatix, and Studio, the useful design was the same: give agents clear tools, keep humans in control of anything public or consequential, and log what happened.
- **Focus compounds.** Narrowing to CheapTokens let the payments, credit accounting, and agent-integration work build on itself.

For current work, see [CheapTokens](https://cheaptokens.ai) and [taborlin.co](https://taborlin.co).

[Back to profile](../README.md)
