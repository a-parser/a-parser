# A-Parser

**High-performance self-hosted web scraping, search, and data extraction platform** with **110+ built-in scrapers**, native **MCP v2** for AI agents, **REST API v2**, CLI, n8n node, and official SDKs in 9 languages — running on your own infrastructure with zero per-call cloud scraping fees.

[Website](https://a-parser.com/en/) · [Documentation](https://a-parser.com/docs/en) · [API v2](https://a-parser.com/docs/en/api/overview) · [MCP v2](https://a-parser.com/docs/en/api/mcp) · [Live Scraper Status](https://status.a-parser.com/)

---

## AI Agents, MCP & Automation

| Repository | Description |
| --- | --- |
| [`a-parser/skills`](https://github.com/a-parser/skills) | Official **Agent Skills** catalog (`npx skills add a-parser/skills`) for Claude Code, Cursor, Codex, and compatible agents — web search, clean-text scraping, native Reddit, multi-engine AI comparison, and deep research over MCP v2 |
| [`a-parser/mcp-server`](https://github.com/a-parser/mcp-server) | Official **MCP (Model Context Protocol)** stdio-to-HTTP bridge (`@a-parser/mcp-server`, 41 tools) for A-Parser's built-in `/mcp` endpoint |
| [`a-parser/n8n-nodes-a-parser`](https://github.com/a-parser/n8n-nodes-a-parser) | Official **n8n Community Node** to automate 110+ scrapers in visual workflows |
| [`a-parser/cli`](https://github.com/a-parser/cli) | Official **Command-Line Interface** for A-Parser API v2 |
| [`a-parser/api-spec`](https://github.com/a-parser/api-spec) | Official **OpenAPI 3.1 specification** and Postman collection for API v2 |

## Official API v2 SDKs

| Language | Repository | Notes |
| --- | --- | --- |
| **TypeScript / Node.js** | [`a-parser/api-nodejs`](https://github.com/a-parser/api-nodejs) | Typed ESM/CJS client (`a-parser-client`) |
| **Python** | [`a-parser/api-python`](https://github.com/a-parser/api-python) | Sync & async client (`a-parser`) |
| **Go** | [`a-parser/api-go`](https://github.com/a-parser/api-go) | Zero-dependency Go module |
| **PHP** | [`a-parser/api-php`](https://github.com/a-parser/api-php) | Composer package (`a-parser/api-php`) |
| **Rust** | [`a-parser/api-rust`](https://github.com/a-parser/api-rust) | Async typed crate (`a-parser`) |
| **C# / .NET** | [`a-parser/api-csharp`](https://github.com/a-parser/api-csharp) | Typed async .NET client (`AParser`) |
| **Java** | [`a-parser/api-java`](https://github.com/a-parser/api-java) | Java SDK (`com.a-parser:a-parser-client`) |
| **Ruby** | [`a-parser/api-ruby`](https://github.com/a-parser/api-ruby) | Zero-dependency gem (`a_parser`) |
| **Perl** | [`a-parser/api-perl`](https://github.com/a-parser/api-perl) | Perl client (`WWW::AParser`) |

## Quick Start with MCP v2 & Agent Skills

```bash
# Connect your MCP client to your A-Parser server
claude mcp add --transport http aparser https://your-aparser-host/mcp \
  --header "Authorization: Bearer YOUR_API_PASSWORD"

# Install the official A-Parser Agent Skills
npx skills add a-parser/skills
```

See the [English Documentation](https://a-parser.com/docs/en) and [MCP Guide](https://a-parser.com/docs/en/api/mcp) for full setup instructions.
