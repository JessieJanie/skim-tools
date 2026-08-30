# Skim Tools

Every way to plug [Skim](https://skim402.com) into your agent stack, in one
place. Skim is more than a simple reader: clean Markdown is typically ~4x
smaller than raw HTML in measured comparisons, and the full platform supports
clean single and batch reads, JavaScript/browser rendering, structured extraction,
site crawling, PDFs, page-change watches, and curated Signals.

**Recommended setup: card plan with API key.** Start with the free tier or choose
a paid plan at [skim402.com/pricing](https://skim402.com/pricing). Wallet/x402
remains available as an optional pay-per-call path for integrations built for it.

> Evaluate Skim before wiring an agent: use the [Playground](https://skim402.com/playground)
> for a quick read or the [Workbench](https://skim402.com/workbench) for batches,
> extraction, crawl, PDFs, watches, and Signals.
## Pick your stack

| You use | Install | Package |
| --- | --- | --- |
| MCP client (Claude Desktop, Cursor, Cline, Zed, ...) | `npx -y skim-mcp` | [skim-mcp on npm](https://www.npmjs.com/package/skim-mcp) |
| Agent Skills (`npx skills add`) | `npx skills add JessieJanie/skim-agent-skills` | [skim-agent-skills](https://github.com/JessieJanie/skim-agent-skills) |
| LangChain | `pip install langchain-skim` | [langchain-skim on PyPI](https://pypi.org/project/langchain-skim/) |
| CrewAI | `pip install crewai-skim` | [crewai-skim on PyPI](https://pypi.org/project/crewai-skim/) |
| LlamaIndex | `pip install llama-index-readers-skim` | [llama-index-readers-skim on PyPI](https://pypi.org/project/llama-index-readers-skim/) |
| Haystack | `pip install skim-haystack` | [skim-haystack on PyPI](https://pypi.org/project/skim-haystack/) |
| Mastra (TypeScript) | `npm install mastra-skim` | [mastra-skim on npm](https://www.npmjs.com/package/mastra-skim) |
| Coinbase agentic wallet | `npx awal x402 pay ...` | [agentic-wallet-skills](https://github.com/coinbase/agentic-wallet-skills) |
| Plain JavaScript | `npm install x402-axios@1.2.0 viem axios` † | [examples/js-x402-axios.mjs](./examples/js-x402-axios.mjs) |
| Plain Python | `pip install 'x402[evm]' requests eth-account` | [examples/python-x402.py](./examples/python-x402.py) |
| Just curl | — | [examples/curl-402.sh](./examples/curl-402.sh) |

† Pin `x402-axios@1.2.0` for now: 1.2.1 depends on an `x402` version that was
never published to npm, so a plain install fails. Remove the pin once upstream
ships a fixed release.

**Card plan path** — set `SKIM_API_KEY=sk402_YOUR_KEY` (or pass
`Authorization: Bearer sk402_YOUR_KEY`). Get a key at
[skim402.com/pricing](https://skim402.com/pricing).

**x402 wallet path** — set `SKIM_WALLET_PRIVATE_KEY` to a Base wallet private
key funded with a little USDC. $1 funds roughly 500 reads. Use a fresh,
dedicated wallet — never your personal one. Wallet setup:
[skim402.com/wallet](https://skim402.com/wallet).

## The API in one paragraph

`POST https://skim402.com/api/v1/read` with `{"url": "https://..."}` returns
`402 Payment Required` with an x402 challenge; your client signs a USDC
authorization and retries; Skim returns `{ markdown, text, metadata, ... }`.
Also available: `GET /api/v2/read?url=...` ($0.002), `GET /api/v2/read/js?url=...`
(JavaScript-rendered, $0.005), and `POST /api/v2/extract` (typed JSON via your
JSON Schema, $0.015). Full docs: <https://skim402.com/docs>.

## Starter agent prompt

Want your agent to actually reach for Skim at the right moments? Copy the
system prompt in [`STARTER_PROMPT.md`](./STARTER_PROMPT.md) — it tells the
agent when to read a page, how to handle thin results, and what not to do.

## Examples

Runnable snippets for each path are in [`examples/`](./examples):

- [`curl-402.sh`](./examples/curl-402.sh) — see the raw 402 handshake, no wallet needed
- [`js-x402-axios.mjs`](./examples/js-x402-axios.mjs) — auto-paying axios client
- [`python-x402.py`](./examples/python-x402.py) — auto-paying requests session
- [`langchain_example.py`](./examples/langchain_example.py)
- [`crewai_example.py`](./examples/crewai_example.py)
- [`llamaindex_example.py`](./examples/llamaindex_example.py)
- [`haystack_example.py`](./examples/haystack_example.py)
- [`mastra_example.ts`](./examples/mastra_example.ts)
- [`mcp-config.json`](./examples/mcp-config.json) — drop-in MCP client config

## Official listings

- MCP Registry: `io.github.JessieJanie/skim402`
- CrewAI: `SkimReaderTool` submission to `crewAIInc/crewAI` (in review)
- x402 Bazaar: discoverable as an x402 service on Base

## License

MIT
