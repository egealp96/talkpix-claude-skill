---
name: talkpix-video
description: Generate AI videos, talking photos, product video ads, lip-sync fixes, and 4K upscales via the TalkPix remote OAuth 2.1 MCP server or REST API with cost-aware model selection.
---

# TalkPix Video & Media Generation Skill

Use this skill when the user asks to generate AI videos, animate product or portrait photos, create e-commerce video ads, fix lip-sync, edit existing AI clips, or upscale 720p clips to 4K via TalkPix (`https://www.talkpix.ai/api/mcp`).

## 1. Cost-Aware Model Selection Rules

Always estimate credit cost before triggering paid renders. TalkPix uses non-expiring pay-as-you-go credits (Mini $5 / 50 cr up to Agency $200 / 3,800 cr; failed renders auto-refund).

| Shot Type / Goal | Recommended Studio / Model | Credit Rate |
|---|---|---|
| Fast draft / framing test | Seedance 1.5 Pro or Veo 3.1 Lite / Hailuo 2.3 | 1–2 cr/sec |
| Spoken dialogue / tight foley SFX | Veo 3.1 Fast | 4 cr/sec |
| Stylized tabletop / camera sweeps | Seedance 2.5 (720p / 1080p) | 5 / 10 cr/sec |
| Human movement, hands, lifestyle | Kling 4.0 (720p / 1080p) | 6 / 9 cr/sec |
| Final hero commercial shot | Veo 3.1 Quality | 13 cr/sec |
| Product photo staging | Product Photos (`/create/product-photo`) | 3 cr/image |
| 10-second e-commerce product ad | Product Video Ads (`/create/product-ad`) | 12 cr (2 compose + 1 cr/s 720p) |
| Portrait speech animation | Talking Photo (`/create`) | 1 cr/s (720p) / 2 cr/s (1080p) |
| Fix mispronounced dialogue / dub | Video Lip Sync (`/create/video-lip-sync`) | 1 cr/s (up to 60s, up to 200 MB) |
| Visual fix without re-rolling | AI Video Edit (`/create/ai-video-edit`) | Per edit |
| Final 4K sharpness pass | Video Upscale (`/create/upscale`) | Per upscale |

## 2. Prompting Best Practices (Prevent Blur & Flicker)

1. Use the 4-part Image-to-Video formula: `[Subject Motion] + [Single Slow Camera Verb] + [Single Light Source] + [Audio/Pacing Cue]`.
2. Never stack multiple fast camera verbs in one 5-second clip.
3. Draft at 720p on a 1–2 cr/sec model first; upgrade only the winning prompt to flagship tiers or run a single pass in Video Upscale.
4. For mispronounced brand names on an otherwise great render, fix the dialogue with Video Lip Sync (1 cr/sec) instead of re-generating the whole clip.
