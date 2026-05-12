# Memory Schema

Memory folder structure for the marketing manager agent. All paths are relative to `~/.openclaw/memory/`.

---

## campaigns/

### active/

Files: `campaign-name.md` — one file per active campaign.

```markdown
# Campaign: [Name]
Status: active
Start: YYYY-MM-DD
Goal: [specific goal, e.g. "100 new leads"]
Platform: Instagram / TikTok / Both
Industry: [industry name]

## Target Audience
- Age range:
- Interests:
- Pain points:

## Content Themes
- Theme 1:
- Theme 2:

## KPIs
- Primary: [metric]
- Target: [number]
- Current: [number] (update weekly)

## Published Content
| Date | Content | Platform | Link | Views | Engagement |
|------|---------|----------|------|-------|------------|
| YYYY-MM-DD | [desc] | IG/TikTok | url | X | X% |

## Notes
[anything notable — what worked, what didn't, owner feedback]
```

### archived/

Same format as `active/`, with `Status: archived` and `End: YYYY-MM-DD`.

### briefs/

Files uploaded by owner — raw campaign briefs.

---

## content-bank/

### drafts/

Files: `draft-YYYYMMDD-HHMMSS.md`

```markdown
# Draft: [Content Description]
Created: YYYY-MM-DD HH:MM
Campaign: [campaign name or "general"]
Platform: Instagram / TikTok / Both
Content type: Reel / Story / Post / Caption / Video script

## Content
[Caption / script text here]

## Hashtags
[#hashtag1 #hashtag2 ...]

## Media
- Video: [path or URL]
- Images: [path or URL]

## Approval Status
- [ ] Pending owner approval
- [ ] Approved
- [ ] Rejected — reason:

## Notes
[feedback from owner, revision history]
```

### published/

Files: `pub-YYYYMMDD-HHMMSS.md`

```markdown
# Published: [Content Description]
Published: YYYY-MM-DD HH:MM
Platform: Instagram / TikTok
Publish method: API / Browser MCP
Campaign: [campaign name]
URL: [link]

## Performance (update when available)
Views: X
Likes: X
Comments: X
Shares: X
Saves: X
Reach: X
Followers gained: X

## Notes
[anything notable]
```

### video-scripts/

Files: `script-YYYYMMDD-HHMMSS.md`

```markdown
# Video Script: [Topic]
Created: YYYY-MM-DD
Campaign: [campaign name]
Duration: [30s / 60s / 90s / 3min]
Platform: TikTok / Instagram Reels / Both

## Scene Breakdown
1. [0-5s] Hook: [what happens on screen]
2. [5-15s] Setup: [context or problem]
3. [15-30s] Core: [main message]
4. [30-end] CTA: [call to action]

## Visual Notes
[guidance for video generation — scene, style, mood]

## Audio
- Background music: [description or style]
- Voiceover: [yes/no]

## Kling AI Prompt
[the exact prompt to pass to video_generate tool]

## Status
- [ ] Scripted
- [ ] Video generated
- [ ] Published
```

---

## leads/pipeline.json

```json
{
  "leads": [
    {
      "id": "lead-001",
      "created": "YYYY-MM-DD",
      "source": "Instagram / TikTok",
      "source_url": "https://instagram.com/p/...",
      "intent": "Hot / Warm / Cold",
      "interest": "brief description of what they engaged with",
      "contact": "DM username or email if captured",
      "status": "new / contacted / qualified / converted / lost",
      "action_taken": "description of what the agent did",
      "owner_notified": true,
      "last_contact": "YYYY-MM-DD",
      "notes": "any additional context"
    }
  ],
  "stats": {
    "total": 0,
    "hot": 0,
    "warm": 0,
    "cold": 0,
    "converted": 0
  }
}
```

---

## metrics/

### instagram/YYYY-MM.json

```json
{
  "date": "YYYY-MM",
  "followers": 1234,
  "followers_delta": +42,
  "posts": 14,
  "total_views": 50000,
  "avg_engagement_rate": 3.2,
  "top_post": {
    "url": "https://instagram.com/p/...",
    "views": 15000,
    "likes": 500
  },
  "leads_generated": 12,
  "notes": "any notable events"
}
```

### tiktok/YYYY-MM.json

Same structure as Instagram.

---

## preferences/

### brand-voice.md

See `references/industry-voices.md` — the agent loads this to determine tone per campaign.

### posting-schedule.md

```markdown
# Posting Schedule

## Optimal Times (SGT)
- Instagram: 12:00 PM, 7:00 PM, 9:00 PM
- TikTok: 1:00 PM, 7:00 PM, 10:00 PM

## Frequency
- Minimum: 1 post per platform per day
- Target: 2-3 posts per platform per day
- Video posts: at least 3x per week

## Platform-Specific
- Instagram: Mix of feed posts, reels, stories
- TikTok: Short-form video priority, trending sounds

## Current Week Plan
| Day | Instagram | TikTok |
|-----|----------|--------|
| Mon | [content] | [content] |
| Tue | ... | ... |
```

---

## reports/

### weekly/YYYY-WXX.md

```markdown
# Weekly Report — Week XX (YYYY)

## Period: [Start Date] → [End Date]

## Content Published
- Total: X posts
- Instagram: X | TikTok: X

## Performance Summary
| Platform | Views | Engagement | Followers |
|----------|-------|------------|-----------|
| Instagram | X | X% | +/-X |
| TikTok | X | X% | +/-X |

## Top Performer
[Content]: [url] — [reason it worked]

## Lead Generation
- New leads: X (Hot: X, Warm: X, Cold: X)
- Converted: X

## What Worked
1. [insight]
2. [insight]

## What Didn't Work
1. [insight]
2. [insight]

## Agent Self-Assessment
[strengths, weaknesses, adjustments made]

## Next Week's Plan
1. [priority]
2. [priority]

## Recommended Actions for Owner
[anything that needs owner input or approval]
```

### monthly/YYYY-MM.md

```markdown
# Monthly Report — [Month YYYY]

## KPIs vs Goals
| Goal | Target | Actual | Status |
|------|--------|--------|--------|
| Followers growth | X | X | ✅/❌ |
| Content posted | X | X | ✅/❌ |
| Leads generated | X | X | ✅/❌ |

## Platform Performance
[Same as weekly but aggregated]

## Campaign Performance
[Per-campaign breakdown]

## Agent Self-Assessment
[Full month review — what improved, what needs change]

## Skill Audit
- Active skills: [list]
- Gaps identified: [list]
- Recommended new skills: [list]

## Owner Recommendations
[strategic recommendations for next month]
```