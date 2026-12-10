# Hugging Face Top Datasets Intelligence API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://huggingface.co/api/datasets?sort=downloads&direction=-1&limit=30` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/huggingface-trending-datasets
- **Apify Actor ID:** `furkan_orbeyi/huggingface-trending-datasets`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-huggingface-trending-datasets": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/huggingface-trending-datasets"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "_id": "69b0d60653fc22f5d5d3c07f",
  "id": "agibot-world/AgiBotWorld2026",
  "author": "agibot-world",
  "disabled": false,
  "gated": false,
  "lastModified": "2026-10-24T13:41:37.000Z",
  "likes": 108,
  "private": false,
  "sha": "95b159a10305a0385f369aba5d4b16242526d17b",
  "description": "\n\n\n\t\n\t\t\n\t\n\t\n\t\tAgiBot World 2026\n\t\n\nReal-World Embodied Intelligence Dataset\n\n\n\n\n\n\n\n\n\n\n\n\n\t\n\t\t\n\t\n\t\n\t\tOverview\n\t\n\nAs robotics research advances into real-world scenarios, the demand for authentic, high-quality data has become increasingly urgent. Following AGIBOT WORLD's \"ImageNet moment,\" we now release the AGIBOT WORLD 2026 dataset. Built upon massive real-world scenes, it systematically spans pivotal research directions in embodied intelligence, designed to power the next generation of… See the full description on the dataset page: https://huggingface.co/datasets/agibot-world/AgiBotWorld2026.",
  "downloads": 6114644,
  "tags": [
    "task_categories:robotics",
    "language:en",
    "license:cc-by-nc-sa-4.0",
    "size_categories:100K<n<1M",
    "format:imagefolder",
    "modality:image",
    "modality:video",
    "library:datasets",
    "library:mlcroissant",
    "library:lerobot",
    "region:us",
    "agibot",
    "imitation-learning",
    "embodied-ai",
    "lerobot",
    "real-world",
    "dual-arm"
  ],
  "createdAt": "2026-03-11T02:40:06.000Z",
  "key": "",
  "_sourceUrl": "https://huggingface.co/api/datasets?sort=downloads&direction=-1&limit=30",
  "_extractedAt": "2026-12-10T12:03:55.545Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~huggingface-trending-datasets/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
