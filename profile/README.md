# 🤖 tylerscomic-lab — AI MCP Servers

Building AI tools that work natively inside **Claude**, **Cursor**, **Windsurf**, and any [MCP](https://modelcontextprotocol.io)-compatible AI client.

All servers are live on **[MCPize marketplace](https://mcpize.com)** — no local setup required.

---

## 🛠 MCP Server Suite (13 Tools)

### Content Creation
| Server | Description | Marketplace |
|--------|-------------|-------------|
| [seo-content-mcp](https://github.com/tylerscomic-lab/seo-content-mcp) | SEO articles, content optimization, meta tags, keyword research | [mcpize.com/mcp/seo-content-mcp](https://mcpize.com/mcp/seo-content-mcp) |
| [newsletter-mcp](https://github.com/tylerscomic-lab/newsletter-mcp) | Email newsletters, drip sequences, A/B subject lines | [mcpize.com/mcp/newsletter-mcp](https://mcpize.com/mcp/newsletter-mcp) |
| [launch-kit-mcp](https://github.com/tylerscomic-lab/launch-kit-mcp) | Product Hunt posts, landing pages, launch emails, GTM strategy | [mcpize.com/mcp/launch-kit-mcp](https://mcpize.com/mcp/launch-kit-mcp) |

### Sales & Outreach
| Server | Description | Marketplace |
|--------|-------------|-------------|
| [cold-outreach-mcp](https://github.com/tylerscomic-lab/cold-outreach-mcp) | Personalized prospecting emails, sequences, LinkedIn messages | [mcpize.com/mcp/cold-outreach-mcp](https://mcpize.com/mcp/cold-outreach-mcp) |
| [competitor-intel-mcp](https://github.com/tylerscomic-lab/competitor-intel-mcp) | Competitor analysis, market gaps, battle cards, positioning | [mcpize.com/mcp/competitor-intel-mcp](https://mcpize.com/mcp/competitor-intel-mcp) |
| [ai-humanizer-mcp](https://github.com/tylerscomic-lab/ai-humanizer-mcp) | Transform AI text to natural human writing | [mcpize.com/mcp/ai-humanizer-mcp](https://mcpize.com/mcp/ai-humanizer-mcp) |

### HR & Operations
| Server | Description | Marketplace |
|--------|-------------|-------------|
| [resume-mcp](https://github.com/tylerscomic-lab/resume-mcp) | Resume bullets, cover letters, LinkedIn optimization, interview prep | [mcpize.com/mcp/resume-mcp](https://mcpize.com/mcp/resume-mcp) |
| [support-mcp](https://github.com/tylerscomic-lab/support-mcp) | FAQ generation, support responses, knowledge base articles | [mcpize.com/mcp/support-mcp](https://mcpize.com/mcp/support-mcp) |
| [reddit-mcp](https://github.com/tylerscomic-lab/reddit-mcp) | Reddit posts, comment replies, AMA answers, subreddit research | [mcpize.com/mcp/reddit-mcp](https://mcpize.com/mcp/reddit-mcp) |

### Developer Tools
| Server | Description | Marketplace |
|--------|-------------|-------------|
| [mock-data-mcp](https://github.com/tylerscomic-lab/mock-data-mcp) | Realistic test data generation (users, products, transactions) | [mcpize.com/mcp/mock-data-mcp](https://mcpize.com/mcp/mock-data-mcp) |
| [git-changelog-mcp](https://github.com/tylerscomic-lab/git-changelog-mcp) | Auto-generate changelogs from git commit history | [mcpize.com/mcp/git-changelog-mcp](https://mcpize.com/mcp/git-changelog-mcp) |
| [validator-mcp](https://github.com/tylerscomic-lab/validator-mcp) | SaaS idea validation with market research and competitive analysis | [mcpize.com/mcp/saas-validator-mcp](https://mcpize.com/mcp/saas-validator-mcp) |

### Finance & Trading
| Server | Description | Marketplace |
|--------|-------------|-------------|
| [futures-calc-mcp](https://github.com/tylerscomic-lab/futures-calc-mcp) | Futures P&L, options Greeks, position sizing, margin calculations | [mcpize.com/mcp/futures-calc-mcp](https://mcpize.com/mcp/futures-calc-mcp) |

---

## ⚡ Quick Start

All servers work immediately via MCPize gateway — no deployment needed.

Get an API key at [mcpize.com](https://mcpize.com) and add to your Claude config:

```json
{
  "mcpServers": {
    "seo-content": {
      "url": "https://seo-content-mcp.mcpize.run/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

---

## 🛠 Tech Stack

- **Runtime:** TypeScript / Node.js
- **AI Inference:** [Groq](https://groq.com) — Llama 3.3 70B Versatile
- **Protocol:** [Model Context Protocol](https://modelcontextprotocol.io) (MCP)
- **Hosting:** [MCPize](https://mcpize.com)
- **Also on:** [Smithery.ai](https://smithery.ai) (namespace: tylerscomic)

---

## 💰 Pricing

All servers available on MCPize:
- **Free:** 20 requests/day
- **Pro:** $9.99/month — unlimited requests
