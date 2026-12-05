# Protocol Banks SDK

The **open client surface** for the [Protocol Banks Agent API](https://protocolbanks.com/agent-api): one credential, one server-enforced mandate. MIT licensed.

The server — mandate enforcement, the commerce order model, the payment rails and the audit chain — is open source under **GPL-3.0-only** at [everest-an/protocolbanks](https://github.com/everest-an/protocolbanks). The hosted service is the commercial product. This repository is the MIT-licensed client side; it talks to the public API.

For commerce (services, quotes, orders, delivery proof), use the REST API or the hosted MCP server. The client below wraps the Agent API endpoints: `state`, `order`, `pay`, `swap`, `invoice`.

## Packages

| Package | What it does |
|---|---|
| [`@everestan/protocolbanks-sdk`](packages/sdk) | The client: `state`, `order`, `pay`, `swap`, `invoice`, `invoiceStatus` |
| [`@everestan/protocolbanks-agent-tools`](packages/agent-tools) | A JSON-Schema tool manifest for the Vercel AI SDK, LangChain, OpenAI and Anthropic |
| [`@everestan/protocolbanks-mcp`](packages/mcp-proxy) | A stdio MCP client that proxies to the hosted MCP server |

```bash
npm install @everestan/protocolbanks-sdk
```

```ts
import { ProtocolBanks } from "@everestan/protocolbanks-sdk"

const pb = new ProtocolBanks({ apiKey: process.env.PB_KEY! })

const state = await pb.agent.state()
const order = await pb.agent.order({ coin: "BTC", side: "long", sizeUsd: 20 })

// Refusals are returned with the HTTP status — they are not exceptions.
if (!order.ok) console.log(order.status, order.error) // 403 policy · 409 guard
```

## Tool manifest

```ts
import { agentTools, toOpenAIFunctions } from "@everestan/protocolbanks-agent-tools"

const tools = agentTools(pb)
// agent_state · place_order · prepare_payment · prepare_swap · create_invoice
```

Only `place_order` executes. The descriptions tell the model not to retry a `403`/`409`.

## MCP

```json
{
  "mcpServers": {
    "protocol-banks": {
      "command": "npx",
      "args": ["-y", "@everestan/protocolbanks-mcp"],
      "env": { "PB_BASE": "https://protocolbanks.com", "PB_TOKEN": "<optional wallet JWT>" }
    }
  }
}
```

Public read/quote tools work without a token; account and trading tools need a wallet session token. See [`packages/mcp-proxy`](packages/mcp-proxy).

## Repository and community

- Server, docs and issues (GPL-3.0-only): https://github.com/everest-an/protocolbanks
- Start here: https://github.com/everest-an/protocolbanks/discussions/27
- Good first issues: https://github.com/everest-an/protocolbanks/labels/good%20first%20issue
- Sandbox (no wallet): https://www.protocolbanks.com/sandbox
- Contributing: https://github.com/everest-an/protocolbanks/blob/main/CONTRIBUTING.md
- Discord: https://discord.gg/aBeZEsfXkH
- Telegram: https://t.me/protocolbanks

## Framework examples

Runnable starters live in [`integrations/`](integrations): Vercel AI SDK, Mastra, elizaOS. They are examples, not published from this workspace.

## Documentation

- Docs (EN): https://protocolbanks.com/docs
- Docs (中文): https://protocolbanks.com/zh/docs
- API reference: https://protocolbanks.com/docs/api
- Contract: https://protocolbanks.com/api/agent.openapi.json

## Security

The SDK never sees a private key. Trading happens through an agent wallet with trading-only rights; the platform holds no funds. Report issues privately through the main repository's [SECURITY.md](https://github.com/everest-an/protocolbanks/blob/main/SECURITY.md); do not open a public issue.

## License

MIT — see [LICENSE](LICENSE). The server is GPL-3.0-only; the hosted service is the commercial product and is not covered by this license.
