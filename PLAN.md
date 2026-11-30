# AI Social Media Studio — Master Plan

A local, browser-based "agency in a box": a team of specialised AI agents (strategist, competitor analyst, scriptwriter, designer, voiceover artist, video editor, community manager, analyst) that together run a brand's entire social presence, with you as Creative Director approving what ships.

> **Note:** your locked decisions in [`DECISIONS.md`](./DECISIONS.md) (faceless, TikTok/YouTube/Facebook, $0 budget, auto-publish) override the tool, cost and platform choices below.

Detailed bot role specifications: see [`ROLES.md`](./ROLES.md).

This document covers:

1. [The core principle (why most AI content looks generic, and how this avoids it)](#1-the-core-principle)
2. [System architecture](#2-system-architecture)
3. [The agent team: roles, inputs, outputs, tools](#3-the-agent-team)
4. [How it works: the end-to-end content loop](#4-how-it-works--the-content-loop)
5. [The anti-generic quality system](#5-the-anti-generic-quality-system)
6. [Retention & engagement playbook (the craft the agents must know)](#6-retention--engagement-playbook)
7. [Tech stack & third-party services](#7-tech-stack--services)
8. [Data model](#8-data-model)
9. [Build roadmap (phased)](#9-build-roadmap)
10. [Costs](#10-running-costs-rough)
11. [Risks, platform rules & compliance](#11-risks-platform-rules--compliance)
12. [Skills you need as the human operator](#12-skills-you-need-as-the-operator)
13. [Decisions to make before building](#13-decisions-to-make-before-building)

---

## 1. The core principle

AI content looks generic for four reasons. Each one gets a structural fix:

| Why it looks generic | Structural fix in this system |
|---|---|
| The model has no specific input, so it writes the "average of the internet" | Every agent reads a **Brand Bible**, **Audience file** (real customer language), and a **Swipe File** of proven content before it writes anything |
| One prompt does everything at once | **Specialist agents** with narrow jobs, each with its own craft rules, chained in a pipeline |
| Nobody pushes back on the first draft | A **Critic agent** scores every asset against a rubric and sends it back until it passes; then **you** approve |
| Nothing is learned from results | An **Analyst agent** pulls performance data each week and rewrites the playbook (what hooks, formats and topics actually worked) |

The rule: **the agents produce volume and craft; you supply taste, truth and final approval.** Nothing auto-publishes until a content type has earned trust (see Phase 5).

---

## 2. System architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                    LOCAL WEB APP  (http://localhost:3000)            │
│  Dashboard · Content Calendar · Approval Queue · Brand Bible editor  │
│  Asset Library · Agent Chat · Analytics                              │
└───────────────┬──────────────────────────────────────────────────────┘
                │
┌───────────────▼──────────────────────────────────────────────────────┐
│                 ORCHESTRATOR ("Producer" agent)                      │
│  Turns a goal ("next week's content") into jobs, routes jobs to      │
│  specialists, tracks status, enforces quality gates                  │
└──┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬───────────┘
   │      │      │      │      │      │      │      │      │
 Strat  Comp.  Trend  Script Design Voice  Video  Critic Community  Analyst
 -egist Analyst Scout Writer  -er   -over  Editor        Manager
   │      │      │      │      │      │      │      │      │
┌──▼──────▼──────▼──────▼──────▼──────▼──────▼──────▼──────▼───────────┐
│ TOOL LAYER                                                           │
│ web search/fetch · platform APIs · image gen · ElevenLabs · Whisper  │
│ FFmpeg / Remotion render · Canva/templates · scheduler               │
└──────────────────────────────┬───────────────────────────────────────┘
┌──────────────────────────────▼───────────────────────────────────────┐
│ MEMORY / KNOWLEDGE                                                   │
│ SQLite DB (jobs, posts, metrics) · /brand (bible, voice, audience)   │
│ /swipe (proven examples) · /assets (images, audio, video)            │
│ /playbook (learned rules, updated weekly by Analyst)                 │
└──────────────────────────────────────────────────────────────────────┘
```

**Why this shape**

- **Local web app**: runs on your machine, opened in any browser. Your brand data, footage and API keys stay local.
- **One orchestrator + specialists**: each specialist has a short, sharp system prompt and only the tools it needs. That is far more consistent than one giant "do everything" prompt.
- **Files as the knowledge base**: the Brand Bible, voice guide and playbook are plain Markdown files you can read and edit. Agents read them on every job.
- **Job queue**: rendering video and generating voice takes minutes; jobs run in the background and the UI shows progress.

---

## 3. The agent team

Each agent = a system prompt (role + craft rules) + the brand files + a narrow tool set + an output schema (structured JSON so the next agent can use it).

### 3.1 Producer (orchestrator)
- **Job**: Break goals into a plan, dispatch to specialists, chase quality gates, assemble the approval queue.
- **Input**: Your request ("plan next week", "turn this podcast into 10 clips"), the calendar, the playbook.
- **Output**: A job graph with statuses.
- **Model**: Claude Opus 5.5 (it needs the best judgment).

### 3.2 Brand Strategist
- **Job**: Owns positioning, content pillars, monthly themes, goals/KPIs. Writes and maintains the Brand Bible with you during onboarding.
- **Output**: `brand/bible.md`, `brand/pillars.md`, monthly campaign briefs.
- **Key skill**: picking a *narrow, ownable* angle. "Fitness tips" is generic; "strength training for desk workers over 40, explained by a physio" is ownable.

### 3.3 Competitor Analyst
- **Job**: Tracks 5–15 competitors and 5–10 "aspirational" accounts (outside your niche, great at format). Weekly report: their top posts, hook patterns, formats, posting cadence, comment sentiment, **gaps nobody is covering**.
- **Tools**: web search/fetch, official platform APIs where available, manual CSV/screenshot import (see §11 on scraping).
- **Output**: `reports/competitors/YYYY-WW.md` + new entries in the Swipe File, each tagged with *why* it worked.

### 3.4 Trend Scout
- **Job**: Daily scan of trending audio, formats, memes, news in the niche, seasonal moments. Scores each trend for brand fit (0–10) and shelf life (hours/days/weeks).
- **Output**: A "trend board" with ready-to-use angles. Only trends scoring ≥7 on fit are proposed.

### 3.5 Content Planner / Ideation
- **Job**: Turns pillars + competitor gaps + trends + playbook into a calendar of post briefs. Enforces mix (e.g. 40% educate, 25% entertain, 20% proof/story, 15% promote).
- **Output**: One **brief** per post: pillar, format, platform, goal, core idea, target emotion, CTA, references from the Swipe File.

### 3.6 Scriptwriter / Copywriter
- **Job**: Writes reel/TikTok/Shorts scripts, carousel copy, captions, threads, LinkedIn posts — **always in the brand voice**.
- **Process (non-negotiable)**:
  1. Generate **10 hooks** across different hook types (see §6), self-rank, keep top 3.
  2. Write the script beat-by-beat with timestamps and on-screen text.
  3. Write a **shot list / B-roll list** for the editor.
  4. Run the "delete 20%" pass: cut every word that doesn't earn its place.
- **Output**: JSON script `{hooks[], beats[{t, voiceover, on_screen_text, visual, sfx}], caption, hashtags, cta}`.

### 3.7 Graphic Designer / Art Director
- **Job**: Carousels, thumbnails, covers, quote cards, story frames.
- **How it avoids "Canva look"**: works from a **locked design system** (`brand/design.json`: fonts, colour tokens, grid, logo rules, 6–10 master templates) and fills templates with code (HTML/CSS → PNG via a headless browser), rather than generating whole layouts with AI. AI image generation is used for *elements* (backgrounds, illustrations, product scenes), never for text.
- **Output**: PNGs in every needed aspect ratio (1:1, 4:5, 9:16, 16:9).

### 3.8 Voiceover Artist
- **Job**: Turns scripts into narration. Picks voice, pace, emphasis; marks pauses and stresses; rewrites lines that read well but sound bad.
- **Tools**: ElevenLabs (or similar). Option to clone **your own voice** (with consent) for authenticity.
- **Output**: WAV/MP3 + word-level timestamps (for captions and cut timing).

### 3.9 Video Editor
- **Job**: Assembles the reel: footage/B-roll, voiceover, captions, music bed, SFX, zooms, pattern interrupts, cover frame.
- **Tools**: **Remotion** (React-based programmatic video) or **FFmpeg** pipelines; Whisper for transcribing your raw footage; auto-clipping of long videos into shorts.
- **Edit rules it follows** (see §6.3): visual change every 1.5–3 s, captions burned in and styled per brand, first frame = the hook, loopable ending, music ducked under voice.
- **Output**: 1080×1920 MP4 + cover image + an edit decision list you can tweak.

### 3.10 Critic / Quality Gate
- **Job**: Scores every asset against the rubric in §5.4 *before you see it*. Anything under the bar goes back to the creator agent with specific notes (max 3 rounds).
- **Model**: Opus 5.5, separate prompt, told to be harsh. It sees the brief, the brand bible and the playbook, not the creator's reasoning.

### 3.11 Community Manager
- **Job**: Drafts replies to comments/DMs in brand voice, flags leads, flags crises, surfaces FAQ themes back to the Planner ("12 people asked about X this week → make a post").
- **Rule**: replies are drafted, you approve in bulk. Never auto-DMs.

### 3.12 Analyst
- **Job**: Weekly pull of metrics (platform APIs or CSV export), ranks posts by **signal metrics** (3-second hold, average watch %, saves, shares, follows-per-view, profile visits), explains *why* winners won, and **rewrites `playbook/learned.md`** with concrete rules ("Question hooks beat stat hooks 2:1 on Reels for us; stop using X").
- **Output**: Weekly report + playbook diff for you to approve.

### 3.13 Publisher / Scheduler
- **Job**: Formats per platform (character limits, aspect ratio, hashtags, alt text) and schedules via official APIs or a scheduler tool. Only publishes approved items.

---

## 4. How it works — the content loop

### Weekly cycle

```
MON  Analyst → last week's report + playbook update   (you approve, 10 min)
     Competitor Analyst + Trend Scout → reports
TUE  Planner → next week's calendar of briefs          (you approve/edit, 15 min)
TUE–WED  Production (automatic):
     Scriptwriter → Critic → Voiceover → Editor → Critic
     Designer → Critic
     Copywriter (captions) → Critic
THU  Approval Queue: you review finished assets        (you, 30–60 min)
     Approve / request changes / reject (with a reason → feeds playbook)
FRI  Publisher schedules everything for the next week
DAILY  Community Manager drafts replies (you approve, 10 min)
       Trend Scout flags fast trends (optional same-day post)
```

**Your time: ~2–3 hours/week**, mostly taste and approval. Plus any filming you do yourself (strongly recommended: see §5.5).

### Lifecycle of a single reel

1. **Brief** (Planner): "Pillar: myths. Format: talking-head + B-roll. Goal: saves. Idea: 3 'healthy' habits that wreck your sleep. Emotion: surprise → relief. CTA: save for tonight."
2. **Hooks** (Scriptwriter): 10 candidates → top 3, e.g. *"Your evening walk might be the reason you can't sleep."*
3. **Script** (Scriptwriter): 32 seconds, 7 beats, on-screen text per beat, B-roll list.
4. **Critic pass 1**: hook strength 8/10, but beat 4 is vague → rewrite.
5. **Voiceover**: generated with word timestamps (or you record it on your phone and upload).
6. **Edit** (Editor): pulls your footage + stock/AI B-roll, burns styled captions, adds zooms on key words, SFX on transitions, music at -18 dB under voice, loops last frame into first.
7. **Cover** (Designer): from the cover template.
8. **Critic pass 2**: watches the render via frame samples + transcript, checks pacing and brand rules.
9. **You**: approve or comment directly on the timeline.
10. **Publish** → **Analyst** tracks it → lessons flow back into the playbook.

---

## 5. The anti-generic quality system

This is the most important section. The tech is easy; this is what makes the output good.

### 5.1 Onboarding: build the Brand Bible (week 1, with you)
The Strategist interviews you and writes these files. **Do not skip or rush this.**

- `brand/bible.md` — who you are, what you believe, what you're against, your origin story, proof points, offers.
- `brand/voice.md` — voice built from **your real writing/speech** (paste 20+ of your messages, captions, transcripts). Includes: words you use, words you never use, sentence length, humour style, 10 "sounds like us / doesn't sound like us" pairs.
- `brand/audience.md` — 2–3 audience segments with **their exact words** (from reviews, comments, Reddit, DMs, sales calls): pains, desires, objections, what they've tried.
- `brand/pillars.md` — 3–5 content pillars, each with 20 seed ideas.
- `brand/design.json` — colours, fonts, logo, grid, caption style, motion style.
- `brand/banned.md` — phrases that instantly read as AI ("In today's fast-paced world", "Let's dive in", "game-changer", "unlock", "elevate", em-dash overuse, "It's not X, it's Y" patterns, emoji bullet lists…). The Critic auto-rejects these.

### 5.2 The Swipe File
A library of 100+ proven posts (yours, competitors', aspirational accounts), each tagged: format, hook type, structure, why it worked, metrics. Writers must cite 1–2 swipe references per brief. This is how agents learn **taste** instead of averages.

### 5.3 Specificity rules (enforced in every writer prompt)
- Every post contains at least one **specific**: a number, a name, a place, a story, a mistake, a result.
- No claim without a source or personal experience.
- One idea per post.
- Write at a 5th–7th grade reading level for short-form.
- Say the surprising thing first.

### 5.4 The Critic's rubric (score 1–10, must average ≥8, no item <6)

| Criterion | Question |
|---|---|
| Hook | Would a stranger stop scrolling in the first 1 second (visual) and 3 seconds (verbal)? |
| Specificity | Is there something here only *this* brand could say? |
| Value density | Is there a payoff every 3–5 seconds / every slide? |
| Voice | Does it sound like `voice.md`? Any banned phrases? |
| Retention design | Open loop, pattern interrupts, payoff at the end, loop/rewatch? |
| Visual quality | On-brand, readable on a phone, safe zones respected? |
| Truth | Any unsupported claims, fake urgency, misleading before/after? |
| CTA | One clear, low-friction action that matches the goal? |

### 5.5 Human authenticity layer
Fully synthetic accounts (AI avatar + AI voice + stock B-roll) plateau fast and platforms increasingly label and down-rank them. Highest-performing setup:

- **You (or a team member) on camera** for 30–50% of content: film in batches of 10–20 clips, once every 1–2 weeks, from scripts the agents wrote. The agents handle everything else.
- Real photos of real work, behind-the-scenes, customer stories (with consent).
- AI is used for scripting, editing, design, B-roll, captions, voice *assistance*, research.

### 5.6 Learning loop
Every rejection you make requires a one-line reason. Reasons + performance data → Analyst → `playbook/learned.md`. Every agent reads the playbook. After ~8 weeks the system writes noticeably more "like you".

---

## 6. Retention & engagement playbook

These rules go into the Scriptwriter, Editor, Designer and Critic prompts.

### 6.1 Hook types (Scriptwriter rotates through these)
1. **Contrarian** — "Stop drinking water first thing in the morning."
2. **Specific result** — "This 4-line email got me 11 clients."
3. **Mistake/callout** — "If you're posting at 9am, you're doing it wrong."
4. **Curiosity gap** — "There's one setting on your iPhone that…"
5. **Story in medias res** — "I was 20 minutes from losing the biggest client we've ever had."
6. **Question to a niche** — "Gym beginners over 40, is this you?"
7. **Visual hook** — something unexpected happening in frame 1 before any word.
8. **List promise** — "3 tools I'd pay for twice."
9. **Before/after tease** — show the end result first.
10. **Direct identity** — "This is for the designers who hate selling."

Every hook = **verbal hook + visual hook + on-screen text hook**, all landing in the first 1–2 seconds.

### 6.2 Short-form script structure
```
0–2s    HOOK (stop the scroll)
2–5s    STAKES / open loop ("…and #3 is the one nobody talks about")
5–25s   VALUE BEATS — one idea per beat, payoff every 3–5s
25–30s  PAYOFF (close the loop, the best point last)
last 1s CTA or LOOP (last line flows into first line so it rewatches)
```
Target lengths: 7–15 s (entertainment/trends), 20–45 s (education), 60–90 s (story, only when the story earns it).

### 6.3 Editing rules
- Visual change every **1.5–3 s** (cut, zoom, B-roll, text pop, angle change).
- **Captions always on**, 2–4 words per line, keyword highlighted in brand colour, inside platform safe zones.
- Cut every breath, filler word and pause > 0.3 s from talking-head footage.
- **SFX** on transitions and text pops (subtle), music bed ducked under voice.
- Emphasis zoom (105–115%) on key words.
- First frame must work as a still (it's what people see before it plays).
- No logo bumpers or intros. Ever.

### 6.4 Carousel rules
- Slide 1 = hook + visual promise; slide 2 = reason to keep swiping.
- One idea per slide, max ~25 words.
- Last slide = summary + save/share CTA.
- 7–10 slides for education. Consistent template, bold contrast.

### 6.5 Engagement mechanics
- Optimise for **saves and shares** (they drive reach more than likes): checklists, templates, "send this to someone who…".
- Reply to every comment in the first hour (Community Manager drafts, you approve fast).
- Pin a comment that adds value or asks a question.
- "Comment KEYWORD for the guide" flows only via official tools, honest and delivered.
- Series content ("Part 3 of…") to build return viewers.

---

## 7. Tech stack & services

### Recommended core (local app)
| Layer | Choice | Why |
|---|---|---|
| App | **Next.js (TypeScript)** + Tailwind | One codebase for UI + API routes; runs at `localhost` |
| AI | **Anthropic TypeScript SDK** (`@anthropic-ai/sdk`), Claude Opus 5.5 for strategy/writing/critique; Claude Haiku 5.5 or Sonnet 5.5 optional for bulk, cheap tasks | Tool use + structured outputs for agent handoffs |
| Agent loop | SDK **Tool Runner**, run locally (you host the loop). Optional later: Anthropic **Managed Agents** for scheduled jobs that run while your laptop is off | Local keeps files/footage on your machine |
| DB | SQLite via Drizzle or Prisma | Zero setup, single file |
| Job queue | BullMQ + Redis, or a simple SQLite-backed queue | Long renders in background |
| Graphics | HTML/CSS templates → PNG with Playwright | Pixel-perfect, on-brand, scalable |
| Video | **Remotion** (programmatic) + FFmpeg | Templates for caption styles, zooms, layouts |
| Transcription | OpenAI Whisper API or local whisper.cpp | Word-level timestamps for captions/cuts |
| Voice | ElevenLabs (TTS, voice clone, SFX, music) | Best quality; licensed for commercial use on paid tiers |
| Images | An image model of your choice (e.g. FLUX, Ideogram for text-heavy, Nano Banana for edits) | For elements and B-roll stills, not layouts |
| AI B-roll (optional) | Veo / Kling / Runway / Luma | Short establishing shots only |
| Stock | Pexels / Pixabay APIs, Storyblocks (paid) | Real footage beats AI footage for trust |
| Music | Licensed library (Epidemic Sound, Artlist) or ElevenLabs Music | Avoid muted/claimed audio |
| Publishing | Official APIs (Meta Graph API for IG/FB, TikTok Content Posting API, YouTube Data API, LinkedIn API) or a scheduler with an API (Buffer, Later, Metricool, etc.) | Never automate via logged-in browser bots |
| Analytics | Same platform APIs + CSV import fallback | |

### Folder structure
```
/app                Next.js UI + API routes
/agents             one file per agent: prompt, tools, output schema
  producer.ts  strategist.ts  competitor.ts  trends.ts  planner.ts
  scriptwriter.ts  designer.ts  voiceover.ts  editor.ts  critic.ts
  community.ts  analyst.ts  publisher.ts
/tools              web, image, tts, transcribe, render, publish, metrics
/brand              bible.md voice.md audience.md pillars.md design.json banned.md
/swipe              proven examples (md + thumbnails)
/playbook           learned.md (updated weekly)
/templates          /graphics (HTML)  /video (Remotion compositions)
/assets             raw footage, renders, audio, images
/reports            competitor, trends, weekly analytics
/db                 sqlite file
```

---

## 8. Data model

```
Brand(id, name, files…)
Competitor(id, handle, platform, type: direct|aspirational)
SwipeItem(id, source, platform, format, hook_type, why_it_worked, metrics, media_path)
Trend(id, title, platform, fit_score, shelf_life, expires_at, angle)
Brief(id, date, platform, pillar, format, goal, idea, emotion, cta, swipe_refs)
Asset(id, brief_id, type: script|image|audio|video|caption, path, version, status)
Review(id, asset_id, reviewer: critic|human, scores, notes, decision, reason)
Post(id, brief_id, platform, scheduled_at, published_at, external_id, url)
Metric(post_id, collected_at, views, avg_watch_pct, hold_3s, saves, shares, comments, follows, clicks)
PlaybookRule(id, rule, evidence, created_at, active)
Job(id, agent, input, output, status, cost_usd, started_at, finished_at)
```

---

## 9. Build roadmap

Build in phases. Each phase is usable on its own. Don't build the video editor before the writing is good.

### Phase 0 — Foundation (week 1)
- Scaffold Next.js app, SQLite, job queue, agent base class (prompt + tools + schema + cost logging).
- API keys in `.env.local` (never committed).
- **Deliverable**: an "Agent Chat" page where you can talk to any agent with brand files loaded.

### Phase 1 — Brain: Strategy + Writing (weeks 2–3)
- Strategist onboarding interview → Brand Bible files.
- Swipe File importer (paste URL/screenshot + notes).
- Planner → weekly calendar of briefs.
- Scriptwriter + Copywriter + **Critic loop**.
- Approval Queue UI.
- **Deliverable**: a week of approved scripts/captions you film/post manually. **Measure: do you like ≥70% of drafts without major edits?** Don't move on until yes.

### Phase 2 — Research (week 4)
- Competitor Analyst (search/fetch + manual import), Trend Scout, weekly reports.
- Feed gaps/trends into the Planner.

### Phase 3 — Visuals (weeks 5–6)
- Design system + 6–10 HTML templates (carousel, quote, cover, thumbnail, story).
- Designer agent fills templates; image-gen for elements; multi-ratio export.

### Phase 4 — Audio & Video (weeks 7–9)
- Voiceover agent (ElevenLabs) with word timestamps.
- Whisper transcription of your uploaded footage; silence/filler removal.
- Remotion templates: talking-head + captions, B-roll montage, text-on-screen, split screen.
- Editor agent produces an edit decision list → render → Critic reviews frame samples.
- Long-video → clips pipeline.

### Phase 5 — Publish & Learn (weeks 10–11)
- Platform API connections + scheduler.
- Metrics collection, Analyst weekly report, playbook updates.
- Community Manager reply drafting.
- **Graduated autonomy**: a content type can auto-publish only after 20 consecutive approvals with no edits. Off by default.

### Phase 6 — Scale (ongoing)
- Multiple brands/clients (multi-tenant brand folders).
- A/B testing hooks/covers.
- Scheduled background runs (local cron, or Managed Agents for cloud runs).

---

## 10. Running costs (rough)

For ~5 short videos + 5 carousels + 10 text posts per week:

| Item | Approx monthly |
|---|---|
| Claude API (Opus 5.5 for writing/critique, prompt caching on brand files) | $30–120 |
| ElevenLabs (Creator/Pro tier) | $22–99 |
| Image generation | $10–40 |
| Transcription (Whisper) | $2–10 |
| Stock footage / music licence | $0–35 |
| Scheduler (if not using direct APIs) | $0–30 |
| AI video B-roll (optional) | $0–100 |
| **Total** | **~$65–430 / month** |

Cost control: cache the brand files in the prompt (big savings because every agent re-reads them), use Haiku 5.5 for bulk classification/tagging, log cost per job in the DB and show it on the dashboard.

---

## 11. Risks, platform rules & compliance

- **Scraping**: Instagram/TikTok/LinkedIn ToS prohibit automated scraping and logged-in browser bots; accounts get banned. Use official APIs, licensed data tools, and manual imports (screenshots/CSV) for competitor research.
- **No engagement automation**: no auto-follow, auto-like, auto-DM or comment bots. Replies are drafted and human-approved.
- **AI disclosure**: Meta, TikTok and YouTube require labelling realistic AI-generated/altered media. The Publisher sets the AI label automatically when AI video/voice/people are used.
- **Music**: only licensed tracks for brand accounts; trending sounds on business accounts are often restricted.
- **Voice/likeness**: clone only voices you have written consent for. No celebrity/creator imitation.
- **Claims**: no fake testimonials, fake scarcity, or unsubstantiated health/finance claims; disclose sponsorships/affiliates.
- **Data**: keep API keys in `.env.local`, gitignored. Don't commit customer data or raw footage to git.

---

## 12. Skills you need as the operator

You don't need to code everything by hand, but you'll get the best result if you understand:

**Creative director skills (most important)**
- Taste: knowing *why* a post works. Build it by studying 10 great posts a day and adding them to the Swipe File.
- Giving precise feedback ("hook is a statement, make it a callout" beats "make it better").
- On-camera delivery: energy, eye contact, short takes. Film in batches.

**Marketing fundamentals**
- Positioning & niche, audience research (voice-of-customer), content pillars, funnel (attract → nurture → convert), reading analytics (retention graphs, saves/shares).

**Technical (enough to run and tweak it)**
- Basic TypeScript/React, running a Node app, `.env` keys, git.
- Prompt writing: editing agent prompts and rubrics is how you tune the system.
- Basics of FFmpeg/Remotion and HTML/CSS templates (for changing looks).

**Craft knowledge the agents encode (and you should recognise)**
- Hook writing, short-form script structure, retention editing, caption styling, carousel design, thumbnail design, sound design, copywriting (clarity, specificity, CTA), platform-specific norms (IG, TikTok, YouTube Shorts, LinkedIn, X, Threads, Pinterest).

---

## 13. Decisions to make before building

1. **Brand(s)**: one brand (yours) or an agency setup for multiple clients?
2. **Platforms first**: pick 2 to start (recommended: Instagram Reels + TikTok, or LinkedIn + YouTube Shorts for B2B). Repurpose to the rest later.
3. **Face on camera**: you, a team member, or faceless (faceless works for some niches but is harder to make non-generic)?
4. **Voice**: your real recorded voice (best), your cloned voice, or a stock AI voice?
5. **Budget** per month for APIs/tools.
6. **Autonomy**: approve everything (recommended to start) vs. graduated auto-publish.

Once these are answered, Phase 0 can start: scaffold the app and the agent framework in this repo.
