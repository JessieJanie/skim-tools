# Skim for Grok Build

Read public webpages as clean, agent-ready Markdown inside Grok Build. Skim
removes navigation, ads, and boilerplate so Grok can work from the page's
actual content.

## Setup

Skim uses a card-plan API key. This is the recommended path and does not
require a crypto wallet.

1. Get a free key at [skim402.com/pricing](https://skim402.com/pricing).
2. Set it as the `SKIM_API_KEY` environment variable before starting Grok
   Build.
3. Install **Skim — Clean Web Reader** from the Grok Build plugin marketplace.

The plugin launches the pinned `skim-mcp@0.2.5` package with npm lifecycle
scripts disabled. It does not run shell hooks, read unrelated local files, or
request a wallet private key.

## Tools

The bundled MCP server provides:

- `read_url` — read one URL as clean Markdown.
- `read_urls` — read several URLs in one request.
- `extract_url` — extract structured fields using a schema.
- `crawl_url` — read a page and its linked pages.
- `read_pdf` — read a public PDF.
- `watch_urls` and `check_watch` — register and poll page-change watches.
- `poll_signal` — read a curated Skim signal feed.

Card-plan requests use the `SKIM_API_KEY` value and Skim's public API at
`https://skim402.com`. Failed reads are not charged.

## Privacy and network access

The plugin sends requested public URLs and the configured Skim API key to
`https://skim402.com`. The API key is used only for Skim requests and is not
stored in this repository. No wallet, blockchain, or unrelated third-party
credential is required.

## Links

- [Skim](https://skim402.com)
- [Pricing and free key](https://skim402.com/pricing)
- [Documentation](https://skim402.com/docs)
- [npm package](https://www.npmjs.com/package/skim-mcp)

## License

MIT