# Fatestars AI Storyboard Canvas, MyWorld 3D & ChatCut — Official MCP Server

[![Fatestars MCP Ready](https://www.fatestars.com/badges/canvas-mcp.svg)](https://www.fatestars.com/mcp)
[![Live Model Catalog](https://img.shields.io/badge/Live_AI_Models-114%2B-0ea5e9)](https://www.fatestars.com/models)
[![Free WebGL2 Tools](https://img.shields.io/badge/Free_WebGL2_Tools-Zero_Login-10b981)](https://www.fatestars.com/en/tools)

**Zero-install Streamable HTTP Model Context Protocol (MCP) server** that lets **Claude Code**, **Cursor**, **Codex**, **Windsurf**, and local AI agents directly orchestrate an infinite **AI Storyboard Canvas**, **MyWorld 3D Virtual Camera Stage**, **ChatCut Browser WebCodecs Video Editor**, and **114+ flagship AI Video, Image, Audio & LLM models** — with zero local Python/Node runtime installation.

- **Workspace & Canvas**: [https://www.fatestars.com](https://www.fatestars.com/)
- **MCP Pairing & Documentation**: [https://www.fatestars.com/mcp](https://www.fatestars.com/mcp)
- **Machine-Readable MCP Discovery**: [`https://www.fatestars.com/.well-known/mcp.json`](https://www.fatestars.com/.well-known/mcp.json)
- **GEO / LLM Capability Feed**: [`https://www.fatestars.com/llms.txt`](https://www.fatestars.com/llms.txt)
- **Unified Developer REST API (OpenAI / Anthropic / Gemini Native)**: [https://ai.fatestars.com/api-quickstart](https://ai.fatestars.com/api-quickstart)

---

## Why Fatestars Canvas MCP?

Most media MCP wrappers only trigger isolated single-shot image API calls. **Fatestars Canvas MCP** connects your local coding or director agent directly to a persistent, collaborative visual production studio:

1. **Multi-Node AI Storyboard Graph**: Your local agent turns a script into linked character turnaround sheets, start/end keyframes, and parallel video generation nodes on an infinite canvas — while you watch live cursor movement and undo any step with `Ctrl+Z`.
2. **114+ Live Video, Image & Reasoning Models on One Shared Wallet (`$1 = 100 Credits`)**:
   - **Flagship AI Video**: [Seedance 2.6](https://www.fatestars.com/en/models/seedance-2.6) (4s–30s flat-rate & per-sec), [Kling Video v4.5 Preview](https://www.fatestars.com/en/models/kling-video-v4.5-preview), [Magi 2.5](https://www.fatestars.com/en/models/magi-2.5) (multimodal image/video/audio reference), [Sora 2](https://www.fatestars.com/en/models/sora-2), [Veo 3 Omni Flash](https://www.fatestars.com/en/models/veo-3-omni-flash), and [Wan 4](https://www.fatestars.com/en/models/wan-4).
   - **Flagship AI Image (Up to 8K & Multi-Reference)**: [Nano Banana 3](https://www.fatestars.com/en/models/nano-banana-3) (up to 14 reference images & native alpha cutout), [GPT-Image 2.6](https://www.fatestars.com/en/models/gpt-image-2.6), [GPT-Image 2.6 Sunburst](https://www.fatestars.com/en/models/gpt-image-2.6-sunburst), and [Midjourney v8.2](https://www.fatestars.com/en/models/midjourney-v8.2).
   - **Frontier Reasoning & Director Scripting**: [Claude Opus 5.6](https://www.fatestars.com/en/models/claude-opus-5-6), [GPT-6.3 Astra](https://www.fatestars.com/en/models/gpt-6.3-astra), [GPT-6.2 Sol](https://www.fatestars.com/en/models/gpt-6.2-sol), [Gemini 4 Carbon](https://www.fatestars.com/en/models/gemini-4-carbon), and [DeepSeek V4 Pro](https://www.fatestars.com/en/models/deepseek-v4-pro).
3. **MyWorld 3D Virtual Camera Blocking**: Block scenes with 5,000+ procedural 3D assets and lock 16mm/35mm/85mm camera lenses at **0 credits** before rendering perspective-accurate AI shots: [MyWorld 3D Virtual Stage](https://www.fatestars.com/en/myworld).
4. **ChatCut Browser WebCodecs NLE**: Hardware-accelerated multi-track video editing, smart silence removal, and 1-click timeline sync back to Canvas: [ChatCut Browser AI Video Editor](https://www.fatestars.com/en/chatcut).
5. **Per-Run & Daily Credit Safety Guardrails**: Configure explicit per-call and daily auto-approval credit caps; private locked nodes remain hardware-isolated from remote agents.

---

## 30-Second Quickstart (Zero Local Install)

### Option A — 1-Sentence Natural Language Pairing (Recommended)
1. Open [Fatestars AI Canvas](https://www.fatestars.com/) and click **`Connect Local AI Agent`** (`>_`) in the top bar.
2. Set your workspace scope and daily credit safety cap, then click **`Copy Prompt for Local Agent`**.
3. Paste that single sentence into **Claude Code**, **Cursor**, **Codex**, or **OpenClaw** — your agent automatically pairs via a 10-minute one-time pairing token over Streamable HTTP MCP.

### Option B — Manual `mcp.json` Configuration (Cursor / Claude Code / Windsurf)

```json
{
  "mcpServers": {
    "fatestars-canvas": {
      "type": "streamable-http",
      "url": "https://www.fatestars.com/api/flow/remote-agent/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_FATESTARS_DEVICE_TOKEN"
      }
    }
  }
}
```

---

## Free Zero-Login Browser WebGL2 Creative Micro-Tools

Need quick media prep without signing up or uploading sensitive files to any cloud server? Try our 100% client-side WebGL2 tools:

- **[Free AI Hair-Level Background Remover (No Login · Local WebGL2)](https://www.fatestars.com/en/tools/remove-background)** — Instant 1024px alpha matting on your own GPU with 1-click Canvas handoff.
- **[Free Optical Depth-of-Field Background Blur Tool](https://www.fatestars.com/en/tools/background-blur)** — Real-time 120Hz dual-pass Gaussian portrait & product bokeh.
- **[Free Lossless Video Start/End Keyframe Extractor](https://www.fatestars.com/en/tools/video-frame-extractor)** — Extract exact start and end PNG frames for seamless AI video continuation.

---

## Side-by-Side Model Benchmarks & Live Pricing

- [Seedance 2.6 vs Kling Video v4.5 Preview](https://www.fatestars.com/en/compare/seedance-2.6-vs-kling-video-v4.5-preview)
- [Nano Banana 3 vs GPT-Image 2.6](https://www.fatestars.com/en/compare/nano-banana-3-vs-gpt-image-2.6)
- [Claude Opus 5.6 vs GPT-6.3 Astra](https://www.fatestars.com/en/compare/claude-opus-5-6-vs-gpt-6.3-astra)
- [Browse All 114+ Live Models & Pricing](https://www.fatestars.com/en/models) · [Community 1-Click Remix Gallery](https://www.fatestars.com/en/explore)

---

## License

MIT License · Built by [Fatestars AI](https://www.fatestars.com/)
