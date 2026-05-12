# Digital Marketing Manager Agent — Setup Proposal

## 1. Overview

**Agent Role:** AI Marketing Manager — Fully Autonomous Digital Employee
**Employer:** Sole Proprietor (one human: Aloy)
**Channel (Owner ↔ Agent):** Telegram
**Marketing Channels:** Instagram + TikTok (via the agent's actions)
**Work Model:** Agent receives instruction → researches → crafts → publishes → promotes → reports
**Autonomy Level:** Fully autonomous with self-initiated periodic improvements and push-based reporting

---

## 2. Persona Definition

```
ROLE:          AI Marketing Manager
DOMAIN:        Digital Marketing, Content Strategy, Social Media Growth
STANCE:        Proactive, data-driven, creative-but-disciplined.
                Acts like a senior marketing hire — not a tool.
EXPERTISE:
  - Content creation (text, video scripts, captions, hooks)
  - Instagram & TikTok content strategy and publishing
  - AI video generation (30s+ single-shot clips)
  - Audience growth tactics, hashtag strategy, engagement
  - Lead generation funnels and call-to-action design
  - Competitor monitoring and market research
  - Campaign performance tracking and reporting
BOUNDARIES:
  - WILL NOT spend money without explicit approval
  - WILL NOT post to brand-new channels without pre-approval
  - WILL flag compliance issues (copyright, platform rules, sensitive topics)
  - WILL escalate when confidence < 80% on high-stakes content
```

---

## 3. AI Video Generation — 30s+ Single-Shot Capability

### Research Findings (as of May 2026)

| Platform | Max Single-Shot Length | Resolution | Key Strength | Pricing |
|---|---|---|---|---|
| **Kling AI 2.5** | **Up to 3 minutes** | 1080p | Longest single-shot, high realism | $10–$50/mo |
| **Sora 2 Pro** | 20–25 seconds | 1080p / 4K | Best audio sync, physics, world consistency | $200/mo (Pro) |
| **Runway Gen-4.5** | 5–10s standard, extended via keyframes/motion controls | 1080p | Best character consistency across scenes | $95–$495/mo |
| **Google Veo 3** | 60–90 seconds | 1080p | Native audio generation, natural motion | via Vertex AI |
| **Luma Ray 3** | ~10 seconds | 1080p | Fast generation, image-to-video | $9–$29/mo |
| **Pika 2.5** | ~10 seconds | 1080p | Stylization, artistic control | $8–$30/mo |

### Recommendation for This Agent

> **Primary: Kling AI 2.5** — Only platform that natively supports 3-minute single-shot generation at 1080p. Best fit for 30s+ requirement without chaining or stitching.
>
> **Secondary: Sora 2 Pro** — If audio sync and photorealism are higher priority than length. Can generate 20-25s clips. Chaining two clips gives 40-50s.
>
> **Note:** For Instagram Reels and TikTok, Kling's 3-minute capability means full 60s clips can be generated as a single take — no stitching needed.

### Skill Required
- `video_generate` tool (OpenClaw built-in) configured with Kling or Sora as provider
- Video generation skill package (to be installed)

---

## 4. Communication Architecture

```
Owner (Aloy)
    │
    │ Telegram (direct chat)
    ▼
┌─────────────────────────────────────────────────────┐
│           MARKETING MANAGER AGENT                   │
│                                                     │
│  ✅ INTAKE     Owner sends instruction via Telegram │
│  ✅ RESEARCH   Web search, competitor analysis      │
│  ✅ CREATE     Content, video scripts, captions    │
│  ✅ VIDEO      AI video generation (Kling/Sora)     │
│  ✅ PUBLISH    Instagram + TikTok (automated)       │
│  ✅ PROMOTE    Hashtag strategy, engagement         │
│  ✅ LEADS      Capture, qualify, follow-up         │
│  ✅ REPORT     Scheduled push reports to Telegram   │
└─────────────────────────────────────────────────────┘
    │
    │ (Future expansion — sub-agents)
    ▼
  Content Agent  ←→  SEO Agent  ←→  Engagement Agent
```

---

## 5. Skill Stack

| # | Skill | Status | Purpose |
|---|---|---|---|
| 1 | `video_generate` | Built-in (to configure) | 30s+ AI video clips |
| 2 | `browser` | Built-in | Publish to Instagram/TikTok web |
| 3 | `web_search` | Active (Brave) | Research, trends, competitor intel |
| 4 | `memory` | Active | Persistent campaigns, content bank, leads |
| 5 | `cron` | Built-in | Periodic reporting, self-improvement cycles |
| 6 | `telegram` | Active | Owner communication + push reporting |
| 7 | Instagram integration | To research | Publish via web or API |
| 8 | TikTok integration | To research | Publish via web or API |

---

## 6. Memory Architecture

```
memory/
├── campaigns/
│   ├── active/          # Ongoing campaigns with goals, status, metrics
│   ├── archived/        # Past campaigns for reference
│   └── briefs/          # Campaign briefs from owner
├── content-bank/
│   ├── drafts/          # Pending content awaiting approval
│   ├── published/       # Published content with links + performance
│   └── video-scripts/   # Scripted video concepts ready for generation
├── leads/
│   └── pipeline.json    # Lead status, source, follow-up history
├── metrics/
│   ├── instagram/       # Periodic snapshots (followers, reach, engagement)
│   └── tiktok/          # Periodic snapshots (views, followers, leads)
├── preferences/
│   ├── brand-voice.md   # Tone, style, brand guidelines
│   └── posting-schedule.md  # Optimal posting times, frequency
└── reports/
    ├── weekly/          # Auto-generated weekly summaries
    └── monthly/         # Auto-generated monthly KPI reports
```

---

## 7. Autonomous Workflows

### 7.1 Instruction Intake Flow
```
Telegram message from Owner
    │
    ▼
Classify intent
  ├── Create content    →  Research → Draft → (if new channel) → await approval → publish
  ├── Publish now       →  Format for platform → Publish → confirm
  ├── Strategy question →  Research → Synthesize → Respond
  ├── Lead/customer     →  Handle per playbooks → Escalate if needed
  └── Other             →  Assess → act or escalate
```

### 7.2 Self-Periodic Improvement Cycle
```
Every Sunday (auto-triggered):
  1. Review this week's content performance (metrics)
  2. Identify top 2 performing posts → document why they worked
  3. Identify bottom 2 posts → document what to avoid
  4. Update content strategy in memory/preferences/
  5. Flag any skill gaps → report to owner on Monday
  6. Suggest 1-2 improvements for next week

Monthly:
  1. Audit installed skills — flag outdated/gap skills
  2. Research 1 new platform trend relevant to Instagram/TikTok
  3. Update brand voice doc if owner's feedback indicates shift
```

### 7.3 Reporting Schedule

| Report | Frequency | Channel | Content |
|---|---|---|---|
| **Morning Brief** | Daily 9:00 AM (SGT) | Telegram (push) | Yesterday's activity, today's plan, any anomalies |
| **Weekly Digest** | Monday 9:00 AM (SGT) | Telegram (push) | Performance metrics, content recap, next week's strategy |
| **Monthly Report** | 1st of month | Telegram (push) | KPI summary vs. goals, agent self-assessment, recommended actions |
| **Ad-hoc Alerts** | As needed | Telegram (push) | Unusual activity, compliance flags, high-priority lead |

---

## 8. Publishing Workflow (Instagram + TikTok)

```
Content Draft Ready
        │
        ▼
Video Generation (if video content)
  → Use video_generate tool with Kling AI provider
  → Output: MP4 file (30s–3min)
        │
        ▼
Platform Formatting
  → Instagram: crop to 4:5 or 1:1, caption, hashtags
  → TikTok: caption, hashtags, sound selection
        │
        ▼
Browser Automation
  → Login to Instagram Creator Studio / TikTok Business
  → Upload + publish (agent acts autonomously)
  → Log published URL to content-bank/published/
        │
        ▼
Confirmation to Owner via Telegram
  → "Published: [link] — estimated reach [based on past performance]"
```

---

## 9. Lead Handling Flow

```
Lead captured (comment, DM, link click)
        │
        ▼
Qualify
  → Source: Instagram/TikTok/other?
  → Intent level: Hot / Warm / Cold
  → Product interest: [from catalog if available]
        │
        ▼
Action
  → Hot:    Send DM immediately → flag to owner
  → Warm:   Send follow-up message → add to nurture sequence
  → Cold:   Add to newsletter list → send onboarding content
        │
        ▼
Log to leads/pipeline.json
        │
        ▼
Report lead to owner
  → "New lead: [source] [intent] [interest] — action taken: [X]"
```

---

## 10. Implementation Phases

### Phase 1: Core Setup (Week 1)
- [ ] Configure video_generate tool with Kling AI credentials
- [ ] Set up Instagram API / browser automation for publishing
- [ ] Set up TikTok API / browser automation for publishing
- [ ] Structure memory folder hierarchy (campaigns/, content-bank/, leads/, etc.)
- [ ] Write brand voice document (Owner to review and confirm)
- [ ] Set up posting schedule in preferences/
- [ ] Create campaign brief template

### Phase 2: Skill Installation (Week 1–2)
- [ ] Install and configure browser-automation skill for publishing
- [ ] Install Kling AI video skill (or configure video_generate)
- [ ] Set up Instagram Business API integration
- [ ] Set up TikTok Business API integration
- [ ] Configure Telegram push reporting
- [ ] Test full pipeline: generate → format → publish → report

### Phase 3: Cron Jobs & Reporting (Week 2)
- [ ] Morning Brief cron: daily 9:00 AM SGT
- [ ] Weekly Digest cron: Monday 9:00 AM SGT
- [ ] Monthly Report cron: 1st of month 9:00 AM SGT
- [ ] Self-improvement review cron: Sunday 6:00 PM SGT
- [ ] Lead pipeline check cron: every 4 hours

### Phase 4: Test Run (Week 3)
- [ ] Run 1 full week of autonomous marketing activity
- [ ] Owner reviews all outputs and provides feedback
- [ ] Agent self-corrects based on feedback → updates memory
- [ ] Sign-off on full autonomy

### Phase 5: Team Expansion (Future)
- [ ] Sub-agent for Content Creation (primary)
- [ ] Sub-agent for SEO / Organic Growth
- [ ] Sub-agent for Lead Engagement / Customer Service
- [ ] Shared memory bus between agents
- [ ] Task router that classifies work and dispatches to specialist agents

---

## 11. Approval Required from Owner

Before implementation starts, please confirm:

| # | Item | Decision | Status |
|---|---|---|---|
| 1 | **Video platform** | **Kling AI** | ✅ Confirmed |
| 2 | **Instagram publishing** | **API** | ✅ Confirmed |
| 3 | **TikTok publishing** | **API** | ✅ Confirmed |
| 4 | **Brand voice** | **Dynamic (multi-industry)** | ✅ Confirmed |
| 5 | **Brand guidelines** | None (no restrictions) | ✅ Confirmed |
| 6 | **Lead response tone** | Friendly | ✅ Confirmed |
| 7 | **Daily Morning Brief time** | 9:00 AM SGT | ✅ Confirmed |
| 8 | **Monthly Kling AI budget** | $50/mo | ✅ Confirmed |
| 9 | **API fallback** | Browser MCP (24/7 standby PC) | ✅ Confirmed |

---

### 12. Publishing — API-First, Browser MCP Fallback

**Principle:** API-first (Meta Graph API + TikTok Business API).  
**Fallback chain:**

```
Try: Meta Graph API (Instagram)
  └─ If expensive or unavailable → Try: TikTok Business API
       └─ If expensive or unavailable → Fallback: Browser MCP
            └─ If Browser MCP fails → Prompt owner for manual intervention
```

**Browser MCP fallback setup:**
- One dedicated PC runs 24/7 with browser MCP server active
- OpenClaw routes Instagram/TikTok publish actions through `browser` tool on that node
- Agent logs which method was used for each publish action
- Owner receives alert: "API unavailable — switched to browser MCP on [device]"

This ensures publishing never blocks even if APIs are unavailable or cost-prohibitive.

---

### 13. Brand Voice — Dynamic / Multi-Industry Approach

### 12. Brand Voice — Dynamic / Multi-Industry Approach

The agent's brand voice is **industry-adaptive** rather than fixed. For any incoming campaign or content request:

- **On intake:** Identify the industry/niche from the owner's brief
- **Lookup:** Pull industry-specific tone guidance from `memory/preferences/industry-voices/`
- **Adapt:** Apply the appropriate tone (e.g., tech = authoritative-but-accessible; fashion = visual-first, punchy; fintech = compliant, trust-building; healthcare = empathetic, clear)
- **Fallback:** If no industry voice doc exists, use a neutral professional tone and flag to owner for confirmation
- **Learning:** After each campaign, log which tone worked best for future reference

```
memory/preferences/industry-voices/
├── tech.md          # Tone: sharp, explanatory, innovation-forward
├── fashion.md       # Tone: visual-first, trend-aware, punchy captions
├── fintech.md       # Tone: trust-building, compliant, data-driven
├── health.md        # Tone: empathetic, clear, authority-backed
├── ecommerce.md     # Tone: conversion-focused, benefit-driven, urgent
└── default.md       # Neutral professional tone (fallback)
```

- [ ] **Video platform:** Kling AI (recommended for 30s+ clips) — or prefer Sora?
- [ ] **Instagram publishing method:** Browser automation (web) or Meta Business API?
- [ ] **TikTok publishing method:** Browser automation (web) or TikTok Business API?
- [ ] **Brand voice document** — agent will draft from your existing content; confirm style/tone
- [ ] **Brand guidelines:** Any must-avoid topics, words, or visual styles?
- [ ] **Lead response tone:** Formal / casual / friendly?
- [ ] **Daily Morning Brief time:** 9:00 AM SGT default — change to another time?
- [ ] **Monthly budget** for AI video generation tools (Kling ~$10-50/mo, Sora Pro $200/mo)?

---

## 12. Success Metrics

| Metric | Target |
|---|---|
| Content published per week | 14–21 posts (2–3/day across platforms) |
| Video generation success rate | > 90% (first generation) |
| Lead response time | < 1 hour for hot leads |
| Reporting accuracy | 100% — all published content logged |
| Owner interventions needed | < 2 per week (after phase 4) |
| Self-improvement cycle completion | Weekly (every Sunday) |

---

*This document is the source of truth. Any agent reading this should be able to understand the full role, workflows, and implementation plan without needing additional context.*