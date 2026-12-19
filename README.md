# TalkPix Claude Skill (`talkpix-claude-skill`)

An open-source (MIT) Claude Code & Agent skill for generating AI videos, talking photos, product video ads, voice clones, lip-sync fixes, and 4K upscales through [TalkPix](https://www.talkpix.ai/) via its remote OAuth 2.1 MCP server or REST API.

## Why Use This Skill

- **14 native-audio AI video models** on one pay-as-you-go balance (no monthly subscription, credits never expire): Veo 3.1 (Lite 2 cr/s, Fast 4 cr/s, Quality 13 cr/s), Kling 4.0 (6/9 cr/s), Seedance 2.5 (5/10 cr/s), Seedance 1.5 Pro (1/3/5 cr/s), Hailuo 2.3 (2 cr/s), P-Video 2 Pro (1/2 cr/s).
- **10 AI studios + 3 post-production video tools:** Talking Photo, Product Video Ads (12 cr per 10s 720p ad), Product Photos (3 cr/image), Video Lip Sync (1 cr/s), AI Video Edit, and 4K Video Upscale.
- **Built-in cost discipline:** Teaches Claude to draft at 1–2 cr/sec first, match the right model to the shot type, and repair 90%-right clips with AI Video Edit or Video Lip Sync instead of re-rolling expensive flagship renders.

## Quick Setup (Remote OAuth 2.1 MCP)

### Claude Code CLI
```bash
claude mcp add --transport http talkpix https://www.talkpix.ai/api/mcp
```

### Claude Desktop / Web
Open **Customize → Connectors → Add → Add custom connector** and enter:
```text
https://www.talkpix.ai/api/mcp
```
Full setup guide: [https://www.talkpix.ai/claude](https://www.talkpix.ai/claude)

### REST API & SDKs
```bash
npm install talkpix
# or
pip install talkpix
```
API documentation: [https://www.talkpix.ai/developers](https://www.talkpix.ai/developers)

## Installing the Skill

Copy `skills/talkpix-video/SKILL.md` into your project's `.claude/skills/talkpix-video/SKILL.md` (or `~/.claude/skills/talkpix-video/SKILL.md`).

## Links
- [TalkPix AI Video Studio](https://www.talkpix.ai/create/ai-video)
- [Pay-Once Credit Packs](https://www.talkpix.ai/pricing)
- [Veo 3.1 vs. Kling 4.0 vs. Seedance 2.5 Guide](https://www.talkpix.ai/blog/veo-3-1-vs-kling-4-0-vs-seedance-2-5)
- [42 Image-to-Video & Camera Movement Prompts](https://www.talkpix.ai/blog/image-to-video-and-camera-movement-prompts)
