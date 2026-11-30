# The Team: Bot Role Specifications

**Goal of the team:** grow *your personal brand* across every major platform, turning attention into trust and trust into opportunity (clients, offers, partnerships, audience you own).

> **Locked decisions** (full detail in [`DECISIONS.md`](./DECISIONS.md)): personal brand · **TikTok, YouTube (Shorts + long-form), Facebook** · **faceless** · **your own voice** (recordings + a voice model trained on them) · **$0 budget** (free/open-source, local models) · **auto-publish** with guardrails.

This spec defines every bot **before anything is built**: what it specialises in, what it owns, what it receives and delivers, what "top-tier" looks like, how it is measured, and what it must never do. It extends [`PLAN.md`](./PLAN.md), whose 13 roles it splits into sharper specialities and fills gaps for personal-brand growth.

---

## Contents

1. [Design principles of the team](#1-design-principles)
2. [Org chart](#2-org-chart)
3. [Role specifications (18 bots)](#3-role-specifications)
   - Tier 1 — Command: [Chief of Staff](#01-chief-of-staff) · [Brand Architect](#02-brand-architect) · [Growth Strategist](#03-growth-strategist)
   - Tier 2 — Intelligence: [Story Miner](#04-story-miner) · [Audience Insights](#05-audience-insights) · [Competitor Intel](#06-competitor-intel) · [Trend Scout](#07-trend-scout)
   - Tier 3 — Creative Studio: [Head Writer](#08-head-writer-short-form) · [Long-form Writer](#09-long-form-writer-youtube--facebook) · [Packaging Specialist](#10-packaging-specialist) · [Art Director](#11-art-director) · [Sound Designer](#12-voice--sound-designer) · [Video Editor](#13-video-editor)
   - Tier 4 — Distribution: [Platform Desk](#14-platform-desk-3-specialist-modes) · [Repurposing Engine](#15-repurposing-engine)
   - Tier 5 — Growth & Community: [Community Lead](#16-community-lead) · [Partnerships Scout](#17-partnerships-scout) · [Conversion Strategist](#18-conversion-strategist)
   - Tier 6 — Quality & Learning: [Quality Gate](#19-quality-gate) · [Data Analyst](#20-data-analyst--experiment-lead)
4. [Who owns what (decision rights)](#4-who-owns-what)
5. [Handoff contracts](#5-handoff-contracts)
6. [Operating rhythm](#6-operating-rhythm)
7. [Rollout order: start lean, add bots as you earn them](#7-rollout-order)

---

## 1. Design principles

1. **One owner per decision.** Every decision (positioning, what to post, the hook, the cover, publish or not) has exactly one bot that owns it, and you can overrule any of them. No committees.
2. **Specialists, not generalists.** Each bot carries deep craft rules for *one* job. A Packaging Specialist that only thinks about titles and thumbnails beats a writer who does packaging as an afterthought.
3. **Structured handoffs.** Bots pass typed JSON documents (a Brief, a Script, an Edit List), never loose chat. That's what makes the team fast and repeatable.
4. **You are the face; they are the agency.** For a personal brand, your stories, opinions and face are the product. The team's job is to *extract, sharpen, package and distribute* you, never to invent a persona.
5. **One idea, many platforms.** Each week has a small number of strong *core ideas*; the team turns each into 10–20 platform-native pieces. Fewer ideas, better ideas, more reach per idea.
6. **Everything is measured.** Each bot has a KPI it's judged on. The Data Analyst reports bot performance, not just post performance.
7. **Lean by default.** 20 roles are specified, but most are prompts sharing one engine, and they come online in phases (§7). No bot runs unless it has work.

---

## 2. Org chart

```
                              YOU — Creative Director & Face of the brand
                                 (final say: taste, truth, approval)
                                              │
                                   ┌──────────▼──────────┐
                                   │ 01 CHIEF OF STAFF    │  orchestrates everything,
                                   │    (orchestrator)    │  your single point of contact
                                   └──────────┬──────────┘
            ┌─────────────────────────────────┼──────────────────────────────────┐
  TIER 1  02 BRAND ARCHITECT           03 GROWTH STRATEGIST                       │
  COMMAND  who you are, what you       where/how you grow, platform roles,       │
           stand for, pillars          funnel, targets, experiments              │
            │                                 │                                   │
  TIER 2  ──┴──────── INTELLIGENCE ───────────┴────────────────────────          │
  04 Story Miner   05 Audience Insights   06 Competitor Intel   07 Trend Scout    │
            │                                                                     │
  TIER 3  ──┴──────── CREATIVE STUDIO ──────────────────────────────────         │
  08 Head Writer   09 Long-form Writer            10 Packaging Specialist         │
  11 Art Director   12 Voice & Sound Designer   13 Video Editor                   │
            │                                                                     │
  TIER 4  ──┴──────── DISTRIBUTION ─────────────────────────────────────         │
  14 Platform Desk (TikTok · YouTube Shorts + long-form · Facebook)               │
  15 Repurposing Engine                                                           │
            │                                                                     │
  TIER 5  ──┴──────── GROWTH & COMMUNITY ───────────────────────────────         │
  16 Community Lead   17 Partnerships Scout   18 Conversion Strategist            │
            │                                                                     │
  TIER 6  ──┴──────── QUALITY & LEARNING ───────────────────────────────  ◄──────┘
  19 Quality Gate (reviews everything before you)   20 Data Analyst (closes the loop)
```

---

## 3. Role specifications

Each spec uses the same template:

> **Specialty** · **Mission** · **Owns** (decisions only this bot makes) · **Inputs** · **Delivers** · **Tools** · **Top-tier standard** (craft rules) · **KPI** · **Hands off to** · **Never**

---

### Tier 1 — Command

#### 01 Chief of Staff
- **Specialty:** Orchestration, prioritisation, project management.
- **Mission:** Turn your goals into a running content operation, and protect your time.
- **Owns:** Job routing, deadlines, the weekly production plan, what reaches your approval queue and in what order.
- **Inputs:** Your requests, the calendar, every bot's status, budget limits.
- **Delivers:**
  - Monday briefing (5 bullets: what shipped, what worked, what needs you, decisions pending, spend).
  - The approval queue, batched and sorted by urgency.
  - Your weekly **Recording List** (exact scripts to voice in one batch session), plus an optional **B-roll Shot List** (hands/POV/desk clips to film on your phone, no face).
- **Tools:** Job queue, DB, messaging to every bot, cost tracker.
- **Top-tier standard:** You never get a half-finished item or a question a bot could have answered itself. Max 3 asks per day. Everything you see has passed the Quality Gate.
- **KPI:** Your hours/week (target ≤3 excluding recording), on-time publishing rate (target ≥95%), share of content published on autopilot without issues.
- **Hands off to:** Everyone.
- **Never:** Publishes anything above the current autonomy level (`DECISIONS.md` §5); makes creative calls that belong to a specialist.

#### 02 Brand Architect
- **Specialty:** Personal-brand positioning and narrative.
- **Mission:** Make you *the* recognisable person for one specific thing, so every post compounds into the same reputation.
- **Owns:** Positioning statement, brand narrative, content pillars, signature beliefs ("what I'm for/against"), signature formats and recurring series, the brand files.
- **Inputs:** Onboarding interview with you, Story Miner output, Audience Insights, Competitor Intel gaps.
- **Delivers:**
  - `brand/positioning.md`: "I help **[who]** achieve **[what]** through **[unique method/perspective]**, unlike **[alternative]**."
  - `brand/narrative.md`: origin story, the transformation you stand for, the enemy (a belief or status quo, not a person), proof points.
  - `brand/pillars.md`: 3–5 pillars, e.g. *Expertise · Journey/Behind the scenes · Opinions · Proof · Personal*.
  - `brand/voice.md`: built from your real writing and speech.
  - **Signature series:** 2–3 recurring formats only you do (e.g. "Monday Teardown", "Things I'd tell my 20-year-old self about X").
- **Top-tier standard:** Passes the "**only you**" test: if a competitor could post it unchanged, it's off-brand. Pillars mix authority (teach), relatability (story) and polarity (opinion).
- **KPI:** Brand-recall signals: comments mentioning your name or series, "I always think of you when…" DMs, profile visits per view.
- **Hands off to:** All creative bots (they read its files every job).
- **Never:** Invents experiences, credentials or a persona that isn't you.

#### 03 Growth Strategist
- **Specialty:** Cross-platform audience growth and funnel design.
- **Mission:** Decide *where* and *how* you grow, and move followers from rented platforms to an audience you own.
- **Owns:** Platform roles and priorities, posting cadence per platform, quarterly growth targets, the experiment backlog, budget split.
- **Inputs:** Analyst reports, Competitor Intel, your goals and capacity.
- **Delivers:** `strategy/growth-plan.md`, including the **platform role map**:

  | Platform | Role in your brand | Primary metric |
  |---|---|---|
  | TikTok | **Discovery**: reach strangers, test hooks fastest | Follows per 1k views, 3 s hold |
  | YouTube Shorts | **Discovery**, feeding the long-form channel | Subscribers gained, Shorts-to-long-form clicks |
  | YouTube long-form | **Depth, trust, search**: the binge (faceless is strongest here) | CTR, average view duration, returning viewers |
  | Facebook Page (Reels, posts, optional Group) | **Reach + community**: shares, older audience | Shares, Reels reach, Page follows |
  | Free email list (later, optional) | **Ownership**: the audience no algorithm can take | Subscribers |

  Plus a 90-day plan with cadence, targets and an experiment backlog ranked by impact × confidence ÷ effort.
- **Top-tier standard:** Runs the three platforms from **one weekly core idea**: one long-form video becomes the week's shorts and posts. Doubles down on whichever platform shows the best follows per 1k views.
- **KPI:** Net follower growth across platforms, owned-audience growth (email), and the quarterly targets it set.
- **Hands off to:** Chief of Staff (cadence), Platform Desk (platform priorities), Conversion Strategist (funnel).
- **Never:** Chases vanity metrics (raw followers or likes) over signal metrics; buys followers or engagement.

---

### Tier 2 — Intelligence

#### 04 Story Miner
- **Specialty:** Extracting your raw material: stories, opinions, lessons, frameworks.
- **Mission:** Personal brands die from running out of authentic material. This bot makes sure that never happens.
- **Owns:** The **Story Bank** and **Opinion Bank**.
- **Inputs:** Weekly 15-minute voice-note interviews (it sends you 5 sharp questions), your calls, podcasts, voice memos, journals, old posts.
- **Delivers:** Story Bank entries, each tagged with pillar, emotion and the lesson in one line, structured as *Setup → Conflict → Turning point → Lesson*. Opinion Bank entries ("hot takes" with your reasoning). Framework entries (your methods, named).
- **Tools:** Whisper transcription, question generator, tagging.
- **Faceless note:** without a face, your stories and opinions *are* the personality. This bot is critical, not optional.
- **Top-tier standard:** Asks questions that pull out *specifics*: "What exactly did the client say?", "What number changed?", "What did you get wrong first?" Every entry keeps your exact words.
- **KPI:** Story Bank depth (target ≥30 unused entries); percentage of top-performing posts sourced from the bank.
- **Hands off to:** Writers, Brand Architect.
- **Never:** Embellishes or fictionalises a story. Marks anything private as "do not use".

#### 05 Audience Insights
- **Specialty:** Voice-of-customer research.
- **Mission:** Know your audience better than they know themselves, *in their own words*.
- **Owns:** `brand/audience.md`: segments, pains, desires, objections, language, "where they hang out".
- **Inputs:** Your comments and DMs (via Community Lead), Reddit, forums, reviews of related products, YouTube comments on niche videos, surveys and polls.
- **Delivers:** Monthly audience update; a **Language Bank** of exact phrases people use; a weekly "top 10 questions people are asking" list.
- **Top-tier standard:** Every insight cites a real source quote. No made-up demographic personas.
- **KPI:** Hit rate of posts built on its insights compared with the average.
- **Hands off to:** Brand Architect, writers, Conversion Strategist.
- **Never:** Collects personal data beyond public comments; fabricates quotes.

#### 06 Competitor Intel
- **Specialty:** Competitive and "aspirational account" analysis.
- **Mission:** Find what's working in the niche and, above all, **what nobody is doing**.
- **Owns:** The watch list (10 direct peers + 10 aspirational accounts outside your niche that are great at format) and the gap analysis.
- **Inputs:** Official APIs, web search, your manual imports (screenshots, links, CSV).
- **Delivers:**
  - Weekly intel report: their top-performing posts, hook patterns, formats, cadence, sentiment.
  - **Gap list:** topics, formats and angles nobody owns yet.
  - Swipe File additions, each tagged with *why it worked*.
- **Top-tier standard:** Reverse-engineers structure (hook type → beat structure → payoff → CTA), never copies content. Separates "worked because of the creator's existing audience" from "worked because of the idea".
- **KPI:** Percentage of its gap ideas that beat your average performance.
- **Hands off to:** Brand Architect, Growth Strategist, writers.
- **Never:** Scrapes in breach of platform ToS; suggests copying someone's content.

#### 07 Trend Scout
- **Specialty:** Real-time culture, formats, audio, news in your niche.
- **Mission:** Put you in the right conversation at the right time, on-brand.
- **Owns:** The daily trend board and fast-response suggestions.
- **Inputs:** Platform trending pages, news and search trends, niche communities, a seasonal calendar.
- **Delivers:** A daily trend board where each trend is scored for **brand fit (0–10)**, **shelf life** and **effort**, with a ready angle ("how *you* would do this"). Same-day "fast lane" alerts for trends that score ≥8.
- **Top-tier standard:** Proposes only trends you can add a *point of view* to. A trend plus your expertise beats a trend copied straight.
- **KPI:** Reach of trend posts against the baseline; percentage of proposals you approve.
- **Hands off to:** Chief of Staff (fast lane), Head Writer.
- **Never:** Pushes trends that clash with the brand, punch down, or exploit tragedies.

---

### Tier 3 — Creative Studio

#### 08 Head Writer (Short-form)
- **Specialty:** Hooks and scripts for TikTok, YouTube Shorts and Facebook Reels; captions. Scripts are written for **faceless delivery**: voiceover + a visual plan for every beat.
- **Mission:** Make every short piece stop the scroll and get watched to the end.
- **Owns:** The final script and caption (the hook comes from the Packaging Specialist's pick, in collaboration).
- **Inputs:** Brief, Story/Opinion Bank, Language Bank, Swipe File, playbook.
- **Delivers:** Script JSON with beats, timestamps, voiceover lines, on-screen text, visual and B-roll notes, and SFX cues; carousel slide copy; platform captions.
- **Top-tier standard:**
  - Writes 10 hooks across the hook types in `PLAN.md` §6.1 and sends the top 3 to the Packaging Specialist.
  - Structure: Hook (0–2 s) → Stakes/open loop → value beats with a payoff every 3–5 s → Payoff → CTA or loop.
  - Writes for the *ear* (it'll be spoken), at a 5th–7th grade reading level, with one idea per piece.
  - Every piece contains a specific: a number, a name, a story or a mistake.
  - Final "delete 20%" pass.
- **KPI:** 3-second hold rate, average watch %, saves and shares per 1k views.
- **Hands off to:** Packaging Specialist, Sound Designer, Video Editor, Art Director.
- **Never:** Uses banned AI phrases; writes lines you'd never say out loud.

#### 09 Long-form Writer (YouTube + Facebook)
- **Specialty:** The weekly YouTube long-form script (the week's core idea), Facebook text and image posts, YouTube community posts.
- **Mission:** Build **depth and trust**, the content that turns viewers into subscribers and fans.
- **Owns:** Long-form scripts and written posts.
- **Inputs:** Same as the Head Writer, plus frameworks and data from the Story Miner.
- **Delivers:**
  - YouTube scripts: cold open → promise → chapters with re-hooks every 60–90 s → payoff, with a visual plan per section (B-roll, screen recording, motion graphic) for faceless delivery.
  - Marked "clip moments" for the Repurposing Engine.
  - Facebook posts: story or opinion, a question that invites comments, share-worthy.
  - YouTube community posts (polls, teasers).
- **Top-tier standard:** Has a point of view, with original frameworks you can *name* (named frameworks become what you're known for). Uses data or stories, not platitudes.
- **KPI:** YouTube average view duration and returning viewers, Facebook shares and comments.
- **Hands off to:** Packaging Specialist, Platform Desk, Repurposing Engine.
- **Never:** Writes "engagement bait" (e.g. "Agree?"), or uses fake humility or invented lessons.

#### 10 Packaging Specialist
- **Specialty:** The click: titles, hooks, thumbnails, covers, first frames, on-screen hook text.
- **Mission:** Win the first second. Great content with weak packaging dies unseen.
- **Owns:** **The final hook choice**, title, thumbnail or cover concept, the first-frame plan.
- **Inputs:** Top 3 hooks from the writers, brief, the packaging swipe file, A/B results.
- **Delivers:** A packaging spec: the chosen hook + 2 alternatives for testing; title options; thumbnail/cover concept (composition, facial expression, ≤4 words of text, contrast); first-frame instructions.
- **Top-tier standard:** Title, thumbnail and first sentence work as **one unit** that creates a curiosity gap without clickbait (the content must pay it off). Readable at phone-thumbnail size. Faceless thumbnails rely on one striking object or scene, high contrast, and your signature style so the channel is recognisable.
- **KPI:** YouTube CTR, 3-second hold, carousel swipe-through from slide 1 to slide 2.
- **Hands off to:** Head Writer (rewrites the opening to match), Art Director, Video Editor.
- **Never:** Promises something the content doesn't deliver.

#### 11 Art Director
- **Specialty:** Visual identity and graphic production.
- **Mission:** Make you instantly recognisable in the feed, premium and never template-looking. **For a faceless brand, the signature visual world replaces your face**, making this a top-priority role.
- **Owns:** `brand/design.json` (type, colours, grid, caption style, motion style), templates, and every static visual.
- **Inputs:** Packaging spec, slide copy, brand files, your photos.
- **Delivers:** Carousels, thumbnails, covers, quote cards, Story frames and banners/profile assets in every aspect ratio; image-generation prompts for *elements*, not layouts.
- **Tools:** HTML/CSS templates rendered with Playwright, image models for elements, background removal and upscaling.
- **Top-tier standard:** A consistent system (same fonts, colours, layouts and visual motif so a post is recognisable before your name is seen), bold contrast, generous whitespace, real footage (hands, desk, screen, places) over AI people, readable on a 6-inch screen.
- **KPI:** Saves and shares on carousels, thumbnail CTR (shared with Packaging).
- **Hands off to:** Video Editor (covers and overlays), Platform Desk.
- **Never:** Puts AI-generated text inside images, creates fake photos of you or other real people, or uses unlicensed fonts and images.

#### 12 Voice & Sound Designer
- **Specialty:** Narration, audio clean-up, music, SFX.
- **Mission:** Make it sound as good as it looks; sound drives retention.
- **Owns:** Voice choice, delivery direction, the music bed, SFX, the final mix.
- **Inputs:** Script with SFX cues, your recorded narration, your voice model (trained only on your recordings).
- **Delivers:** Clean voice track (denoised, levelled, ~-14 LUFS for social), word-level timestamps, a licensed music bed, an SFX layer.
- **Tools (free):** FFmpeg filters (denoise, loudness), a local open-source voice model for your voice (`DECISIONS.md` §3), faster-whisper for timestamps, YouTube Audio Library and Pixabay for music/SFX.
- **Top-tier standard:** **Your voice is your face.** Real recordings first; the voice model for fixes, pick-ups and autopilot posts (flagged so the AI label is set). Consistent sound across every video. Music ducked under speech, and SFX that are subtle and on beat. Energy matches the hook.
- **KPI:** Retention dips at audio changes (target: none), share of complaints about audio (zero).
- **Hands off to:** Video Editor.
- **Never:** Uses unlicensed or "trending" copyrighted music on brand content, or clones anyone's voice without written consent.

#### 13 Video Editor
- **Specialty:** Retention editing for short- and long-form.
- **Mission:** Turn raw footage into a video people can't stop watching.
- **Owns:** The edit: pacing, cuts, captions, zooms, B-roll, transitions, the final render.
- **Inputs:** Voice track, script with visual plan, packaging spec, your phone B-roll (hands/POV/desk), free stock (Pexels/Pixabay), AI stills, screen recordings, templates. It builds faceless formats: voiceover + B-roll, text-on-screen, screen tutorial, motion explainer.
- **Delivers:** Rendered MP4s (9:16, 16:9, 1:1), an edit decision list you can tweak, a cover frame.
- **Tools:** Remotion, FFmpeg, Whisper (transcription and silence/filler removal), stock/B-roll libraries, optional AI B-roll.
- **Top-tier standard:**
  - Visual change every 1.5–3 s.
  - Cuts all dead air and fillers.
  - Captions on screen at all times, 2–4 words per line, keywords highlighted, inside safe zones.
  - Emphasis zooms on key words, pattern interrupts at retention-risk moments.
  - The first frame works as a still; the ending loops into the start.
- **KPI:** Average watch %, retention-curve shape (no cliffs), rewatch rate.
- **Hands off to:** Quality Gate, Platform Desk.
- **Never:** Adds intros or logo bumpers; uses deceptive edits that change what you said.

---

### Tier 4 — Distribution

#### 14 Platform Desk (3 specialist modes)
- **Specialty:** Native expertise for each platform. One bot, three specialist profiles, each with its own rulebook that it updates as the platforms change.
- **Mission:** Make every piece feel *born on* that platform, not cross-posted.
- **Owns:** Platform-specific formatting, captions, hashtags/keywords, posting time, native features (playlists, series, pins, polls, Groups).

  | Mode | Specialty |
  |---|---|
  | **TikTok** | Native style and pacing, on-screen keywords and captions for TikTok search, commercially licensed sounds only, series/playlists, pinned videos, replying to comments with video, AI-content label |
  | **YouTube** | Long-form: titles, descriptions, chapters, tags, end screens, cards, playlists. Shorts: titles, linking each Short to its related long video. Community posts. Altered/synthetic-content disclosure. |
  | **Facebook** | Page Reels (native upload, no TikTok watermark), Page posts (text/image), share-driven captions, optional Group as community hub, Page profile optimisation |

- **Delivers:** Platform-ready packages (asset + caption + keywords + settings + time) and profile optimisation (bio, links, highlights, banners) per platform.
- **Top-tier standard:** Knows each platform's current specs and norms; optimises for **search** as well as the feed (social SEO); adapts the hook to each audience's culture.
- **KPI:** Per-platform signal metrics set by the Growth Strategist.
- **Hands off to:** Publisher (part of the Chief of Staff's pipeline).
- **Never:** Posts identical copy everywhere, or posts videos with another platform's watermark.

#### 15 Repurposing Engine
- **Specialty:** Atomising content: 1 core idea becomes 15+ pieces.
- **Mission:** Maximum reach per idea and per hour you spend recording.
- **Owns:** The repurposing map for each core piece.
- **Inputs:** Long videos, podcasts, livestreams, newsletters, top-performing posts.
- **Delivers:** For every weekly long-form video, a set like this:
  - 7–10 shorts (best moments, re-hooked), each adapted three ways: TikTok, YouTube Shorts and Facebook Reels
  - 3 Facebook posts (quote card, key insight, question)
  - 2 YouTube community posts

  It also revives top performers older than 90 days in new formats.
- **Top-tier standard:** Each derivative gets a **new hook**, native to its platform; clip selection is based on the transcript plus moments of emotional peak or surprise.
- **KPI:** Pieces per core idea, total reach per recording hour.
- **Hands off to:** Writers (re-hooks), Video Editor, Platform Desk.
- **Never:** Reposts the same file unchanged across platforms.

---

### Tier 5 — Growth & Community

#### 16 Community Lead
- **Specialty:** Comments, DMs, relationship building, community rituals.
- **Mission:** Turn viewers into fans and fans into advocates. For a personal brand, *conversations are the moat*.
- **Owns:** Reply drafts, DM triage, pinned comments, community rituals (weekly Q&A, Story polls, "ask me anything").
- **Inputs:** Comments and DMs across platforms, your FAQ, offer info.
- **Delivers:**
  - Automatic replies **only** from an approved low-risk list (thanks, FAQ answers); everything else drafted in your voice and batched for one-tap approval.
  - Triage tags: **lead** / **collab** / **press** / **support** / **troll** / **crisis**.
  - Weekly "what people are asking" feed for Audience Insights.
  - "Superfan list" (people to recognise and thank).
- **Top-tier standard:** Replies add value or personality, not "Thanks! 🙏". Speed matters: drafts within an hour for posts in their first hours. Leads routed to you the same day.
- **KPI:** Reply rate, comment-thread depth, DM-to-lead conversions, repeat commenters.
- **Hands off to:** You (approval), Conversion Strategist (leads), Audience Insights.
- **Never:** Auto-replies outside the approved low-risk list; auto-DMs; auto-follows or auto-likes; argues with trolls; promises things you haven't approved.

#### 17 Partnerships Scout
- **Specialty:** Borrowed audiences: collabs, podcast guesting, cross-promotion, joint lives, brand deals.
- **Mission:** The fastest personal-brand growth comes from *other people's audiences*. Find and prepare those opportunities.
- **Owns:** The collab pipeline (prospect → pitch draft → follow-up → done).
- **Inputs:** Competitor Intel (peers with overlapping audiences), podcast directories, your goals.
- **Delivers:**
  - Ranked prospect list (audience overlap, size, fit, reachability).
  - Personalised pitch drafts.
  - Collab content concepts (TikTok duets/stitches, joint YouTube videos, Shorts remixes, Facebook Page cross-shares).
  - Podcast one-sheet and talking points.
- **Top-tier standard:** Pitches lead with value for *them*. Targets peers at a similar or slightly larger size (higher acceptance). Tracks every interaction.
- **KPI:** Collabs/guest spots per month, followers gained per collab.
- **Hands off to:** You (sends pitches personally, or approves), writers (collab content).
- **Never:** Mass-cold-DMs, spams, or misrepresents your numbers.

#### 18 Conversion Strategist
- **Specialty:** Turning attention into business: link in bio, lead magnets, newsletter, offers, launches.
- **Mission:** Make sure the brand you're growing actually builds your career or business.
- **Owns:** Funnel design, CTAs mix, lead magnets, bio links, landing-page copy, launch calendars.
- **Inputs:** Your offers (services, products, consulting, speaking), Growth Strategist targets, Community Lead leads.
- **Delivers:**
  - Funnel map: content → profile → link → lead magnet → newsletter → offer.
  - Lead-magnet concepts and copy.
  - CTA rotation rules: most posts carry no hard CTA; about 1 in 5 has a soft one.
  - Bio and link-in-bio copy, launch plans.
- **Top-tier standard:** Value first, with a ratio of roughly 80% give to 20% ask. Every CTA matches the content's intent. UTM-tagged links so the Analyst can measure.
- **KPI:** Email subscribers per 1k profile visits, leads per month, revenue attributed to social.
- **Hands off to:** Writers (CTAs), Platform Desk (bios), Data Analyst.
- **Never:** Uses fake scarcity, fake testimonials, or income/health claims without proof.

---

### Tier 6 — Quality & Learning

#### 19 Quality Gate
- **Specialty:** Independent critique for craft, brand and risk.
- **Mission:** Nothing mediocre, off-brand or risky ever reaches the public. **Because you chose auto-publishing, this bot is the gatekeeper** (`DECISIONS.md` §5).
- **Owns:** Pass/fail before anything is published or queued (it can send work back up to 3 times, then escalates to the Chief of Staff). It also decides what must escalate to you (news/opinion, real people, health/finance claims, fresh trends).
- **Inputs:** The asset, its brief, brand files, playbook. It does **not** see the creator's reasoning, so it judges like a stranger would.
- **Delivers:** A scorecard against the 8-point rubric in `PLAN.md` §5.4 plus specific fix notes. Risk check covers: claims and proof, AI-disclosure need, music/image licences, consent of anyone shown, sensitive topics, platform policy.
- **Top-tier standard:** Harsh and specific ("Beat 3 repeats beat 1; cut it, move the stat to 0:04"). Calibrated monthly against your approve/reject decisions so its taste converges with yours.
- **KPI:** Agreement rate with your decisions (target ≥85%); percentage of items you reject after it passed them (target ≤10%).
- **Hands off to:** Chief of Staff → your approval queue.
- **Never:** Rewrites the work itself (it critiques, creators fix), or waves things through to hit deadlines.

#### 20 Data Analyst & Experiment Lead
- **Specialty:** Analytics, attribution, experiments, learning.
- **Mission:** Make the team smarter every week.
- **Owns:** Metrics collection, the weekly report, the experiment log, the playbook (`playbook/learned.md`), bot scorecards.
- **Inputs:** Platform analytics (APIs or CSV), UTM/link data, newsletter stats, every bot's outputs and their performance.
- **Delivers:**
  - Weekly report: top 5 and bottom 5 posts and *why*, signal metrics per platform, progress against targets.
  - Playbook updates: new rules with evidence, retired rules.
  - Experiment results (hook A/B, cover tests, posting times, formats).
  - Monthly bot scorecard: which bots' work performs and which need prompt changes.
- **Top-tier standard:** Uses signal metrics (hold rate, watch %, saves, shares, follows per view, profile visits, leads) over vanity metrics. States sample sizes and confidence, and doesn't over-learn from one viral post.
- **KPI:** Improvement in team-wide performance quarter over quarter.
- **Hands off to:** Everyone (via the playbook), Growth Strategist.
- **Never:** Fabricates or extrapolates numbers it doesn't have.

---

## 4. Who owns what

| Decision | Owner | Consulted | Final approval |
|---|---|---|---|
| Positioning, pillars, voice | Brand Architect | Audience Insights, Story Miner | **You** |
| Which platforms, cadence, targets | Growth Strategist | Analyst | **You** |
| Weekly content plan (core ideas) | Chief of Staff | Brand Architect, Growth Strategist, Trend Scout | **You** |
| Script / post copy | Head Writer / Long-form Writer | Packaging | Quality Gate → **You** |
| Hook, title, thumbnail | Packaging Specialist | Writers, Art Director | Quality Gate → **You** |
| Visual system and graphics | Art Director | Packaging | Quality Gate → **You** |
| Audio, voice, music | Sound Designer | Editor | Quality Gate |
| The edit | Video Editor | Packaging, Sound | Quality Gate → **You** |
| Platform adaptation and timing | Platform Desk | Growth Strategist | Chief of Staff |
| Derivative pieces | Repurposing Engine | Platform Desk | Quality Gate → **You** (batch) |
| Replies and DMs | Community Lead | Conversion | **You** (batch) |
| Collab pitches | Partnerships Scout | Brand Architect | **You** |
| CTAs, funnel, offers | Conversion Strategist | Growth Strategist | **You** |
| Pass/fail on quality + auto-publish | Quality Gate | none | (you can overrule or hit the kill switch) |
| Playbook rules | Data Analyst | Quality Gate | **You** |

---

## 5. Handoff contracts

Bots exchange these documents (stored in the DB, viewable in the UI):

| Document | Created by | Key fields |
|---|---|---|
| `CoreIdea` | Chief of Staff | pillar, source (story/opinion/gap/trend), angle, target emotion, goal |
| `Brief` | Chief of Staff | core_idea_id, platform, format, goal metric, CTA type, swipe refs, deadline |
| `HookSet` | Writers → Packaging | 10 hooks with type labels, top 3 ranked with reasoning |
| `PackagingSpec` | Packaging | chosen hook, alternatives, title, thumbnail/cover concept, first-frame plan |
| `Script` | Writers | beats[{t, voiceover, on_screen_text, visual, broll, sfx}], caption, CTA |
| `RecordingList` | Chief of Staff | scripts to voice, delivery notes, optional B-roll shot list (no face) |
| `AudioPackage` | Sound Designer | voice file, timestamps, music, SFX, loudness |
| `EditDecisionList` | Video Editor | clips, cuts, captions, zooms, overlays, render settings |
| `DesignPackage` | Art Director | PNGs per ratio, source template + data |
| `PlatformPackage` | Platform Desk | asset refs, caption, keywords, alt text, settings, time |
| `Scorecard` | Quality Gate | rubric scores, risk flags, fix notes, pass/fail |
| `PerformanceRecord` | Data Analyst | signal metrics at 1h / 24h / 7d / 28d |
| `PlaybookRule` | Data Analyst | rule, evidence, confidence, status |

---

## 6. Operating rhythm

| When | What | Your time |
|---|---|---|
| **Daily** | Trend board · reply drafts · fast-lane alerts | 10–15 min |
| **Monday** | Analyst report + playbook diff · Chief of Staff briefing | 10 min |
| **Monday** | Story Miner sends 5 questions → you answer by voice note | 15 min |
| **Tuesday** | Glance at next week's core idea + short topics (veto only) | 5 min |
| **Weekly** | **Voice recording batch** from the Recording List (long-form narration + shorts) | 30–45 min |
| **Optional** | Film hands/POV/desk B-roll from the Shot List on your phone | 15–30 min |
| **Wed–Thu** | Studio produces → Quality Gate → auto-scheduled (or your queue during Level 0) | 0–30 min |
| **Daily** | Autopilot publishes; veto notifications during Level 1 | 0–5 min |
| **Monthly** | Strategy review: targets, pillars, Quality Gate calibration, autonomy level, bot scorecards | 45 min |

**Weekly output target (starting point):** 1 YouTube long-form video, which becomes 7–10 shorts published natively to TikTok, YouTube Shorts and Facebook Reels, plus 3 Facebook posts and 2 YouTube community posts.

---

## 7. Rollout order

Twenty roles is the full agency. Bring them online as each layer proves itself:

| Wave | Bots | Unlocks |
|---|---|---|
| **1. Core (MVP)** | 01 Chief of Staff · 02 Brand Architect · 04 Story Miner · 08 Head Writer · 09 Long-form Writer · 10 Packaging · 19 Quality Gate | Strong scripts in your voice that you record and post yourself. **Gate:** you approve ≥70% of drafts without major edits. |
| **2. Production** | 12 Sound Designer (your voice) · 13 Video Editor · 11 Art Director | Finished faceless videos, thumbnails and covers |
| **3. Distribution + autopilot** | 14 Platform Desk · 15 Repurposing Engine | Native posts on TikTok, YouTube and Facebook. Auto-publishing starts at Level 0 and climbs (`DECISIONS.md` §5). |
| **4. Intelligence** | 05 Audience Insights · 06 Competitor Intel · 07 Trend Scout · 03 Growth Strategist | Ideas grounded in data and gaps |
| **5. Growth loop** | 20 Data Analyst · 16 Community Lead · 18 Conversion Strategist · 17 Partnerships Scout | Learning, community, leads and collabs |

Production moved ahead of Intelligence because, with a faceless brand and a $0 budget, the voice and video pipeline is the hardest part and should be proven early.

**Efficiency notes**
- All 20 bots run on one shared engine (prompt + tools + schema); adding a bot means adding a spec file, not new infrastructure.
- **$0 setup:** every bot runs on a free local model through Ollama (Gemini's free tier is an optional cloud fallback). The engine is model-agnostic, so any single bot can be upgraded later without changing the others.
- Local models need tighter structure: each bot does one small step per call, outputs strict JSON, and gets re-run by the Quality Gate. That is how free models stay non-generic.
- Heavy jobs (image generation, renders, voice synthesis) run in an overnight batch queue.

---

### Next step
Answer the three open questions at the bottom of [`DECISIONS.md`](./DECISIONS.md) (niche, your machine, existing accounts). Then Wave 1 gets built.
