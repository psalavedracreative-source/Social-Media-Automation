# Locked Decisions

These are your answers. **Where this file disagrees with `PLAN.md` or `ROLES.md`, this file wins.**

| # | Decision | Your answer |
|---|---|---|
| 1 | Brand type | **Personal brand** (one brand: you) |
| 2 | Platforms | **TikTok, YouTube (Shorts + long-form), Facebook** |
| 3 | On camera | **Faceless** |
| 4 | Voice | **Your own voice**: you provide recordings, used directly and as a voice model |
| 5 | Budget | **$0**: free and open-source tools only |
| 6 | Autonomy | **Auto-publish**, with the guardrails in §5 |

---

## 1. Faceless personal brand: how it still feels like *you*

Without a face, three things become your face:

1. **Your voice.** Every video carries your real voice, or your voice model trained only on your recordings. It is the single most important recognition signal, so it must be consistent: same mic, same energy, same sign-off.
2. **A signature visual world.** One recognisable look across all three platforms: fixed fonts, colour palette, caption style, motion style, and an optional consistent visual motif (a desk/hands POV, a specific illustration style, a recurring object). People should know it's you with the sound off.
3. **A point of view.** First-person stories, opinions and named frameworks from the Story Miner. Faceless channels become generic when they only "explain facts". You build a brand when you *take positions and tell your stories*.

**Faceless formats that work (and that the Video Editor will template):**

| Format | Best on | Notes |
|---|---|---|
| Voiceover + B-roll story ("storytime") | TikTok, Shorts, FB Reels | Your voice + stock/AI B-roll + bold captions |
| Text-on-screen + voiceover listicle | TikTok, Shorts | Fast, very templatable |
| Screen recording / tutorial | YouTube long-form, Shorts | Strong for expertise niches |
| Hands / POV / desk shots (no face) | All | Filmed on a phone; adds authenticity without a face |
| Animated explainer / motion graphics | YouTube long-form | Your visual world in motion |
| Commentary over visuals (reaction, teardown, analysis) | YouTube, TikTok | Only with content you have rights to, or fair-use-safe transformation |
| Audiogram / quote-card video | Facebook | Repurposes your best lines |

---

## 2. Platform plan (3 platforms)

| Platform | Role | Primary metric | Starting cadence |
|---|---|---|---|
| **TikTok** | Discovery: reach strangers fast, test hooks | Follows per 1k views, 3 s hold, avg watch % | 1–2 shorts/day |
| **YouTube Shorts** | Discovery, plus feeding the long-form channel | Views → subscribers, Shorts-to-long-form clicks | 1 short/day |
| **YouTube long-form** | **Depth, trust, search**: faceless channels are strongest here | CTR, average view duration, returning viewers | 1 video/week (8–15 min) |
| **Facebook** (Page: Reels + posts + optional Group) | Reach to an older audience, community, sharing | Shares, Reels reach, Page follows | 1 Reel/day + 3 posts/week |

Rules:
- **One core short a day**, adapted natively for each platform: its own hook, caption, keywords and cover. No watermarks, no identical captions.
- **One long-form video a week** is the weekly "core idea". The Repurposing Engine cuts it into the week's shorts.
- Facebook needs a **Facebook Page** (not a personal profile). Automated posting through the API only works for Pages.

---

## 3. Voice pipeline

Your voice will be used in two ways:

1. **Recorded narration (best quality, preferred).** The team gives you a weekly **Recording List** of scripts. You record in one 30–45 min batch on your phone or mic, then the Sound Designer cleans, levels and cuts it.
2. **Voice model (for fixes, extra variants and fully autonomous posts).** It is trained on your recordings only.
   - **What to provide:** 15–30 minutes of clean speech. Use a quiet room and the same mic every time, at your natural pace, with some variety (calm, excited, storytelling). WAV if possible.
   - **Free local options:** open-source voice-cloning TTS models such as **Chatterbox** or **OpenVoice v2** (both published under permissive licences). Avoid models whose weights are non-commercial only (e.g. XTTS-v2 and the F5-TTS weights) because a monetised brand is commercial use. *Check each model's current licence before use.*
   - **Disclosure:** TikTok and YouTube ask you to label realistic synthetic audio. The Publisher will set the AI-content label when a post uses the voice model rather than a real recording.

---

## 4. $0 tech stack

Everything below is free or open source, and runs locally in your browser at `localhost`.

| Need | Free choice | Notes |
|---|---|---|
| App | Next.js + SQLite | Runs locally |
| **Bot brains (LLM)** | **Ollama** running open models locally (e.g. Qwen, Llama, Gemma; pick the strongest your hardware runs) | Free and private. Quality depends on your hardware (see §6). |
| LLM, cloud fallback | Google Gemini API free tier | Free with rate limits. Free-tier data may be used by Google to improve its products, so don't send private material. |
| Transcription | faster-whisper / whisper.cpp (local) | Word-level timestamps for captions and cuts |
| Voice | Your recordings + local open-source voice model (§3) | |
| Audio clean-up | FFmpeg filters (denoise, loudness normalise) | |
| Images | ComfyUI + FLUX.1 [schnell] (Apache-2.0) or SDXL | For B-roll stills, backgrounds, illustrations |
| Graphics | HTML/CSS templates → PNG via Playwright | Covers, thumbnails, quote cards |
| Video | FFmpeg + Remotion (free for individuals) | Captions, zooms, templates |
| Stock footage | Pexels + Pixabay APIs (free) | |
| Music & SFX | YouTube Audio Library, Pixabay Music/SFX | Check each track's licence and attribution rule |
| Research | Platform-native search, RSS, Google Trends, official APIs, manual imports | No scraping (ToS) |
| Publishing | YouTube Data API, TikTok Content Posting API, Facebook Graph API (all free) | See §5.3 for approval requirements |
| Analytics | YouTube Analytics API, Facebook Page Insights API, TikTok exports | |
| Scheduler | node-cron inside the app | The app must be running for jobs to fire |

