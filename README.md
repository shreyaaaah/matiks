# The Compound Interest Engine
### Matiks Hiring Assignment — AI Content Systems

> Most operators build a pipeline that produces content.  
> This builds a pipeline that **learns from every piece it produces.**

---

## What makes this different

Every other submission will describe an automation workflow. This one shows a system where **content compounds** — every reel that posts feeds a performance database, that database changes what Claude generates next, and the system gets smarter with zero extra operator effort.

After 30 days running, this system has real audience data baked into every generation prompt. No competitor starting fresh can replicate that. That's the moat.

---

## Live Prototype

**👉 [Open the prototype](prototype/index.html)** — download and open in any browser. No server needed.

The prototype solves the hardest bottleneck in the pipeline: **hook generation at scale without quality dropping.** It calls the Claude API live and generates complete scripts — hook, voiceover, visual direction, caption, hashtags, and performance prediction — with channel persona injected at generation time.

---

## Part 1 — Reverse Engineering

### Account 1: Faceless AI Page (@AIFactsDaily archetype)

**What it looks like:** Clean faceless reels, trending AI facts, fast cuts, AI voiceover, 100k–2M views regularly.

**What's actually running behind it:**

| Stage | What's happening |
|-------|-----------------|
| Research | RSS scraper (n8n) pulls arxiv + Twitter every 4h. Flags trending AI topics by engagement velocity |
| Script | GPT-4o/Claude rewrites top topic into a 30s retention-optimised script |
| Voice | ElevenLabs synthesises voiceover in <30 seconds |
| Video | Stock footage from Pexels API assembled via Creatomate template |
| Post | Metricool auto-schedules at optimal time per channel |
| Analytics | Phantombuster scrapes engagement. No feedback loop — this is the gap |

**Tools:** n8n · Claude/GPT-4o · ElevenLabs · Creatomate · Pexels API · Metricool · Phantombuster

**The bottleneck:** No feedback loop. They don't know which hook structure converted. After day 10, hooks become repetitive and engagement drops. This is exactly what Layer 04 in our system fixes.

---

### Account 2: Brand AI UGC (D2C scaling archetype)

**What it looks like:** "Real person" talking about a product. Looks organic. It's an AI avatar. Posted across 5–10 accounts simultaneously.

**What's actually running behind it:**

| Stage | What's happening |
|-------|-----------------|
| Brief | Product brief entered into Airtable. Claude generates 10 hook variants automatically |
| Avatar | Creatify.ai renders each hook variant with AI avatar saying the script |
| Post | All 10 variants posted across multiple channels via Make.com |
| A/B | Top performer identified by engagement rate at 48h mark |
| Scale | Winning hook pushed to Meta paid ads. Losing hooks archived with score |

**Tools:** Claude · Creatify.ai · Make.com · Airtable · Publer · Meta Ads API

**The bottleneck:** Captions and hashtags are still written manually. 15 min per video × 20 videos = 5 hours/week left on the table. Our system eliminates this entirely.

---

## Part 2 — System Architecture

```
┌─────────────────────────────────────────────────────────┐
│  01  INTELLIGENCE LAYER                                  │
│  RSS scraper → Perplexity research → Claude topic pick  │
│  Channel persona DB → Hook score library injection      │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│  02  PRODUCTION LAYER                                    │
│  ElevenLabs voiceover → Creatomate assembly             │
│  Async render queue (Redis) → Webhook on completion     │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│  03  DISTRIBUTION LAYER                                  │
│  Instagram Graph API · TikTok · YouTube Shorts          │
│  Optimal time engine → Publer scheduler                 │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│  04  FEEDBACK LAYER  ← THIS IS THE COMPOUND PART        │
│  IG Insights pull (n8n) → Hook score update (Airtable)  │
│  Claude pattern analysis → Next prompt improves         │
└────────────────────┬────────────────────────────────────┘
                     │
                     └──────────────────► feeds back into 01
```

