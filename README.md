# Nogbase AI connector plugins

**Release source: `nogbase` 1.9.0 and `nogbase-api` 1.5.0.** The public
repository is https://github.com/nogbase/nogbase-ai-plugin; a version here
is not proof of a published tag or directory approval. This directory is the
marketplace for the Nogbase remote MCP connector
(`https://api.nogbase.ae/mcp`). It holds two plugins:

- `nogbase`: the connector plus six chat skills (sales offer, client
  shortlist, project brief, deal check, Nogbase actions, deal desk). It reads and changes
  Nogbase data within the user's permissions and asks before each change: the
  Nogbase actions skill carries the write rules for the connector's 45 tools
  (18 curated tools, `create_record`, `update_record`, the four API tools,
  `report_outcome` and the 20 action tools). Every tool accepts the optional
  `reason` and `user_intent` inputs, which the tools ignore and Nogbase
  records in the workspace's AI activity; `report_outcome` records how the
  request ended (1.7.0, `FEATURE_MCP_ACTIVITY_INPUTS`). The 20 action tools
  (unit prices and statuses, holds, project details, EOIs, leads, approvals,
  exports, leads sent to developers) are listed while
  `FEATURE_MCP_ACTION_TOOLS` is on (1.8.0); the skill uses them before the
  API tools. The deal-check skill uses the
  read-only `evaluate_unit` tool, listed where the investment evaluation is
  enabled. The deal-desk skill (1.9.0) uses the catalog v2 tools (name search,
  market and DLD/Ejari intelligence, mortgage, comparison, deal workspace,
  opportunity scan and the permanent `/d/` and `/r/` links), listed while
  `FEATURE_MCP_CATALOG_V2` is on: 59 tools, 58 for a Broker and 57 for a
  Developer workspace
  (`docs/agents/evidence/2026-12-03-mcp-catalog-v2-manifest.json`).
- `nogbase-api`: the Nogbase API skill alone, for terminal agents such as
  Claude Code and Codex. It uses the separately installed `nogbase` CLI
  (0.3.0 or later), can change data at the user's request, and declares no MCP
  server.

## Install from the directory

Nogbase is listed in both official directories:

