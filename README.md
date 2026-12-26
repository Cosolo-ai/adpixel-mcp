# AdPixel — Blended ROAS & Ad Attribution MCP Server

> True blended ROAS vs. ad platform claims: compare ad spend and platform-reported revenue against real checkout sales, with client approval links before any budget change.

- **Endpoint:** `https://ad.loudpixel.ai/mcp` (Remote Streamable HTTP, OAuth 2.1 + PKCE `S256` + DCR/CIMD)
- **Website & Docs:** https://ad.loudpixel.ai/mcp · **Changelog:** https://ad.loudpixel.ai/changelog · **Privacy:** https://ad.loudpixel.ai/privacy · **Terms:** https://ad.loudpixel.ai/terms · **Support:** contact@loudpixel.ai
- **Publisher:** Prems AI Inc., Montréal, Québec, Canada

---

## One-click install

[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000)](cursor://anysphere.cursor-deeplink/mcp/install?name=adpixel&config=eyJ1cmwiOiJodHRwczovL2FkLmxvdWRwaXhlbC5haS9tY3AifQ==)
[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-007ACC)](vscode:mcp/install?%7B%22name%22%3A%22adpixel%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fad.loudpixel.ai%2Fmcp%22%7D)

## Install by client

### Claude Code
```bash
claude mcp add --transport http adpixel https://ad.loudpixel.ai/mcp
```

### Cursor / Claude Desktop / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "adpixel": {
      "url": "https://ad.loudpixel.ai/mcp"
    }
  }
}
```

### Gemini CLI
```bash
gemini extensions install https://github.com/Cosolo-ai/adpixel-mcp
```

## Safety & billing rules
- **Zero destructive tools:** `destructiveHint: false` on all verbs; Google Ads daily budget edits require explicit client approval on a signed page within daily caps.
- **Human-in-browser payments:** Stripe Checkout and Billing Portal links open in your browser (`who_pays: "human"`).

---

*This repository holds only the public MCP manifest and install documentation. AdPixel is proprietary SaaS operated by Prems AI Inc.; no application source code is published here.*
