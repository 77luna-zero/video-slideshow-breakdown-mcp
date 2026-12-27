# AI Media & Document Suite — Remote MCP Server, Apify API & Agent Skill

[![Apify Store](https://img.shields.io/badge/Apify_Store-3_Live_Tools-00A859?logo=apify)](https://apify.com/engraved_moonstone7)
[![MCP Remote](https://img.shields.io/badge/MCP-Remote_HTTP_Suite-4F46E5)](https://mcp.apify.com/?tools=engraved_moonstone7/video-slideshow-breakdown-ai,engraved_moonstone7/audio-podcast-transcriber-ai,engraved_moonstone7/pdf-invoice-ocr-ai)
[![Video & Slideshow Breakdown AI MCP connector](https://glama.ai/mcp/connectors/com.apify.mcp/video-and-slideshow-breakdown-ai/badges/score.svg)](https://glama.ai/mcp/connectors/com.apify.mcp/video-and-slideshow-breakdown-ai)
[![Agent Skill](https://img.shields.io/badge/Agent_Skill-Claude_%7C_Codex_%7C_Cursor-111827)](./skills/ai-media-doc-suite/SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

One **Remote Model Context Protocol (MCP)** endpoint, **Pay-Per-Event Apify API**, and cross-agent **Agent Skill (`SKILL.md`)** giving **Claude Code, OpenAI Codex, Cursor, Windsurf, Antigravity, and n8n** three production-grade multimodal tools—zero local FFmpeg, GPU, or third-party AI API keys required.

> **All-in-One Remote MCP Endpoint (all 3 tools in one connection):**  
> `https://mcp.apify.com/?tools=engraved_moonstone7/video-slideshow-breakdown-ai,engraved_moonstone7/audio-podcast-transcriber-ai,engraved_moonstone7/pdf-invoice-ocr-ai`

---

## Included Tools (3 Production Actors)

| Tool | Apify Store | Best For | Transparent PPE Pricing |
|---|---|---|---|
| **1. Video & Slideshow Breakdown AI** | [`engraved_moonstone7/video-slideshow-breakdown-ai`](https://apify.com/engraved_moonstone7/video-slideshow-breakdown-ai) | TikTok videos & **TikTok `/photo/` slideshows**, YouTube Shorts, Instagram Reels → viral hook score, measured FFmpeg cut pacing, shot list, multilingual OCR & product rewrite script | `$0.025`/item (up to 90s or full slideshow), `+$0.010` rewrite |
| **2. Audio & Podcast Transcriber AI** | [`engraved_moonstone7/audio-podcast-transcriber-ai`](https://apify.com/engraved_moonstone7/audio-podcast-transcriber-ai) | YouTube/Shorts (`$0` proxy), TikTok, Reels, Podcast RSS & MP3/MP4/WAV (up to 2h via 10-min parallel chunking) → timestamped JSON, SRT/VTT, speaker diarization, translation & AI chapters | `$0.009`/min, `+$0.003`/min diarization, `+$0.010` summary |
| **3. PDF, Invoice & Document AI OCR** | [`engraved_moonstone7/pdf-invoice-ocr-ai`](https://apify.com/engraved_moonstone7/pdf-invoice-ocr-ai) | Scanned PDFs (up to 50 pages), invoices, receipts, contracts & PNG/JPG/WEBP → clean GitHub-Flavored Markdown tables, RAG chunks & structured `invoice_receipt` / `custom_fields` JSON | `$0.008`/page, `+$0.010`/doc structured JSON |

**Strict `$0` Charge on Errors:** Invalid, private, deleted, password-protected, or over-limit inputs return clean structured error rows at `$0` processing cost across all 3 tools.

---

## Option 1: Connect via Remote MCP (Zero Local Install)

### Claude Code
```bash
claude mcp add --transport http ai-media-doc-suite "https://mcp.apify.com/?tools=engraved_moonstone7/video-slideshow-breakdown-ai,engraved_moonstone7/audio-podcast-transcriber-ai,engraved_moonstone7/pdf-invoice-ocr-ai"
```

### OpenAI Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.ai_media_doc_suite]
url = "https://mcp.apify.com/?tools=engraved_moonstone7/video-slideshow-breakdown-ai,engraved_moonstone7/audio-podcast-transcriber-ai,engraved_moonstone7/pdf-invoice-ocr-ai"
```

### Cursor / Claude Desktop / Windsurf / Antigravity (`mcp.json`)
```json
{
  "mcpServers": {
    "ai-media-doc-suite": {
      "url": "https://mcp.apify.com/?tools=engraved_moonstone7/video-slideshow-breakdown-ai,engraved_moonstone7/audio-podcast-transcriber-ai,engraved_moonstone7/pdf-invoice-ocr-ai"
    }
  }
}
```

> Authentication is handled through Apify's hosted MCP gateway (`mcp.apify.com`) using your own Apify account—no local Docker container, FFmpeg install, or extra AI keys needed.

---

## Option 2: Install as a Cross-Agent Skill (`SKILL.md`)

Works with **OpenAI Codex, Claude Code, Cursor, Antigravity**, and any `SKILL.md`-compatible agent:

```bash
npx skills add 77luna-zero/video-slideshow-breakdown-mcp
```

Or read the skill definition directly: [`skills/ai-media-doc-suite/SKILL.md`](./skills/ai-media-doc-suite/SKILL.md).

---

## Option 3: Direct HTTP API / n8n / Make Integration

### 1. Breakdown a TikTok Photo Slideshow or YouTube Short
```bash
curl -X POST "https://api.apify.com/v2/acts/engraved_moonstone7~video-slideshow-breakdown-ai/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["https://www.youtube.com/shorts/dQw4w9WgXcQ"],
    "targetProduct": "Zero-sugar electrolyte packets for remote workers",
    "outputLanguage": "English",
    "modelTier": "fast"
  }'
```

### 2. Transcribe Audio / Video / Podcast RSS
```bash
curl -X POST "https://api.apify.com/v2/acts/engraved_moonstone7~audio-podcast-transcriber-ai/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["https://www.youtube.com/shorts/dQw4w9WgXcQ"],
    "enableDiarization": true,
    "enableSummary": true
  }'
```

### 3. Extract Invoice PDF to Structured JSON & Clean Markdown Tables
```bash
curl -X POST "https://api.apify.com/v2/acts/engraved_moonstone7~pdf-invoice-ocr-ai/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["https://raw.githubusercontent.com/77luna-zero/video-slideshow-breakdown-mcp/main/samples/sample_invoice.pdf"],
    "extractionMode": "invoice_receipt"
  }'
```

---

## Individual Remote MCP Endpoints

- **Video & Slideshow Breakdown AI:** `https://mcp.apify.com/?tools=engraved_moonstone7/video-slideshow-breakdown-ai`
- **Audio & Podcast Transcriber AI:** `https://mcp.apify.com/?tools=engraved_moonstone7/audio-podcast-transcriber-ai`
- **PDF, Invoice & Document AI OCR:** `https://mcp.apify.com/?tools=engraved_moonstone7/pdf-invoice-ocr-ai`
