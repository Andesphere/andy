# Andy

Andy is an AI agent for small businesses. It answers customers on WhatsApp, Instagram and your website, books appointments, sells from your catalog, and opens a ticket when a person needs to step in. You can take over any conversation at any time.

**Try it:** [andypartner.com](https://andypartner.com) · **Docs:** [docs.andypartner.com](https://docs.andypartner.com)

## Integrations

- **Encuadrado (Chile):** native API booking across up to 10 professionals per Sales Agent — real-time availability, direct appointment creation, Chilean RUT/comuna validation, and payment-link sharing over WhatsApp, Web Widget, and Instagram. [Landing (ES)](https://andypartner.com/solutions/chatbot-ia-encuadrado) · [Docs (ES)](https://docs.andypartner.com/encuadrado) · [Docs (EN)](https://docs.andypartner.com/en/encuadrado)
- **Google Calendar:** native availability checks, appointment booking, rescheduling, and cancellation from chat. [Docs (ES)](https://docs.andypartner.com/google-calendar) · [Docs (EN)](https://docs.andypartner.com/en/google-calendar)
- **Bsale (Chile & LatAm):** read-only catalog and stock sync so your agent quotes current products and availability.
- **Channels:** WhatsApp Business (Official API & Directo), Instagram DM, Facebook Messenger, TikTok Messaging, and embeddable Web Widget.

## Use Andy from Claude (MCP)

Andy has a hosted MCP server. Connect Claude, Claude Code, Codex, Cursor or any other MCP client, then run your workspace by chat: read customer conversations, configure Encuadrado or Google Calendar booking, approve posts and update what your agents know.

- **Server URL:** `https://app.andypartner.com/api/mcp` (Streamable HTTP). You sign in with your Andy account, so there is no API key to paste.
- **Needs:** an Andy workspace on the Pro Max plan.
- **Setup guide:** [andypartner.com/en/mcp](https://andypartner.com/en/mcp) · en español: [andypartner.com/mcp](https://andypartner.com/mcp)

The server is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.Andesphere/andy` and on [Glama](https://glama.ai/mcp/connectors/io.github.Andesphere/andy).

[![Andy MCP connector](https://glama.ai/mcp/connectors/io.github.Andesphere/andy/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Andesphere/andy)

## Status

We're open-sourcing Andy. The code is moving here from our private repository over the next few weeks, after a full audit. Watch or star the repo to see it land.

## License

The app and backend will be released under AGPL-3.0. The embeddable chat widget and the CLI will be MIT.

Built by [Andesphere](https://andypartner.com).
