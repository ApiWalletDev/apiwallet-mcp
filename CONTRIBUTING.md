# Contributing

This repository documents the hosted APIWallet MCP server at `https://apiwallet.dev/mcp`. The live gateway is operated on [apiwallet.dev](https://apiwallet.dev); this repo holds setup docs, the public tool list, and directory metadata.

## How to contribute

1. Open an issue describing the doc bug, missing client, or outdated tool name.
2. Fork the repo and create a branch.
3. Keep claims aligned with the live site and endpoint:
   - [https://apiwallet.dev/docs](https://apiwallet.dev/docs)
   - [https://apiwallet.dev/mcp](https://apiwallet.dev/mcp)
   - [https://apiwallet.dev/api/catalog](https://apiwallet.dev/api/catalog)
   - [https://apiwallet.dev/.well-known/mcp.json](https://apiwallet.dev/.well-known/mcp.json)
4. Do not invent tool names, provider names, or prices. If a public page and the catalog disagree, say so in the pull request and link both sources.
5. Never commit API keys, wallet credentials, or `.env` files. Use placeholders such as `oa_live_YOUR_API_KEY`.
6. Open a pull request against `main`.

## Scope

Useful changes include client setup fixes, broken links, and catalog updates after APIWallet publishes a new live tool. This repo does not contain the MCP server source.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
