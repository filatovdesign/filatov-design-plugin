> Branch `claude-directory`: the Claude plugin only, followed by the Claude directory. ChatGPT / Codex packages live on `main`.

# filatov.design

Daniil Filatov's art direction inside your agent. The plugin connects Claude (or ChatGPT / Codex) to the
filatov.design library — about 500 image prompts tested on real models, about 50 visual collections with their
Style DNA, and complete websites (Web Systems) that rebuild 1:1 — and teaches the agent to use it: find the
closest tested style, move your subject into it, keep a series in one collection, start a site from the closest
Web System.

## Use it

Ask for what you need in plain words: "4 hero visuals for my coffee shop in one style", "a prompt for a flash-lit
night portrait", "a Christmas landing page for a bakery". The agent searches the library, adapts the prompt or the
site to your subject and tells you which collection or system the style comes from.

## Install

- **Claude (claude.ai, desktop, Cowork):** Customize → Plugins → Add → Add marketplace → `filatovdesign/filatov-design-plugin` → add **filatov.design**, then open its Connectors tab and connect.
- **Claude Code:** `/plugin marketplace add filatovdesign/filatov-design-plugin`, then `/plugin install filatov-design@filatov-design`
- **ChatGPT / Codex:** `codex plugin marketplace add filatovdesign/filatov-design-plugin`, then restart the ChatGPT desktop app → Plugins → filatov.design → Install. (The ChatGPT / Codex package lives in `codex/filatov-design/`; the Claude plugin in `plugins/filatov-design/`.)

## Account

Connect the bundled connector and sign in with the email of your filatov.design account (a one-time code by
email). Search and free items work for everyone; prompts and collections open with the Visual Collections plan,
Web Systems with Collections + Web Systems. Plans: https://filatov.design/upgrade

## Data

The plugin sends your search words and the item you open to mcp.filatov.design, which reads the library and your
plan by your account email and logs each read for usage limits. It stores no conversation content.
