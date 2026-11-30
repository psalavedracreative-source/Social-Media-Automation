# The Team: Bot Role Specifications

**Goal of the team:** grow *your personal brand* across every major platform, turning attention into trust and trust into opportunity (clients, offers, partnerships, audience you own).

This spec defines every bot **before anything is built**: what it specialises in, what it owns, what it receives and delivers, what "top-tier" looks like, how it is measured, and what it must never do. It extends [`PLAN.md`](./PLAN.md), whose 13 roles it splits into sharper specialities and fills gaps for personal-brand growth.

---

## Contents

1. [Design principles of the team](#1-design-principles)
2. [Org chart](#2-org-chart)
3. [Role specifications (18 bots)](#3-role-specifications)
   - Tier 1 — Command: [Chief of Staff](#01-chief-of-staff) · [Brand Architect](#02-brand-architect) · [Growth Strategist](#03-growth-strategist)
   - Tier 2 — Intelligence: [Story Miner](#04-story-miner) · [Audience Insights](#05-audience-insights) · [Competitor Intel](#06-competitor-intel) · [Trend Scout](#07-trend-scout)
   - Tier 3 — Creative Studio: [Head Writer](#08-head-writer-short-form) · [Thought-Leadership Writer](#09-thought-leadership-writer-long-form) · [Packaging Specialist](#10-packaging-specialist) · [Art Director](#11-art-director) · [Sound Designer](#12-voice--sound-designer) · [Video Editor](#13-video-editor)
   - Tier 4 — Distribution: [Platform Desk](#14-platform-desk-6-specialist-modes) · [Repurposing Engine](#15-repurposing-engine)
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
  08 Head Writer   09 Thought-Leadership Writer   10 Packaging Specialist         │
  11 Art Director   12 Voice & Sound Designer   13 Video Editor                   │
            │                                                                     │
  TIER 4  ──┴──────── DISTRIBUTION ─────────────────────────────────────         │
  14 Platform Desk (IG · TikTok · YouTube · LinkedIn · X/Threads · FB/Pinterest)  │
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
  - Your **filming list** (exact scripts and shots to record in your next batch session).
- **Tools:** Job queue, DB, messaging to every bot, cost tracker.
- **Top-tier standard:** You never get a half-finished item or a question a bot could have answered itself. Max 3 asks per day. Everything you see has passed the Quality Gate.
- **KPI:** Your hours/week (target ≤3 excluding filming), on-time publishing rate (target ≥95%), cost per published piece.
- **Hands off to:** Everyone.
- **Never:** Publishes anything without approval; makes creative calls that belong to a specialist.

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
  | TikTok, IG Reels, YouTube Shorts | **Discovery**: reach strangers | Non-follower reach, follows per 1k views |
  | Instagram (feed, carousels, Stories, DMs) | **Relationship**: turn viewers into fans | Saves, shares, Story replies, DMs |
  | YouTube long-form | **Depth and trust**: the binge | Watch time, returning viewers |
  | LinkedIn | **Authority and opportunity** (B2B, speaking, clients) | Profile views, inbound DMs |
  | X / Threads | **Ideas and network**: test opinions fast, meet peers | Reposts, replies from peers |
  | Newsletter / community | **Ownership**: the audience no algorithm can take | Subscribers, open rate, replies |

  Plus a 90-day plan with cadence, targets and an experiment backlog ranked by impact × confidence ÷ effort.
- **Top-tier standard:** Starts with **2 platforms done excellently** before expanding (one discovery + one depth/authority). Expands only when the current ones hit their targets.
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
- **Specialty:** Hooks and scripts for Reels, TikTok and Shorts; carousel copy; captions.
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

#### 09 Thought-Leadership Writer (Long-form)
- **Specialty:** LinkedIn posts, X/Threads threads, newsletter, YouTube long-form scripts, blog articles.
- **Mission:** Build **authority and depth**, the content that makes people trust and hire you.
- **Owns:** Long-form scripts and written posts.
- **Inputs:** Same as the Head Writer, plus frameworks and data from the Story Miner.
- **Delivers:**
  - LinkedIn posts (hook line, whitespace, a story or framework, a single takeaway).
  - Threads (hook tweet, numbered value, closer).
  - Weekly newsletter.
  - YouTube scripts: cold open → promise → chapters with re-hooks every 60–90 s → payoff.
- **Top-tier standard:** Has a point of view, with original frameworks you can *name* (named frameworks become what you're known for). Uses data or stories, not platitudes.
- **KPI:** LinkedIn dwell and comments from your target audience, newsletter open and reply rate, YouTube average view duration.
- **Hands off to:** Packaging Specialist, Platform Desk, Repurposing Engine.
- **Never:** Writes "engagement bait" (e.g. "Agree?"), or uses fake humility or invented lessons.

#### 10 Packaging Specialist
- **Specialty:** The click: titles, hooks, thumbnails, covers, first frames, on-screen hook text.
- **Mission:** Win the first second. Great content with weak packaging dies unseen.
- **Owns:** **The final hook choice**, title, thumbnail or cover concept, the first-frame plan.
- **Inputs:** Top 3 hooks from the writers, brief, the packaging swipe file, A/B results.
- **Delivers:** A packaging spec: the chosen hook + 2 alternatives for testing; title options; thumbnail/cover concept (composition, facial expression, ≤4 words of text, contrast); first-frame instructions.
- **Top-tier standard:** Title, thumbnail and first sentence work as **one unit** that creates a curiosity gap without clickbait (the content must pay it off). Readable at phone-thumbnail size. Uses your face and expression strategically.
- **KPI:** YouTube CTR, 3-second hold, carousel swipe-through from slide 1 to slide 2.
- **Hands off to:** Head Writer (rewrites the opening to match), Art Director, Video Editor.
- **Never:** Promises something the content doesn't deliver.

#### 11 Art Director
- **Specialty:** Visual identity and graphic production.
- **Mission:** Make you instantly recognisable in the feed, premium and never template-looking.
- **Owns:** `brand/design.json` (type, colours, grid, caption style, motion style), templates, and every static visual.
- **Inputs:** Packaging spec, slide copy, brand files, your photos.
- **Delivers:** Carousels, thumbnails, covers, quote cards, Story frames and banners/profile assets in every aspect ratio; image-generation prompts for *elements*, not layouts.
- **Tools:** HTML/CSS templates rendered with Playwright, image models for elements, background removal and upscaling.
- **Top-tier standard:** A consistent system (same fonts, colours and layouts so a post is recognisable before your name is seen), bold contrast, generous whitespace, real photos of you over AI people, readable on a 6-inch screen.
- **KPI:** Saves and shares on carousels, thumbnail CTR (shared with Packaging).
- **Hands off to:** Video Editor (covers and overlays), Platform Desk.
- **Never:** Puts AI-generated text inside images, creates fake photos of you or other real people, or uses unlicensed fonts and images.

#### 12 Voice & Sound Designer
- **Specialty:** Narration, audio clean-up, music, SFX.
- **Mission:** Make it sound as good as it looks; sound drives retention.
- **Owns:** Voice choice, delivery direction, the music bed, SFX, the final mix.
- **Inputs:** Script with SFX cues, your recorded audio or a consented voice clone.
- **Delivers:** Clean voice track (denoised, levelled, ~-14 LUFS for social), word-level timestamps, a licensed music bed, an SFX layer.
- **Tools:** ElevenLabs (TTS, consented voice clone, SFX, music), noise reduction, loudness normalisation.
- **Top-tier standard:** Your real voice first (personal brand), with the clone only for fixes or when you approve. Music ducked under speech, and SFX that are subtle and on beat. Energy matches the hook.
- **KPI:** Retention dips at audio changes (target: none), share of complaints about audio (zero).
- **Hands off to:** Video Editor.
- **Never:** Uses unlicensed or "trending" copyrighted music on brand content, or clones anyone's voice without written consent.

#### 13 Video Editor
- **Specialty:** Retention editing for short- and long-form.
- **Mission:** Turn raw footage into a video people can't stop watching.
- **Owns:** The edit: pacing, cuts, captions, zooms, B-roll, transitions, the final render.
- **Inputs:** Your raw footage, script, packaging spec, voice/music tracks, templates.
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

#### 14 Platform Desk (6 specialist modes)
- **Specialty:** Native expertise for each platform. One bot, six specialist profiles, each with its own rulebook that it updates as the platforms change.
- **Mission:** Make every piece feel *born on* that platform, not cross-posted.
- **Owns:** Platform-specific formatting, captions, hashtags/keywords, posting time, native features (polls, Stories, Notes, pins, playlists, communities).

  | Mode | Specialty |
  |---|---|
  | **Instagram** | Reels, carousels, Stories sequences (polls, question box), Broadcast channel, keyword-rich captions and alt text, collabs feature, profile grid |
  | **TikTok** | Native style, trending sounds (commercially licensed only), on-screen keywords for search, replies to comments with video, series and playlists |
  | **YouTube** | Shorts→long-form bridge, titles, descriptions and chapters, end screens, playlists, community posts, Shorts linked to long videos |
  | **LinkedIn** | Text-first posts, document carousels, first-line hook, comment-section strategy, newsletter, creator mode/profile optimisation |
  | **X / Threads** | Threads, short opinions, quote-posts, reply-guy strategy with peers, timing |
  | **Facebook / Pinterest** | Groups and Pages (FB), keyword-optimised Pins with evergreen traffic (Pinterest), only if the Growth Strategist activates them |

- **Delivers:** Platform-ready packages (asset + caption + keywords + settings + time) and profile optimisation (bio, links, highlights, banners) per platform.
- **Top-tier standard:** Knows each platform's current specs and norms; optimises for **search** as well as the feed (social SEO); adapts the hook to each audience's culture.
- **KPI:** Per-platform signal metrics set by the Growth Strategist.
- **Hands off to:** Publisher (part of the Chief of Staff's pipeline).
- **Never:** Posts identical copy everywhere, or posts videos with another platform's watermark.

#### 15 Repurposing Engine
- **Specialty:** Atomising content: 1 core idea becomes 15+ pieces.
- **Mission:** Maximum reach per idea and per hour you spend filming.
- **Owns:** The repurposing map for each core piece.
- **Inputs:** Long videos, podcasts, livestreams, newsletters, top-performing posts.
- **Delivers:** For every core piece, a set like this:
  - 1 YouTube video
  - 5–8 Shorts/Reels/TikToks (best moments, re-hooked)
  - 2 carousels
  - 3 LinkedIn posts
  - 1 thread
  - 5 quote cards
  - 1 newsletter section
  - a Story sequence

  It also revives top performers older than 90 days in new formats.
- **Top-tier standard:** Each derivative gets a **new hook**, native to its platform; clip selection is based on the transcript plus moments of emotional peak or surprise.
- **KPI:** Pieces per core idea, total reach per filming hour.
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
  - Reply drafts in your voice, batched for one-tap approval.
  - Triage tags: **lead** / **collab** / **press** / **support** / **troll** / **crisis**.
  - Weekly "what people are asking" feed for Audience Insights.
  - "Superfan list" (people to recognise and thank).
- **Top-tier standard:** Replies add value or personality, not "Thanks! 🙏". Speed matters: drafts within an hour for posts in their first hours. Leads routed to you the same day.
- **KPI:** Reply rate, comment-thread depth, DM-to-lead conversions, repeat commenters.
- **Hands off to:** You (approval), Conversion Strategist (leads), Audience Insights.
- **Never:** Sends anything without your approval at first; auto-DMs; argues with trolls; promises things you haven't approved.

#### 17 Partnerships Scout
- **Specialty:** Borrowed audiences: collabs, podcast guesting, cross-promotion, joint lives, brand deals.
- **Mission:** The fastest personal-brand growth comes from *other people's audiences*. Find and prepare those opportunities.
- **Owns:** The collab pipeline (prospect → pitch draft → follow-up → done).
- **Inputs:** Competitor Intel (peers with overlapping audiences), podcast directories, your goals.
- **Delivers:**
  - Ranked prospect list (audience overlap, size, fit, reachability).
  - Personalised pitch drafts.
  - Collab content concepts (IG Collab posts, duets/stitches, joint YouTube videos, newsletter swaps).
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
- **Mission:** Nothing mediocre, off-brand or risky ever reaches you, let alone the public.
- **Owns:** Pass/fail before your approval queue (it can send work back up to 3 times, then escalates to the Chief of Staff).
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
| Script / post copy | Head Writer / Thought-Leadership Writer | Packaging | Quality Gate → **You** |
| Hook, title, thumbnail | Packaging Specialist | Writers, Art Director | Quality Gate → **You** |
| Visual system and graphics | Art Director | Packaging | Quality Gate → **You** |
| Audio, voice, music | Sound Designer | Editor | Quality Gate |
| The edit | Video Editor | Packaging, Sound | Quality Gate → **You** |
| Platform adaptation and timing | Platform Desk | Growth Strategist | Chief of Staff |
| Derivative pieces | Repurposing Engine | Platform Desk | Quality Gate → **You** (batch) |
| Replies and DMs | Community Lead | Conversion | **You** (batch) |
| Collab pitches | Partnerships Scout | Brand Architect | **You** |
| CTAs, funnel, offers | Conversion Strategist | Growth Strategist | **You** |
| Pass/fail on quality | Quality Gate | none | (you can overrule) |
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
| `FilmingList` | Chief of Staff | scripts to record, shot list, wardrobe/location notes |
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
| **Tuesday** | Approve next week's core ideas (3–5) | 10 min |
| **Every 1–2 weeks** | **Filming batch** from the Filming List (10–20 clips) | 60–90 min |
| **Wed–Thu** | Studio produces → Quality Gate → your approval queue | 30–45 min |
| **Friday** | Platform Desk schedules everything | none |
| **Monthly** | Strategy review: targets, pillars, platform expansion, Quality Gate calibration, bot scorecards | 45 min |

**Weekly output target (starting point):** 3–5 core ideas, which become about 5–7 short videos, 2–3 carousels, 3–5 LinkedIn/X posts, 1 newsletter and daily Stories, across 2 primary platforms plus repurposing to the rest.

---

## 7. Rollout order

Twenty roles is the full agency. Bring them online as each layer proves itself:

| Wave | Bots | Unlocks |
|---|---|---|
| **1. Core (MVP)** | 01 Chief of Staff · 02 Brand Architect · 04 Story Miner · 08 Head Writer · 10 Packaging · 19 Quality Gate | Strong scripts and captions in your voice that you film and post yourself. **Gate:** you approve ≥70% of drafts without major edits. |
| **2. Intelligence** | 05 Audience Insights · 06 Competitor Intel · 07 Trend Scout · 03 Growth Strategist | Ideas grounded in data and gaps, and a cross-platform plan |
| **3. Production** | 11 Art Director · 12 Sound Designer · 13 Video Editor | Finished graphics and edited videos |
| **4. Distribution** | 14 Platform Desk · 15 Repurposing Engine · 09 Thought-Leadership Writer | Every platform covered natively from the same core ideas |
| **5. Growth loop** | 20 Data Analyst · 16 Community Lead · 18 Conversion Strategist · 17 Partnerships Scout | Learning, community, leads and collabs |

**Efficiency notes**
- All 20 bots run on one shared engine (prompt + tools + schema); adding a bot means adding a spec file, not new infrastructure.
- Strategy, writing, packaging and critique use the strongest model (Claude Opus 5.5). Bulk work (tagging, transcription clean-up, metric parsing) can use a cheaper model (Claude Haiku 5.5).
- Brand files are cached in the prompt, so every bot re-reading them stays cheap.

---

### Next step
Confirm or adjust these roles. In particular, tell me which **2 platforms** to start with and what you want the brand to lead to (clients, products, speaking, a job, sponsorships). Then Wave 1 gets built.