### Honest trade-offs of $0
- **Local models write worse than top paid models.** The system compensates with more structure: smaller single-purpose prompts, the swipe file, a hook bank, multi-pass rewriting and a strict Quality Gate. Expect more rejections early.
- **Speed:** local image generation and rendering are slow on modest hardware. Batch them overnight.
- **The app must be running** (laptop on) for scheduled jobs and auto-publishing. A spare PC or always-on machine helps.
- **Optional later:** the bots are model-agnostic. If you ever add a small budget, upgrading only the **Head Writer and Quality Gate** to a paid model is the highest-leverage spend. It is not required.

---

## 5. Auto-publishing (with guardrails)

"Publish on their own" is the target. To get there safely it unlocks in levels, because the Quality Gate first needs to learn your taste and the platform APIs need approval.

### 5.1 Autonomy levels
| Level | When | What happens |
|---|---|---|
| **0 · Calibrate** | First 2–3 weeks | Everything goes to your approval queue. Your approve/reject reasons train the Quality Gate. |
| **1 · Autopilot with veto** | After the Quality Gate agrees with you on ≥85% of decisions | Passing content is scheduled automatically ≥12 h ahead. You get a notification and can veto. Silence means it publishes. |
| **2 · Full autopilot** | After 20 consecutive approvals with no edits for a given format | That format publishes with no notice. Anything risky still escalates to you. |

### 5.2 Guardrails (always on)
- Quality Gate score average ≥8/10 and **zero risk flags**: no unproven claims, no licence issues, nothing that names real people negatively, no sensitive topics.
- **Always escalated to you:** opinions on news or politics, anything about real people or brands, trends less than 24 h old, health/finance/legal claims, collabs.
- **Daily caps** per platform (TikTok 3, Shorts 2, FB 2, long-form 1/week) to avoid spam signals.
- **Duplicate check:** no re-posting near-identical content.
- **AI label** set automatically when the voice model or AI visuals are used.
- **Kill switch:** one button pauses all publishing and replies.
- **Auto-pause** on warning signs: a platform policy notice, a copyright claim, unusually high negative feedback, or failed uploads.
- **Full audit log** of every action every bot takes.
- **Comment auto-replies:** only low-risk replies are automatic (thanks, FAQ answers from an approved list). Questions, complaints, leads and anything ambiguous go to you. No automated DMs or follow/like activity.

### 5.3 Platform API realities (verify current rules when setting up)
- **YouTube Data API:** free quota of 10,000 units/day by default, and an upload costs about 1,600 units (≈6 uploads/day). Uploads from an **unverified API project are locked to private** until the project passes Google's API audit, so apply early.
- **TikTok Content Posting API:** needs a TikTok developer app. Until it passes TikTok's review, posts made through the API are **private-only**, so apply early.
- **Facebook Graph API:** needs a Meta developer app and a **Facebook Page** you admin. Page posts and Reels can be published. Some permissions may require Meta app review.
- **While approvals are pending:** the app exports ready-to-post packages (video, caption, cover, keywords). You or the bot schedule them in the **free native schedulers**: YouTube Studio, TikTok's web scheduler and Meta Business Suite.

---

## 6. Hardware you'll need (for $0 local AI)

| Tier | Machine | What runs well |
|---|---|---|
| Minimum | 16 GB RAM, any modern CPU | Small local LLM (slow), whisper, FFmpeg, templates. Image generation is very slow. |
| Recommended | Apple Silicon Mac with 32 GB+, or a PC with an NVIDIA GPU with 12 GB+ VRAM | Mid-size LLM, fast transcription, image generation, voice model |
| Ideal | 64 GB+ Mac or a 24 GB VRAM GPU | Larger LLMs that write noticeably better |

---

## 7. What changes in the team (`ROLES.md` is updated)

- **Platform Desk:** 3 modes (TikTok, YouTube, Facebook) instead of 6.
- **Long-form Writer** now writes YouTube long-form scripts and Facebook posts (LinkedIn and X are out).
- **Art Director** owns the *signature visual world*, which replaces your face as the recognition signal.
- **Voice & Sound Designer** works from your recordings and your voice model only.
- **Chief of Staff** sends a weekly **Recording List** (voice), not a filming list. An optional **B-roll Shot List** covers hands/POV/desk clips you can film on your phone.
- **Quality Gate** becomes the **auto-publish gatekeeper** (§5).
- **Community Lead** auto-replies only from the approved low-risk list.

---

## Still needed from you before Wave 1

1. **Your niche/topic:** what is the brand about, and what do you want it to lead to (clients, a product, sponsorships, a job, community)?
2. **Your machine:** Mac or PC, RAM, and graphics card. This decides which local models we use.
3. **Do you already have accounts?** TikTok, a YouTube channel, a Facebook *Page*: new or existing, and follower counts.
