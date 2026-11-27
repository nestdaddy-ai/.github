<p align="center">
  <a href="https://nestdaddy.com"><img src="https://nestdaddy.com/static/android-chrome-512x512.png?v=bird2" width="96" alt="NestDaddy"></a>
</p>

<h1 align="center">NestDaddy</h1>

<p align="center"><b>Give your AI today's internet.</b><br>
Live web search, real-time news and long-term memory for AI agents, from our own search index.</p>

<p align="center">
  <a href="https://nestdaddy.com/serp-api">Search &amp; News API</a> ·
  <a href="https://nestdaddy.com/mcp">MCP server</a> ·
  <a href="https://nestdaddy.com/memory">Memory</a> ·
  <a href="https://nestdaddy.com/apis">Docs</a>
</p>

---

### Free and open source

| Project | What it does |
|---|---|
| [n8n-nodes-nestdaddy](https://github.com/nestdaddy-ai/n8n-nodes-nestdaddy) | n8n node: live web search, news search and page text for workflows and AI Agent nodes. |
| [memorypass](https://github.com/nestdaddy-ai/memorypass) | Take your AI memory with you: import your ChatGPT, Claude and Gemini history, keep it local, and let any MCP app know you. `pipx install memorypass`. |
| [mcp-tripwire](https://github.com/nestdaddy-ai/mcp-tripwire) | Know when an MCP server silently changes the tools your AI agent trusts. `pip install mcp-tripwire`, runs locally and in CI. |
| [ollama-web-search](https://github.com/nestdaddy-ai/ollama-web-search) | Give a local LLM live web search, news search and page reading. |
| [news-digest-bot](https://github.com/nestdaddy-ai/news-digest-bot) | A daily world, tech and markets news digest in a few lines of Python. |
| [nestdaddy-examples](https://github.com/nestdaddy-ai/nestdaddy-examples) | Copy-paste examples for web search, news feeds, RAG and agents. |

### Works with

| Framework | Integration |
|---|---|
| LangChain | [`pip install langchain-nestdaddy`](https://github.com/nestdaddy-ai/langchain-nestdaddy) |
| Dify | [NestDaddy plugin](https://github.com/nestdaddy-ai/dify-nestdaddy) in the Dify Marketplace |
| WordPress | [NestDaddy News](https://wordpress.org/plugins/nestdaddy-news/) plugin |
| Claude, Cursor, Windsurf, VS Code | Hosted [MCP server](https://nestdaddy.com/mcp) |
| Any AI app | [One memory for every AI](https://github.com/nestdaddy-ai/nestdaddy-memory) over MCP |

### Quick start

```bash
curl "https://nestdaddy.com/api/v1/search?q=latest+ai+news&limit=5" \
  -H "X-API-Key: $NESTDADDY_API_KEY"
```

Plans start at $5 a month with a 7-day free trial. [Get a key](https://nestdaddy.com/serp-api).
