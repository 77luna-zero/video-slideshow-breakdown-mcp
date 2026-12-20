# Video & Slideshow Breakdown AI — Remote MCP Server & Apify API

[![Apify Store](https://img.shields.io/badge/Apify_Store-Try_Now-00A859?logo=apify)](https://apify.com/engraved_moonstone7/video-slideshow-breakdown-ai)
[![MCP Remote](https://img.shields.io/badge/MCP-Remote_HTTP-4F46E5)](https://mcp.apify.com/?tools=engraved_moonstone7/video-slideshow-breakdown-ai)
[![Video & Slideshow Breakdown AI MCP connector](https://glama.ai/mcp/connectors/com.apify.mcp/video-and-slideshow-breakdown-ai/badges/score.svg)](https://glama.ai/mcp/connectors/com.apify.mcp/video-and-slideshow-breakdown-ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Remote Model Context Protocol (MCP) server & pay-per-event API for breaking down **TikTok videos, TikTok Photo Slideshows (`/photo/`), YouTube Shorts, Instagram Reels, and direct MP4/image carousels** into structured creative briefs, measured FFmpeg cut pacing, chronological shot lists, and optional custom product rewrite scripts.

> **Hosted on Apify Store:** [https://apify.com/engraved_moonstone7/video-slideshow-breakdown-ai](https://apify.com/engraved_moonstone7/video-slideshow-breakdown-ai)  
> **Remote MCP Endpoint:** `https://mcp.apify.com?tools=engraved_moonstone7/video-slideshow-breakdown-ai`

---

## Why Use This MCP Server?

- **TikTok Photo Slideshows (`/photo/`) Supported:** Unlike video-only analyzers that fail on photo posts, automatically extracts every carousel slide in order, performs multilingual on-screen text OCR (including English, Chinese, Japanese, Spanish), and analyzes the slide-by-slide swipe hook & payoff.
- **Zero YouTube Proxy Fees:** Public YouTube & Shorts URLs are processed natively with `$0` residential proxy surcharge and ~10–15 second turnaround.
- **Measured FFmpeg Cut Pacing:** Real cut counts, `cutsPerMinute`, pacing labels (`fast` / `medium` / `slow`), and exact cut timestamps on downloaded videos.
- **Custom Product Rewrite Script (`targetProduct`):** Pass your own offer/product to clone the winning hook psychology and beat structure into a ready-to-shoot script.
- **Strict `$0` Charge on Errors:** Invalid, private, deleted, live, or over-limit URLs return clean error rows at `$0` analysis cost.

---

## Quick MCP Setup (Zero Local Install)

### Claude Code
```bash
claude mcp add --transport http video-breakdown "https://mcp.apify.com?tools=engraved_moonstone7/video-slideshow-breakdown-ai"
```

### Cursor / Claude Desktop / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "video-slideshow-breakdown-ai": {
      "url": "https://mcp.apify.com?tools=engraved_moonstone7/video-slideshow-breakdown-ai"
    }
  }
}
```

> Authentication is handled directly through Apify's hosted MCP gateway (`mcp.apify.com`) using your own Apify account—no local server, Docker container, or third-party AI API keys needed.

---

## Direct HTTP API / n8n / Make Integration

```bash
curl -X POST "https://api.apify.com/v2/acts/engraved_moonstone7~video-slideshow-breakdown-ai/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": [
      "https://www.youtube.com/shorts/dQw4w9WgXcQ",
      "https://www.tiktok.com/@creator/photo/7682492258666515726"
    ],
    "targetProduct": "Zero-sugar electrolyte packets for remote workers",
    "outputLanguage": "English",
    "modelTier": "fast"
  }'
```

---

## Key Output Fields

- `hookScore` (1–10), `hookType`, `openingHook`
- `measuredPacing` (FFmpeg duration, FPS, `totalCuts`, `cutsPerMinute`, `cutTimestampsSec`)
- `breakdown.shot_list` (timestamps or slide index, visuals, on-screen text, spoken line, beat role)
- `breakdown.products_and_ad_intent` (`direct_ad`, `ugc_sponsored`, `affiliate_soft_sell`, `organic_content`)
- `breakdown.reusable_script_template` & `breakdown.custom_rewrite_script`
- `llmBrief` (ready-to-paste Markdown creative brief for Notion / Slack / agents)

---

## Transparent Pay-Per-Event Pricing

| Event | Price | Description |
|---|---:|---|
| `video-breakdown` | `$0.025` | Per video (up to 90s) or complete photo slideshow (`fast` tier) |
| `extra-video-minute` | `$0.012` | Per started minute beyond 90s |
| `rewrite-script` | `$0.010` | Optional add-on when `targetProduct` rewrite is generated |
| `pro-model-upgrade` | `$0.035` | Optional per 90s block when choosing `modelTier = "pro"` |
| `residential-mb` | `$0.015` | Only if you explicitly enable Apify Residential Proxy |
| `apify-actor-start` | `$0.0005` | Once per run start |

Try it live on Apify Store: **[https://apify.com/engraved_moonstone7/video-slideshow-breakdown-ai](https://apify.com/engraved_moonstone7/video-slideshow-breakdown-ai)**