**The loop:** Layer 04 feeds directly back into Layer 01 every 48h. Claude reads the performance database, scores hooks by views/saves ratio, and the top-performing hook structures get injected into the next generation prompt. The system gets smarter with zero operator effort.

---

### n8n Automation Flow

```
Every 6 hours:
TRIGGER → scrape trending topics → Perplexity validate
       → Claude pick top 2 per channel × 10 channels
       → Generate 20 scripts with persona + hook scores injected
       → Push to Airtable queue for operator review

On operator approval:
WEBHOOK → ElevenLabs voiceover → Creatomate render
        → On render complete webhook → upload to Publer
        → Schedule at optimal time per channel

48h after each post:
TRIGGER → pull IG Insights → calculate hook score
        → update Airtable performance DB
        → Claude analyses top/bottom performers
        → update hook score library for next generation
        → Slack digest to operator
```

---

## Part 3 — Scale Model

### Output at steady state

| Metric | Number |
|--------|--------|
| Channels managed | 10+ |
| Reels published daily | 20+ |
| Operator time per day | ~25 minutes |
| Time per reel (manual) | ~3 hours |
| Time per reel (this system) | ~75 seconds |
| Monthly tool cost | ~$190 |
| Reels per month | 600+ |

### Daily operator schedule

| Time | Action | Who |
|------|--------|-----|
| 6:00 AM | n8n fires, scrapes topics, Claude generates 20 scripts | 🤖 Automated |
| 8:00 AM | Review 20 scripts in Airtable, approve/reject | 👤 Operator (25 min) |
| 8:30 AM | ElevenLabs + Creatomate render queue fires | 🤖 Automated |
| Throughout day | Videos auto-posted at optimal times | 🤖 Automated |
| 48h later | Stats pulled, hook scores updated, next prompt improved | 🤖 Automated |

### Tool stack + monthly cost

| Tool | Purpose | Cost/mo |
|------|---------|---------|
| n8n (self-hosted) | Central automation orchestrator | ~$10 |
| Claude API | Script gen, analysis, caption gen | ~$30 |
| ElevenLabs Creator | Voiceover synthesis | $22 |
| Creatomate | Template video assembly | $99 |
| Publer | Multi-channel scheduler | $25 |
| Airtable | Content DB + performance DB | Free tier |
| Perplexity API | Topic research | ~$5 |
| **Total** | **600+ reels/month** | **~$190** |

---

## Part 4 — Prototype

### What it solves

The hardest manual task in the pipeline is generating hooks that don't all sound the same across 10 channels with different audiences. At 20 reels/day, a human writing hooks burns out within a week. Quality drops. Engagement drops.

### How it works

1. Select channel niche, content format, tone
2. Optionally provide a topic keyword (or let Claude pick)
3. Claude generates complete scripts with:
   - **Hook** — 3-5 words optimised for first-frame retention
   - **Hook type** — classified (question / bold claim / statistic / story opener / contrarian)
   - **Full voiceover script** — 70-90 words, 28-35 seconds
   - **Visual direction** — 3 b-roll suggestions
   - **Caption + hashtags** — ready to copy-paste
   - **Performance prediction** — why this hook/format combo should work

### What happens after approval

```
Script approved → ElevenLabs voiceover → Creatomate assembly
→ Async render queue → Webhook fires on completion
→ Auto-upload to Publer → Post at optimal time
→ 48h: pull stats → update hook score DB → next prompt improves
```

### How to run it

```bash
# Clone the repo
git clone https://github.com/shreyaaaah/matiks.git
cd matiks

# Open the prototype
open prototype/index.html
# or just double-click index.html in your file explorer
```

No server required. No npm install. No setup. Just open in a browser.

---

## Why this works at scale

The standard answer to "how do you run 10 channels with 1 operator" is "automate everything." That's table stakes.

The real answer is: **build a system where the automation improves itself.**

Most content pipelines produce the same quality on day 1 and day 300. Ours produces better content on day 300 because it has 300 days of real audience feedback baked into every generation prompt.

That's the compound interest engine. Every reel is both an output and an input.

---

*Matiks Hiring Assignment — AI Content Systems*
