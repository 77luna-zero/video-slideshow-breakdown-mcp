---
name: ai-media-doc-suite
description: Analyze TikTok videos and photo slideshows, YouTube Shorts, Instagram Reels, transcribe long audio/podcasts with SRT and speaker diarization, and run multimodal AI OCR on scanned PDFs, invoices, receipts, and tables into clean Markdown and structured JSON via hosted Apify Actors / Remote MCP.
---

# AI Media & Document Suite (Apify Remote MCP & REST API)

Use this skill when the user asks to:
1. **Break down short-form videos or TikTok `/photo/` slideshows** (viral hooks, FFmpeg cut pacing, shot lists, multilingual on-screen OCR, ad intent, or product rewrite scripts).
2. **Transcribe audio, video, or podcast RSS feeds** (YouTube, TikTok, Reels, MP3/MP4/M4A/WAV up to 2 hours) into timestamped JSON, SRT/VTT subtitles, speaker diarization, translation, or AI chapter summaries.
3. **Convert scanned PDFs, invoices, receipts, contracts, or images (PNG/JPG/WEBP)** into clean GitHub-Flavored Markdown tables, RAG page chunks, or structured invoice/custom-field JSON.

Do **not** use this skill for general web page scraping (HTML sites) or local-only offline text files that do not require multimodal vision/audio processing.

---

## Tool Selection Matrix

| User Goal | Apify Actor ID | Core Cost (Pay-Per-Event) |
|---|---|---|
| Viral hook breakdown, shot list, TikTok `/photo/` slideshow OCR, or rewrite script | `engraved_moonstone7/video-slideshow-breakdown-ai` | `$0.025`/item (90s or slideshow), `+$0.010` rewrite |
| Full verbatim transcript, SRT/VTT subtitles, speaker labels, podcast RSS, or summary | `engraved_moonstone7/audio-podcast-transcriber-ai` | `$0.009`/min, `+$0.003`/min speakers, `+$0.010` summary |
| Scanned PDF / image OCR to Markdown tables, invoice JSON, or custom contract fields | `engraved_moonstone7/pdf-invoice-ocr-ai` | `$0.008`/page, `+$0.010`/doc structured JSON |

All three Actors enforce strict **`$0` charge on errors** (invalid, private, deleted, encrypted, or over-limit inputs).

---

## Preferred Invocation: Remote MCP

If the `ai-media-doc-suite` Remote MCP server is connected (`https://mcp.apify.com/?tools=engraved_moonstone7/video-slideshow-breakdown-ai,engraved_moonstone7/audio-podcast-transcriber-ai,engraved_moonstone7/pdf-invoice-ocr-ai`), invoke the matching Actor tool directly.

### Quick Setup for Agents

- **OpenAI Codex (`~/.codex/config.toml`)**:
  ```toml
  [mcp_servers.ai_media_doc_suite]
  url = "https://mcp.apify.com/?tools=engraved_moonstone7/video-slideshow-breakdown-ai,engraved_moonstone7/audio-podcast-transcriber-ai,engraved_moonstone7/pdf-invoice-ocr-ai"
  ```
- **Claude Code**:
  ```bash
  claude mcp add --transport http ai-media-doc-suite "https://mcp.apify.com/?tools=engraved_moonstone7/video-slideshow-breakdown-ai,engraved_moonstone7/audio-podcast-transcriber-ai,engraved_moonstone7/pdf-invoice-ocr-ai"
  ```

---

## Fallback Invocation: Direct Apify REST API (Requires `APIFY_TOKEN`)

Always read `APIFY_TOKEN` from the user's environment; never hardcode or print tokens.

### 1. Video & Slideshow Breakdown
```bash
curl -sS -X POST "https://api.apify.com/v2/acts/engraved_moonstone7~video-slideshow-breakdown-ai/run-sync-get-dataset-items?token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["<VIDEO_OR_TIKTOK_PHOTO_URL>"],
    "outputLanguage": "English",
    "modelTier": "fast"
  }'
```
Add `"targetProduct": "<product pitch>"` only when the user explicitly wants a rewrite script (`+$0.010`).

### 2. Audio & Podcast Transcription
```bash
curl -sS -X POST "https://api.apify.com/v2/acts/engraved_moonstone7~audio-podcast-transcriber-ai/run-sync-get-dataset-items?token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["<YOUTUBE_OR_AUDIO_OR_RSS_URL>"],
    "enableDiarization": false,
    "enableSummary": true
  }'
```
Enable `enableDiarization: true` when speaker labels are requested (`+$0.003/min`), or set `translateTo` for translation (`+$0.002/min`).

### 3. PDF, Invoice & Document AI OCR
```bash
curl -sS -X POST "https://api.apify.com/v2/acts/engraved_moonstone7~pdf-invoice-ocr-ai/run-sync-get-dataset-items?token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["<PUBLIC_PDF_OR_IMAGE_URL>"],
    "extractionMode": "markdown"
  }'
```
Set `"extractionMode": "invoice_receipt"` for invoices/receipts (`+$0.010`), or `"custom_fields"` with `"customFields": ["Field A", "Field B"]` for contracts/forms (`+$0.010`).
