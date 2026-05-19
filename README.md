# AI Video Asset Pipeline: Task Board → AI Video Generators → Shared Folder

Automatically generate video assets (b-roll, backgrounds, transitions) from your task board using **n8n** and AI video generators (**Runway**, **Kling**, **Pika**).

![n8n workflow](https://img.shields.io/badge/n8n-workflow-orange) ![AI Powered](https://img.shields.io/badge/AI-Powered-blue) ![license MIT](https://img.shields.io/badge/license-MIT-green)

## What It Does

This n8n workflow connects your project management tool to AI video generators, creating a fully automated asset production pipeline:

- **Notion/ClickUp Integration** — Reads asset requests from your task board with specs (type, style, duration, aspect ratio)
- **AI Prompt Engineering** — GPT-4o-mini generates optimized prompts for each video generation tool
- **Smart Tool Routing** — Automatically selects the best AI generator (Runway Gen-3, Kling, or Pika) based on the asset type
- **Auto-Delivery** — Downloads generated videos and uploads them to Google Drive shared folder
- **Status Updates** — Updates the Notion task status to "Asset Ready" and notifies the team on Slack

## How It Works

```
Webhook Trigger → Fetch Notion Tasks → Parse Requirements → AI Prompt Generator
→ Route to Best AI Tool → Call Video Generator API → Download Video
→ Upload to Google Drive → Update Notion Status + Slack Notification
```

1. **Webhook Trigger** — Receives a POST request to start the pipeline (or runs on a schedule)
2. **Fetch Notion Tasks** — Queries your Notion database for tasks with status "Ready for Assets"
3. **Parse Task Requirements** — Extracts asset type, style, duration, and aspect ratio from task properties
4. **AI Prompt Generator** — Uses GPT-4o-mini to create detailed video generation prompts optimized for each tool
5. **Smart Router** — Selects Runway, Kling, or Pika based on the AI's recommendation for each asset type
6. **Call Video Generator** — Sends the optimized prompt to the selected API
7. **Download & Upload** — Downloads the generated video and uploads to your Google Drive shared folder
8. **Notify** — Updates the Notion task status and sends a Slack message with a link to the asset

## Quick Start

### Prerequisites
- n8n installed (self-hosted or cloud)
- OpenAI API key
- At least one video generator API key (Runway / Kling / Pika)
- Notion API token
- Google Drive credentials
- Slack webhook (optional)

### Setup
1. **Import the workflow** — Open n8n, go to Workflows → Import from File, select `workflow.json`
2. **Configure credentials** — Add your OpenAI, Notion, video generator, and Google Drive credentials
3. **Set up Notion database** — Create a database with properties: Name, Asset Type, Description, Style, Duration, Aspect Ratio, Status, Asset URL
4. **Activate the workflow** — Toggle to Active

### Usage

```bash
curl -X POST https://your-n8n-instance.com/webhook/video-asset-request \
  -H "Content-Type: application/json" \
  -d '{"database_id": "your-notion-database-id", "status_filter": "Ready for Assets"}'
```

## Customization

- **Change AI Model** — Edit the AI Prompt Generator node to use gpt-4o for more creative prompts
- **Add More Generators** — Extend the routing logic for Sora, Luma, or other tools
- **Batch Processing** — The workflow processes each task in the Notion query, handling multiple assets per run
- **Schedule Trigger** — Replace the webhook with a Cron node to run automatically every hour

## License

MIT — free to use, modify, and share.

## Author

**Ivan Siyanko** — AI Automator
Website: [siyanko.com](https://siyanko.com) | GitHub: [@ivansiyanko](https://github.com/ivansiyanko)

---
Built with [n8n](https://n8n.io) — the workflow automation platform
