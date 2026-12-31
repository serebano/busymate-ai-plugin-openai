# Busymate AI plugin for ChatGPT

## What it is for

With this plugin, a business that uses Busymate AI works from ChatGPT or Codex: it reads its inbox, answers handoff requests and looks after its knowledge. You sign in with your Busymate AI account. It is in early access and not in OpenAI's directory yet.

## What is in it

The OpenAI plugin package for [Busymate AI](https://busymate.ai?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai-plugin-openai). It is the package for listing Busymate AI in OpenAI's plugin directory for **ChatGPT and Codex**, connected to the Busymate AI MCP server at `https://busymate.ai/mcp/openai`, with two skills (inbox triage, knowledge answers).

The plugin connects to `https://busymate.ai/mcp/openai`: the one Busymate AI server, served as the OpenAI app's strict projection. Any connection there, ChatGPT or Codex, is offered only the 14 app tools, and each returns only its allowlisted fields (`review/tools.json` → `dataReturned`), disclosed at https://busymate.ai/apps/privacy. `node scripts/scan-live.mjs` compares the live server with `review/tools.json`. Submission status: [docs/submission-checklist.md](docs/submission-checklist.md).

## What is in this repo

| Path | Purpose |
|---|---|
| `plugin.json` | Agent Plugins manifest: listing fields under `extensions["com.openai"].interface`, review test cases, publication settings |
| `mcp.json` | The one MCP server: `streamable-http`, OAuth with dynamic client registration, no headers or secrets |
| `assets/` | Square logo and composer icon (both required for Codex) |
| `skills/` | Workflow skills for ChatGPT and Codex; same content as the Claude plugin's skills |
| `review/test-matrix.md` | Every test case on every surface, filled in before submission |
| `review/reviewer-instructions.md` | Text for the portal's reviewer instructions (credentials go only in the portal form) |
| `review/tools.json` | The tools a signed-in workspace admin gets from ChatGPT, generated from the live server: the three hints per tool and the justification for each, pasted into the portal |
| `scripts/validate.mjs` | Offline checks that mirror the portal's submission errors |
| `scripts/scan-live.mjs` | Compares the live `tools/list` with `review/tools.json`; fails closed |
| `scripts/package.sh` | Builds the submission ZIP from an allowlist of files |
| `docs/submission-checklist.md` | Requirements and the steps from draft to published |

## What is not in this repo

The MCP server, its tool definitions, OAuth, the domain-verification route, the privacy policy and the reviewer workspace all live in the Busymate product source. Change tools there; this repo only declares what the listing expects and checks the two agree.

Never commit reviewer credentials, tokens or client secrets. Reviewer access goes into the OpenAI portal form only.

## Commands

```sh
node scripts/validate.mjs                     # offline package checks
BUSYMATE_MCP_TOKEN=... node scripts/scan-live.mjs   # live profile vs declared tools
scripts/package.sh                            # dist/busymate-ai-openai-plugin-<version>.zip
```

## Part of Busymate AI

[Busymate AI](https://busymate.ai?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai-plugin-openai) gives a business its own AI assistant. It answers customers on the website, in messaging apps, by email and inside the business's own apps, and hands over to a person when one is needed. The product itself is closed source; these are its public repositories:

- **Start here:** [busymate-ai](https://github.com/serebano/busymate-ai), with what the product is, issues and discussions
- **SDKs:** [Web](https://github.com/serebano/busymate-ai-sdk-web) · [iOS](https://github.com/serebano/busymate-ai-sdk-ios) · [Android](https://github.com/serebano/busymate-ai-sdk-android) · [macOS](https://github.com/serebano/busymate-ai-sdk-macos) · [Windows](https://github.com/serebano/busymate-ai-sdk-windows) · [Linux](https://github.com/serebano/busymate-ai-sdk-linux) · [Electron](https://github.com/serebano/busymate-ai-sdk-electron) · [Tauri](https://github.com/serebano/busymate-ai-sdk-tauri) · [Verify](https://github.com/serebano/busymate-ai-sdk-verify)
- **Plugins for AI apps:** [Claude](https://github.com/serebano/busymate-ai-plugin-anthropic) · **ChatGPT and Codex** (this one)
- **Integrations and apps:** [Shopify app](https://github.com/serebano/busymate-ai-connector-shopify) · [Desktop app downloads](https://github.com/serebano/busymate-ai-desktop)

[Documentation](https://busymate.ai/docs?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai-plugin-openai) · [SDK overview](https://busymate.ai/docs/guides/sdks?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai-plugin-openai) · [Report a problem](https://github.com/serebano/busymate-ai/issues/new/choose)

## License

[MIT](LICENSE)
