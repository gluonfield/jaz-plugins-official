# Jaz Official Plugins

Official plugin marketplace for Jaz.

## Shared plugins

- **Tasks** (`plugins/tasks`) — Jaz Tasks remote MCP server (`https://tasks.jaz.chat/mcp`).
- **Customer Relationship Management** (`plugins/crm`) — Jaz CRM remote MCP server (`https://crm.jaz.chat/mcp`).
- **Granola** (`plugins/granola`) — Granola meeting notes and transcripts MCP server (`https://mcp.granola.ai/mcp`).
- **Zoom** (`plugins/zoom`) — Zoom meeting recordings and transcripts MCP server (`https://mcp.zoom.us/mcp/zoom/streamable`).
- **Jaz Skills** (`plugins/jaz-skills`) — Core Jaz workflow skills.
- **Revit Viewer** — Local Revit 2024 engineering extraction and saved-mesh viewing, listed from [its repository](https://github.com/cambridgeadvancedsystems/revit-view-extract).

Plugins with their own code stay in their own repositories. Their entry pins a release commit and keeps the listing's name, version and logo (`logos/`) here, so Jaz shows them before fetching the plugin.

## Provider plugins

Jaz Local and Cloud read the shared catalog and the provider catalog together. Add new providers only to the provider catalog. [Shared catalog](.agents/plugins/marketplace.json) · [Provider catalog](.jaz-plugin/marketplace.json)

- OAuth plugins use the publisher's Streamable HTTP endpoint and published OAuth metadata for PKCE and dynamic registration.
- Public plugins expose tools without credentials. API-key plugins use the provider's documented header. Local collects the key on the device. Cloud stores a separate encrypted key per user.
- Skills are packaged with their upstream revision and license.

Provider logos are bundled in each plugin package. Artwork sources and live discovery evidence are recorded by plugin ID. The OAuth evidence covers public metadata before sign-in. [Evidence](catalog-evidence.json)

Run `python3 scripts/test-catalog.py` to check package shape, bundled logos, supported auth, categories, and unique IDs and endpoints.

## Jaz Ecosystem

- [jaz](https://github.com/gluonfield/jaz) — Desktop and web apps and a local server for running AI agents.
- [jaz-cloud](https://github.com/gluonfield/jaz-cloud) (private) — Cloud control plane, workers, and execution sandboxes for Jaz.
- [jaz-ios](https://github.com/gluonfield/jaz-ios) — Native iPhone and iPad client for Jaz and Jaz Cloud.
- [jaz-harness](https://github.com/gluonfield/jaz-harness) — Multi-provider Go agent runtime and sandbox executor.
- [jaz-plugins-official](https://github.com/gluonfield/jaz-plugins-official) — Official plugin marketplace for Jaz.
- [jaz-crm](https://github.com/gluonfield/jaz-crm) — Self-hosted CRM for people, companies, and conversations, with MCP tools.
- [jaz-tasks](https://github.com/gluonfield/jaz-tasks) — Self-hosted issue tracker with MCP and a Linear-compatible GraphQL API.
- [jaz-memory](https://github.com/gluonfield/jaz-memory) — PostgreSQL-backed Markdown memory engine for agents.
- [jaz-chrome-extension](https://github.com/gluonfield/jaz-chrome-extension) — Chrome side panel that connects Jaz agents to the user’s browser.
- [jaz-skills](https://github.com/gluonfield/jaz-skills) — First-party skills distributed to Jaz installations.
- [jazmem](https://github.com/gluonfield/jazmem) — Personal Markdown memory for Jaz with a rebuildable SQLite index.
- [jaz-widget-sandbox](https://github.com/gluonfield/jaz-widget-sandbox) — Cloudflare Worker serving the sandbox for MCP Apps and Skybridge widgets.