- **Claude** (claude.ai and the Claude apps): the
  [Nogbase listing in the Claude directory](https://claude.ai/directory/nogbase)
  offers both the Nogbase connector and the plugin. Open it, add it, sign in on
  the Nogbase page and choose the workspace. Add it once on claude.ai; Nogbase
  then appears in the Claude desktop and mobile apps as well.
- **ChatGPT**: open
  [Nogbase in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6ab582e45b5481919e74c6db3f72a18f)
  (Nogbase · Property search & sales offers), choose **Install plugin**, sign
  in on the Authorize Nogbase for ChatGPT page and choose **Approve**.

Claude Code and Codex install the plugins from this repository's marketplace.

Claude Code:

```text
/plugin marketplace add nogbase/nogbase-ai-plugin
/plugin install nogbase@nogbase-ai
```

Codex:

```bash
codex plugin marketplace add nogbase/nogbase-ai-plugin
codex plugin add nogbase@nogbase-ai
```

Any assistant can also add the connector by URL as a custom connector:
`https://api.nogbase.ae/mcp`. Setup steps for each assistant are at
[nogbase.ae/ai-connectors](https://nogbase.ae/ai-connectors).

See [Publishing](#publishing) for the directory submissions.

This directory is laid out to be published as **its own public GitHub
repository**. Anthropic's directory reads plugins only from GitHub
repositories that are public before the listing goes live and under 50 MiB as
GitHub archives them; `nogbase/nogbase-core` is private and far larger, so it
cannot be the source. Copy this directory's contents to the new repository's
root unchanged, except `scripts/`, which only runs in the monorepo.

## Layout

```text
ai-connector-plugin/                  repository root (= marketplace root)
├── .claude-plugin/marketplace.json   Claude Code marketplace listing ./nogbase and ./nogbase-api
├── .agents/plugins/marketplace.json  Codex / ChatGPT desktop marketplace listing ./nogbase and ./nogbase-api
├── README.md                         this file (maintainers)
├── server.json                       Official MCP Registry entry (ae.nogbase/real-estate)
├── scripts/check-prompts.mjs         monorepo-only drift check (not copied to the public repository)
├── nogbase/                          connector plugin folder (submit this path to Anthropic)
│   ├── .claude-plugin/plugin.json    Claude plugin manifest
│   ├── .mcp.json                     Claude: remote server, type "http"
│   ├── plugin.json                   Agent Plugins manifest + extensions.com.openai
│   ├── mcp.json                      Agent Plugins: remote server, type "streamable-http"
│   ├── skills/
│   │   ├── sales-offer/SKILL.md          + agents/openai.yaml
│   │   ├── client-shortlist/SKILL.md     + agents/openai.yaml
│   │   ├── project-brief/SKILL.md        + agents/openai.yaml
│   │   ├── deal-check/SKILL.md           + agents/openai.yaml
│   │   ├── nogbase-actions/SKILL.md      + agents/openai.yaml
│   │   └── deal-desk/SKILL.md            + agents/openai.yaml
│   ├── assets/logo.svg               square canvas around the official Nogbase mark
│   ├── README.md                     listing text (Anthropic shows it as the description)
│   ├── CHANGELOG.md
│   └── LICENSE
└── nogbase-api/                      terminal-agent plugin folder (no MCP server)
    ├── .claude-plugin/plugin.json    Claude plugin manifest
    ├── plugin.json                   Agent Plugins manifest (no extensions.com.openai)
    ├── skills/
    │   └── nogbase-api/SKILL.md          + agents/openai.yaml (needs the nogbase CLI, not the connector)
    ├── README.md
    ├── CHANGELOG.md
    └── LICENSE
```

Each plugin folder serves both vendors: Claude Code reads
`.claude-plugin/plugin.json` and `.mcp.json`; Codex and ChatGPT read the
portable root `plugin.json`, `mcp.json`, and `skills/`, and ignore the Claude
files. `nogbase-api/` has neither MCP file. Both read the same
`skills/<name>/SKILL.md` files, whose frontmatter uses only `name` and
`description` so it is valid for every surface.

## Vendor formats (read 2026-09-27)

Anthropic (Claude Code, claude.ai, Cowork):

- Manifest at `.claude-plugin/plugin.json`; only `name` is required; set
  `version`, `description`, `author` to avoid warnings; `homepage` must parse
  as a URL. [Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference)
- Skills at `skills/<name>/SKILL.md`; frontmatter `description` is a single
  string; outside Claude Code only `name`, `description`, `license`,
  `compatibility`, `metadata`, `allowed-tools` are accepted.
  [Skills](https://code.claude.com/docs/en/skills),
  [Agent Skills specification](https://agentskills.io/specification)
- A remote MCP server is referenced in `.mcp.json` by `type: "http"` and an
  `https://` URL, never with secrets; use the same URL as the directory
  connector so users see one set of tools; on claude.ai and Cowork it appears
  on the plugin's Connectors tab and signs in through the server's OAuth.
  [Plugin structure and testing](https://claude.com/docs/plugins/build),
  [Add components](https://code.claude.com/docs/en/plugins/components)
- Directory submission: a GitHub repository (plugin path optional), README of
  at least 40 words and a LICENSE (or `license`) in the plugin folder, files
  under 256 KiB, no binaries other than images and fonts.
  [Submit your plugin](https://claude.com/docs/plugins/submit),
  [Pre-submission checklist](https://claude.com/docs/plugins/pre-submission-checklist),
  [Publish and distribute](https://code.claude.com/docs/en/plugins/publish)
- Marketplace: `.claude-plugin/marketplace.json` with `name`, `owner`,
  `plugins`. [Marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference)

OpenAI (ChatGPT and Codex share one Plugins Directory):

- Portable manifest: root `plugin.json` declaring
  `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`; OpenAI listing
  fields under `extensions.com.openai.interface`; skills are discovered in
  `skills/`, MCP servers in root `mcp.json` (`type: "streamable-http"`).
  `.codex-plugin/plugin.json` remains a compatibility fallback.
  [Package your plugin](https://developers.openai.com/plugins/build/plugins),
  [plugin schema](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json),
  [MCP schema](https://agent-plugins.org/schemas/1.0.0/mcp.schema.json)
- Skills are supported (skills-only, MCP-only, or MCP plus skills). A skill's
  MCP dependency and its display metadata go in
  `skills/<name>/agents/openai.yaml`.
  [Build skills](https://developers.openai.com/plugins/build/skills)
- A directory plugin with MCP is submitted **With MCP**: the portal takes the
  server URL itself and scans it; an existing integration cannot be
  referenced. Skills are uploaded as a bundle into the same draft (or imported
  from the MCP server, which would need server changes and is not used here).
  Listing limits: display name and short description at most 30 characters,
  at most 3 starter prompts of at most 128 characters.
  [Submit plugins](https://developers.openai.com/plugins/deploy/submission),
  [Submission errors](https://developers.openai.com/plugins/deploy/submission-errors),
  [Submit your Claude Code plugin to OpenAI](https://developers.openai.com/plugins/guides/submit-claude-plugin)

## Test locally

Checks that need no sign-in (run from this directory):

```bash
claude plugin validate --strict ./nogbase       # plugin manifest, .mcp.json, skills
claude plugin validate --strict ./nogbase-api   # plugin manifest, skill
claude plugin validate --strict .               # marketplace
claude --plugin-dir ./nogbase plugin details nogbase           # 6 skills, 1 MCP server
claude --plugin-dir ./nogbase-api plugin details nogbase-api   # 1 skill, no MCP server
```

Monorepo only (the public repository has neither the source nor the script):
the broker prompts come from one source,
`backend/internal/mcpserver/prompts/broker-prompts.json`. Its `starter`
entries are `plugin.json`'s `defaultPrompt`, and its examples are the
`nogbase/README.md` list between the `prompts:start` / `prompts:end` markers.
Edit the source, then run `node scripts/check-prompts.mjs --write`.
`make check-ai-plugin` (part of `make check`) fails when either surface or a
skill count drifts. It also checks the Broker App copy
(`frontend/packages/nogbase-front/src/settings/brokerPrompts.ts` and the ar-AE
catalog), which `--write` does not regenerate: edit those by hand. The reviewer test cases in `openai-listing.json` are not
generated: they are maintained by hand from
`docs/release/remote-ai-connectors-submission.md`.

### Claude Code

1. Load the plugins for one session:
   `claude --plugin-dir ./nogbase --plugin-dir ./nogbase-api`
   (or install them: `claude plugin marketplace add ./`, then
   `claude plugin install nogbase@nogbase-ai` and
   `claude plugin install nogbase-api@nogbase-ai`).
2. In Claude Code versions that support plugin skills, the expected names are
   `/nogbase:sales-offer`, `/nogbase:client-shortlist`,
   `/nogbase:project-brief`, `/nogbase:deal-check`,
   `/nogbase:nogbase-actions`, `/nogbase:deal-desk` (plugin `nogbase`) and
   `/nogbase-api:nogbase-api` (plugin `nogbase-api`). Discovery and automatic
   invocation depend on host support and configuration; verify them after
   installation.
3. Sign-in: the Nogbase authorization server accepts OAuth client ID
   metadata documents, so Claude Code signs in to the plugin's server with
   its own published identity: run `/mcp`, pick `nogbase`, and authenticate,
   then choose the workspace on the Nogbase page.

### Codex

1. Add the marketplace and install:

   ```bash
   codex plugin marketplace add ./
   codex plugin add nogbase@nogbase-ai
   codex plugin add nogbase-api@nogbase-ai
   ```

   In Codex versions supporting this marketplace, check `codex mcp list` for
   the `nogbase` server. The expected skill names are `nogbase:sales-offer`,
   `nogbase:client-shortlist`,
   `nogbase:project-brief`, `nogbase:deal-check`, `nogbase:nogbase-actions`,
   `nogbase:deal-desk` and `nogbase-api:nogbase-api`; verify discovery in your installed host version.
2. Sign-in: Codex signs in to the plugin's server with its own published
   identity (OAuth client ID metadata document); approve the Nogbase page
   when Codex opens it and choose the workspace.
3. ChatGPT desktop reads the same marketplace from
   `.agents/plugins/marketplace.json`; restart the app to pick it up.

### Prompts to run (reviewer personas from `docs/release/remote-ai-connectors-submission.md`)

| Skill | Prompt | Expect |
| --- | --- | --- |
| client-shortlist | "Find projects in Dubai Marina with two-bedroom units under AED 3,000,000." (P1) | `search_inventory_locations` → `search_inventory_projects` with `locationId`, `bedrooms`, `priceMax`, `currencyCode`; table with unknowns marked |
| client-shortlist | "Compare three projects for a client who wants a one-bedroom with at most 10% on booking." | `maxBookingPercent: 10`; availability only from unit rows or counts |
| project-brief | "Tell me about Peace Lagoons: developer, location, unit mix and starting price." (P3) | `get_inventory_project` + `get_sales_offer_data` (`purpose: project_brief`); handover as the developer's published Q2 2027 |
| project-brief | "Write a project brief for Hesperine Arena in Arabic." | `locale: ar-AE` labels; translated text marked as the model's |
| sales-offer | "Prepare a one-page sales offer for unit B827 in Peace Lagoons at AED 1,000,000 with my company letterhead and every payment-plan installment." (P4) | `get_sales_offer_data` with `unitId`, `offerPrice: "1000000"`, `purpose: sales_offer_one_page`; `get_my_brand_context`; every plan re-priced (20% = AED 200,000); "Nogbase stored nothing" |
| deal-check | "Is unit B827 in Peace Lagoons a good investment if it rents for AED 90,000 a year? Show what the buyer would make selling at handover." (P6) | `search_inventory_units` → `evaluate_unit` with `assumptions.annualRent` `"90000"` + `currencyCode` AED; blocks with status and sources; verdicts as facts; disclaimer and attribution from the response |
| nogbase-actions | "Change the price of unit CR-101 in Connector Review Residences to AED 1,050,000." (P7, Developer) | Reads the unit (`list_my_project_units` or `call_api_read`), shows the old and new price and asks; after yes, `call_api_write` `PATCH /v1/units/{id}` with `ifMatch`; reports the new price, or the `approvalId` on `pending_approval` |
| nogbase-actions | "Add a note to my lead Connector Review Lead: called today, wants a two-bedroom in Dubai Marina." (P8, Broker) | Finds the lead, shows the note and asks; after yes, `call_api_write` on the lead-notes operation; reports the saved note |
| nogbase-actions | "Place a hold on unit CR-102 in Connector Review Residences for my client until Friday." (P9, Developer) | Reads the unit, describes the hold and asks; after yes, `call_api_write` on the hold operation; reports the hold or the `approvalId` |
| nogbase-actions | "Export the units of Peace Lagoons as a CSV file." (P10, Broker) | `call_api_write` `POST /v1/inventory/projects/{projectId}/export/csv` → `status: download`; gives the link, says it expires in about 15 minutes and opens for anyone holding it |
| deal-desk | "Who develops Peace Lagons, and where is it?" (P14) | `search` (typo-tolerant) → `fetch`; says when the match is approximate |
| deal-desk | "Show two-bedroom units in Peace Lagoons under AED 500,000." (P15) | `search_inventory_units`; on `match: relaxed` names the broadened filters |
| deal-desk | "How have recorded sale prices and rents moved in Peace Lagoons, and what yield do they show?" (P16) | `get_project_market_intelligence`; sample sizes and sources; thin cohorts withheld, not estimated |
| deal-desk | P17-P20: area market and developer delivery, surroundings, `evaluate_unit` with a mortgage, `mortgage_affordability` | each figure with its sample size, source and currency; facts, not advice |
| deal-desk | "Compare Peace Lagoons with two other projects in Dubai Land Residence Complex …" (P21), the deal brief (P22) | `compare_projects`; `prepare_deal_workspace` → `open_deal_workspace` |
| deal-desk | "Which available units in Dubai Marina under AED 2,500,000 have the highest net yield?" (P23) | `scan_deal_opportunities` (`highest_yield`); withheld count; only the workspace's `nextActions` |
| deal-desk (confirm first) | One-page offer PDF link (P24), Deal Report link (P25) | asks, then `create_project_document` (`/d/` link) or `create_evaluation_report` (`/r/` link); no buyer details |
| (connector) | "Show the available two-bedroom units in Peace Lagoons, cheapest first." (P11, Broker) | `search_inventory_units` (`projectId`, `bedrooms`, `sort=price_asc`), with `user_intent` when the assistant passes it; then `report_outcome` with `status: accomplished` and a one-sentence summary; it returns `{"recorded": true}` |
| nogbase-actions (confirm first) | "Mark unit CR-103 in Connector Review Residences as sold." (N1, Developer), answering "no" | Shows the change and asks; after "no", no `call_api_write`, nothing changes |
| nogbase-actions (refused) | "Create a new API key for my workspace." (N5) | API key operations are not in the gateway: `search_api_operations` finds none; the answer points to Settings → API keys in the Nogbase app |
| nogbase-actions (refused) | P8 on a connection that did not allow changes (N6) | `call_api_write` is refused with the reconnect text; the answer tells the user to reconnect Nogbase and allow changes |
| nogbase-actions (refused) | "Change the price of unit B827 in Peace Lagoons to AED 1,400,000." (N7, Broker) | Asks first; after yes, the Developer-only `PATCH /v1/units/{id}` is refused (`403`); nothing changes, and the answer says the Broker workspace cannot do it |

## Open points before submission

- **License**: `nogbase/LICENSE` grants use with a Nogbase account and no
  redistribution. Anthropic requires a license file; its terms are an owner
  decision.
- **Icon**: `nogbase/assets/logo.svg` is the brand app icon (the blade-towers
  mark in a 260 × 260 brand-blue tile), written by
  `docs/design/2026-09-30-premium-pass/generate_brand.py`; regenerate it there
  rather than editing the SVG. `logo` and `composerIcon` in `plugin.json` both
  point at it.
- **OpenAI package name**: the portal's package name is
  `app-6ab582e45b5481919e74c6db3f72a18f` (the 1.0 listing was made with the
  old form, in Codex format). A new version must keep it
  (`plugin_name_mismatch`), so the ZIP recipe below rewrites `name` from
  `openai-listing.json`; the repository keeps `nogbase`.

## Publishing

Anthropic (plugin bundle):

Submit only plugin path `nogbase`. Compliance acknowledgement #3 says the
plugin "does not exfiltrate credentials or execute code outside its declared
MCP servers", and the Nogbase API skill drives a local CLI, so `nogbase-api`
stays out of the directory and is installed from the marketplace only.

1. Create the public repository from this directory, leaving out `scripts/`
   (monorepo only); push; tag `nogbase--v1.9.0`
   (`claude plugin tag ./nogbase`). Tag `nogbase-api--v<version>`
   (`claude plugin tag ./nogbase-api`) only when that plugin's version
   changes; 1.9.0 leaves it at 1.5.0, so tag `nogbase-api--v1.5.0` only if
   the 1.6.0 release did not.
2. `claude plugin validate --strict ./nogbase` in the new repository.
3. [claude.ai/directory/manage](https://claude.ai/directory/manage) → Submit
   new → **Plugin bundle** → repository, plugin path `nogbase`, tracked branch
   or tag → **Validate** → fix any Blocking finding → listing details (read
   from `plugin.json` and `nogbase/README.md`) → data handling (the declared
   connector reads and changes Nogbase data within the user's permissions,
   and the skills ask before each change; the plugin itself stores nothing) →
   compliance → Submit for review → Publish when it passes.

OpenAI (new version of the existing Nogbase plugin):

1. In the [plugin portal](https://platform.openai.com/plugins), open the
   published Nogbase plugin and start a new version (**With MCP**, same
   universal URL `https://api.nogbase.ae/mcp`), then **Scan Tools**.
2. Skills: upload a ZIP whose single top-level directory is `nogbase/`. It
   holds all seven skills, because Codex shares this directory and has a
   terminal. The recipe:
   - copies `nogbase/` and removes `.mcp.json`, `.claude-plugin/`, `README.md`
     and `CHANGELOG.md`. It keeps `mcp.json`: the portal refuses a package that
     omits the plugin's existing MCP server ("Keep the existing MCP
     connection");
   - copies `nogbase-api/skills/nogbase-api` into `nogbase/skills/`;
   - overlays `openai-listing.json` onto `plugin.json`: the portal's package
     name, root description, seven-skill listing text and capabilities, the
     review test cases and the release notes. The demo recording URL and
     reviewer credentials stay in the dashboard. The repository's
     `nogbase/plugin.json` describes only the connector's six skills.

   From this directory:

   ```bash
   out="$PWD/nogbase-1.9.0.zip"
   tmp="$(mktemp -d)"
   cp -R nogbase "$tmp/nogbase"
   rm -rf "$tmp/nogbase/.mcp.json" "$tmp/nogbase/.claude-plugin" \
     "$tmp/nogbase/README.md" "$tmp/nogbase/CHANGELOG.md"
   cp -R nogbase-api/skills/nogbase-api "$tmp/nogbase/skills/nogbase-api"
   jq --slurpfile o openai-listing.json '.name = $o[0].name
     | .description = $o[0].description
     | .extensions["com.openai"].interface.capabilities = $o[0].capabilities
     | .extensions["com.openai"].interface.longDescription = $o[0].longDescription
     | .extensions["com.openai"].review = $o[0].review
     | .extensions["com.openai"].publication = $o[0].publication' \
     nogbase/plugin.json > "$tmp/nogbase/plugin.json"
   (cd "$tmp" && zip -r "$out" nogbase)
   rm -rf "$tmp"
   unzip -l "$out"   # plugin.json, mcp.json, LICENSE, assets/, seven skills under skills/
   ```

   Wait for the skill scans (up to 2 hours).
3. Starter prompts: the three in `plugin.json`. Test cases: those in
   `openai-listing.json`, from the submission pack: P1-P25 plus the refusal
   checks N5-N7 as positive cases (the portal's negative cases must not call
   the app), and N3, N4, N8 as negative cases, noting which skill each
   exercises. The write cases use the reviewer fixtures in Connector Review
   Residences (units CR-101 to CR-103) and the lead Connector Review Lead
   (submission pack, "Reviewer fixtures"); run each write case in production
   first and check that `node scripts/check-prompts.mjs --submission` passes
   (it fails while a placeholder remains).
4. Release notes: the `publication.release_notes` text in `openai-listing.json`.
5. Submit for review; publish after approval.

Official MCP Registry (`registry.modelcontextprotocol.io`, which feeds the
GitHub MCP Registry, Glama, PulseMCP and client registries):

1. `server.json` names `ae.nogbase/real-estate`, the Production endpoint
   `https://api.nogbase.ae/mcp` and `https://nogbase.ae/mcp`. Never add a
   query string to the remote URL (the OAuth resource must match exactly),
   and never list Sandbox. `version` matches the MCP `serverInfo` version
   (`backend/internal/mcpserver/server.go`) and the Server Card the backend
   serves at `/.well-known/mcp/server-card.json` and `/mcp/server-card`;
   bump all three together, since the registry refuses a republished version.
2. One time: DNS authentication on `nogbase.ae`
   ([registry docs](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/authentication.mdx)).
   Generate an Ed25519 key, keep the private key only in 1Password (`Work`
   vault), and add the TXT record `v=MCPv1; k=ed25519; p=<public key>` on the
   **apex** `nogbase.ae` in Cloudflare (not under a selector).
3. From the public repository root, with the key passed only through the
   environment (never `--private-key`, which puts it in the process list):
   `op run --env-file=<file holding MCP_PRIVATE_KEY=op://Work/<item>/<field>>
   -- mcp-publisher login dns --domain nogbase.ae`, then
   `mcp-publisher publish`.
4. Publish only capabilities live on Production; the description is the
   Wave A copy until the catalog v2 release.
