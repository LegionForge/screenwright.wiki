# FAQ & Troubleshooting

## `navigate` times out on my app

You're probably hitting the `networkidle` trap. Apps with a persistent websocket/SSE connection
(live dashboards, log viewers like Dozzle, chat UIs) never go network-idle, so Playwright's
`networkidle` wait condition hangs until timeout. Screenwright's `navigate` step defaults to
`wait_until = "load"` for exactly this reason — if you've set `wait_until = "networkidle"`
explicitly, switch to `"load"` or `"domcontentloaded"`.

## `select` doesn't screenshot the open dropdown

This is a universal limitation, not a Screenwright bug: native OS `<select>` popups are drawn by
the operating system compositor, not the page DOM, so no browser automation tool — Playwright,
Puppeteer, Selenium, or a live browser-extension controller — can screenshot that open state.
`select` sets the resulting value; use `click` + `capture` on custom DOM-based comboboxes
(React-select, MUI, Radix) instead, which don't have this limitation.

## Moondream returns an empty description

Small local vision models sometimes don't follow the structured-JSON prompt. Screenwright falls
back to an empty description rather than crashing — set `structured_metadata = false`, or switch
to a larger local model (`llava`, `qwen2-vl`).

## `record_mp4` reports a conversion failure

Install ffmpeg and make sure it's on `PATH` (`brew install ffmpeg` on macOS). Without it, drop
`record_mp4` and keep `.webm` — fine for GitHub docs and most embeds. This is reported as an
error on the flow's result, not a crash — the `.webm` and every screenshot the flow already
captured are still written.

## Which vision provider should I use?

- Fully local / private UI / air-gapped: **Ollama + Moondream2**
- Cloud, cheapest, already using Claude: **Anthropic (Claude Haiku)**
- Cloud, already using OpenAI / driving Screenwright from Codex: **OpenAI (gpt-4o-mini)**
- Don't need descriptions at all: `vision_describe = false`

See **[Vision Providers](Vision-Providers)**.

## My MCP client doesn't see Screenwright's tools

MCP servers connect at client startup. After adding/editing a `mcpServers`/`mcp_servers` entry,
restart or reconnect the client — new servers aren't picked up mid-session.

## How is this different from `shot-scraper`?

[`shot-scraper`](https://github.com/simonw/shot-scraper) is a more mature, lower-level Playwright
CLI with no MCP server and no vision-model integration. Screenwright now covers the same core
capture surface — screenshots, `.webm`/`.mp4` video, PDF export, HAR capture, and accessibility-
tree export are all built in — so that's no longer a reason to reach for shot-scraper instead.
The differentiator is being MCP-native (any agent can drive Screenwright as a tool, with
structured partial results instead of raised exceptions) plus the vision-description layer that
turns a screenshot into docs-ready structured metadata (description, components, state, a11y
notes) — shot-scraper has neither. Screenwright still intentionally doesn't chase shot-scraper's
raw-capture breadth for its own sake (e.g. batch-capturing a CSV of arbitrary URLs, PDF-from-HTML
without a URL); if your use case is closer to "large-scale raw screenshot capture" than
"documentation pipeline," shot-scraper may still be the better fit.

## Something else / found a bug

Open an issue: https://github.com/LegionForge/screenwright/issues
