# ASOSpy Agent Skills

Skills that teach AI agents (ChatGPT, Claude, Claude Code, Codex, Cursor and others) how to do App Store and Google Play research with the [ASOSpy MCP server](https://asospy.com/mcp).

Each skill is a folder with a `SKILL.md` file. It says when to use the skill, what to ask for, which ASOSpy tools to call in which order, what to return, and what the data cannot tell you.

| Skill | Use it to |
|---|---|
| [app-discovery](skills/app-discovery/SKILL.md) | Find and shortlist apps for a goal, and spot the ones growing now |
| [keyword-research](skills/keyword-research/SKILL.md) | Build a keyword shortlist around a seed term |
| [competitor-analysis](skills/competitor-analysis/SKILL.md) | Compare an app with its competitors |
| [growth-analysis](skills/growth-analysis/SKILL.md) | Explain how an app grew or declined over a period |
| [review-analysis](skills/review-analysis/SKILL.md) | Summarise what users love and hate in store reviews |
| [aso-audit](skills/aso-audit/SKILL.md) | Audit a store listing and list prioritised fixes |

## 1. Connect the ASOSpy MCP server

- Server URL: `https://mcp.asospy.dev/api` (Streamable HTTP)
- You need an ASOSpy account and must be an owner or admin of its workspace. A Free account gets 200 tool calls a month and up to 10 results per list through OAuth sign-in (ChatGPT, Claude, Claude Code, Codex, Gemini CLI or Antigravity); paid plans add API keys, more results, more data and higher limits.
- Every tool call counts toward that workspace's monthly API quota, shared with the REST API.

There are two ways to sign in. Pick the one your client supports.

### OAuth sign-in (no API key)

ChatGPT, Claude, Claude Code, Codex, Gemini CLI and Antigravity sign in to ASOSpy with OAuth. The client registers itself, so there is no client ID or secret to enter. You sign in to ASOSpy in your browser, pick the workspace and choose **Allow**.

- **ChatGPT:** add ASOSpy as a custom connector (app) with OAuth. Whether you can add custom connectors depends on your ChatGPT plan and workspace settings.
- **Claude (web, desktop, mobile):** Customize → Connectors → Add custom connector. On Team and Enterprise plans, an Owner adds it under Organization settings → Connectors. Leave the OAuth client ID and secret empty, and do not choose "Use Claude's published identity".
- **Claude Code:** run `claude mcp add --transport http --scope user asospy https://mcp.asospy.dev/api`, then `/mcp` in Claude Code, pick asospy and sign in.
- **Codex:** run `codex mcp add asospy --url https://mcp.asospy.dev/api`. Codex opens your browser to sign in. To sign in again later, run `codex mcp login asospy`.
- **Gemini CLI:** install the extension below, or run `gemini mcp add --transport http --scope user asospy https://mcp.asospy.dev/api` and then `/mcp auth asospy` in Gemini CLI.
- **Antigravity (app, IDE and CLI):** install the plugin below, or add `{"mcpServers": {"asospy": {"serverUrl": "https://mcp.asospy.dev/api"}}}` to `~/.gemini/config/mcp_config.json`. Then open Customizations → Installed → MCP Servers and choose **Authenticate** next to asospy.

Command-line apps get the sign-in answer back on your own computer (`http://localhost`), so the browser and the app must run on the same machine.

Full guide for admins: <https://asospy.com/docs/mcp/admin-setup>.

### API key (Cursor, VS Code and other agents)

Cursor, VS Code, Cline, Continue and Devin Desktop send an **API key** (it starts with `ask_`). Claude Code, Codex, Gemini CLI and Antigravity can use one too, instead of signing in. Create one in ASOSpy under **AI Agents > API Keys** (paid plans). The same key works for the MCP server and the REST API.

- Header: `Authorization: Bearer <your API key>`

API key rules:

- Only a workspace owner or admin can create keys.
- Changing your password, resetting it, or signing out of every device at once ("sign out everywhere") switches off every API key you created.
- After that, your agent gets HTTP 401 (`INVALID_API_KEY`, "Unknown or revoked API key."). Create a new key and put it in your MCP client.

Copy-paste setup for each of these clients: <https://asospy.com/mcp#setup>.

### Gemini CLI extension

Installs the six skills and the ASOSpy MCP server. Gemini CLI then opens your browser to sign in to ASOSpy (or run `/mcp auth asospy`). No API key is needed.

```bash
gemini extensions install https://github.com/asospy/asospy-agent-skills
```

### Antigravity plugin

Installs the six skills and the ASOSpy MCP server in the Antigravity app, IDE and CLI. Antigravity opens your browser to sign in to ASOSpy when the server first connects. No API key is needed.

```bash
agy plugin install https://github.com/asospy/asospy-agent-skills
```

### Claude plugin

This repository is also a Claude plugin: it bundles the six skills below and connects the ASOSpy MCP server. After you install it in Claude Code or Cowork, sign in to ASOSpy with OAuth when Claude asks (in Claude Code, run `/mcp`). No API key is needed.

## 2. Install the skills

Copy the folders you want from `skills/` into your agent's skills directory:

```bash
git clone https://github.com/asospy/asospy-agent-skills.git
# Claude Code, for every project:
mkdir -p ~/.claude/skills && cp -R asospy-agent-skills/skills/* ~/.claude/skills/
# or for one project:
mkdir -p .claude/skills && cp -R asospy-agent-skills/skills/* .claude/skills/
```

Other agents that support `SKILL.md` skills load them from their own skills folder. For agents without skills support, paste the body of a `SKILL.md` into the chat or the system prompt.

## 3. Use them

Ask in plain words, for example:

- "Find meditation apps that are growing fast on iOS."
- "Do keyword research for a sleep sounds app."
- "Compare Calm with Headspace and two other competitors on iOS."
- "Why did com.whatsapp's installs change in the last 60 days?"
- "What do users complain about in Duolingo's iOS reviews?"
- "Run an ASO audit of https://apps.apple.com/app/id571800810."

The server also has 7 built-in prompts: one per skill (`app_discovery`, `keyword_research`, `competitor_analysis`, `growth_analysis`, `review_analysis`, `aso_audit`) plus `market_research`. Clients that show MCP prompts list them in their prompt or slash-command menu.

## What the data is (and is not)

- **iOS installs and all revenue figures are ASOSpy estimates.** Apple and Google do not publish them. Revenue is `null` when there is no estimate; do not read `null` as zero.
- Install figures under the floor (100 on Google Play, 1,000 on the App Store) come back as text, `"< 100"` or `"< 1k"`, not as numbers. `get_app_historicals` is the exception: it keeps numbers so days can be added up, and gives the floor in `meta.metrics.installs.floor`; quote a day under it as `"< 100"` or `"< 1k"`.
- `ratingsCount` is a number of ratings; `ratingScore` is the 1–5 average.
- `applePopularity` in `search_keywords` and `search_niches` is Apple Search Ads popularity for the **US** App Store. `volume`, `cpc` and `competition` are Google Ads figures.
- `search_keywords` rows say when each figure was last saved: `updatedAt` for the Google figures and `appleUpdatedAt` for `applePopularity`. Use them to spot stale values.
- Ads data covers app-ads.txt lines (the ad networks and publisher IDs an app lists) and scraped Apple Search Ads appearances (iOS, beta). There are no ad creatives, spend or impressions.

## Quota and limits

- A successful tool call uses one unit of your workspace's monthly API quota, the same quota as REST API calls. This includes a result with no rows. Connecting, listing tools and prompts, and reading a prompt are free.
- Failed calls are free, with one exception: a name lookup that returns `APP_NOT_FOUND` with `details.candidates` uses its unit, because the candidates are search results.
- The plan's per-minute limit applies to every request to the server. Over it, the server answers HTTP 429 `RATE_LIMITED` with `details.retryAfter` in seconds. With no quota left, a tool returns `INSUFFICIENT_QUOTA` with `details.resetsAt`.

## Errors

A tool error has `error.code`, `error.message`, `error.hint` and `error.details`.

- `INVALID_PARAMETER`: a missing or wrong value, or an unknown or misspelled argument. For an unknown argument, `error.message` names it and `error.hint` lists the tool's supported arguments.
- `APP_NOT_FOUND`: no app matched. When a name fits several apps, `details.candidates` lists them, most popular first; call again with the right `id`. A name that exists on both stores (for example "Headspace") needs `store: "ios"` or `store: "android"`.
- `COUNTRY_NOT_SUPPORTED` / `STORE_NOT_SUPPORTED`: the tool does not cover that country or store, or the app is on the other store than the `store` you passed.
- `RATE_LIMITED` / `INSUFFICIENT_QUOTA`: see Quota and limits. A `RATE_LIMITED` tool error can also mean too many parallel calls from one workspace; wait and retry.
- `INTERNAL_ERROR`: a server-side failure; try again shortly.
- `UNAUTHORIZED`: the workspace's plan does not include the feature (a tool error), or, as HTTP 401, the key's holder is no longer a workspace owner or admin, the account is suspended, or the plan has no API access. A new key does not fix these.
- `INVALID_API_KEY` (HTTP 401): the key is missing, wrong or switched off (see API key rules).

## Tools

The server has 10 tools. No tool can change your account, your workspace or your tracked apps. Every tool only reads ASOSpy data. Your MCP client shows each tool's full argument list.

| Tool | Returns |
|---|---|
| `search_apps` | Apps that match a query and filters, sorted by installs, revenue, release date and more. |
| `get_app_detail` | One app's full profile. |
| `get_app_historicals` | Daily `installs`, `revenue`, `ratings`, `reviews` and `score`; at most 366 days per call (default: the last 90 days). |
| `list_store_rankings` | One top chart (free, paid or grossing) for a store, country and category. |
| `get_store_ranking_history` | An app's chart ranks over time. |
| `search_keywords` | Related keywords with Google `volume`, `cpc`, `competition`, US `applePopularity`, when they were saved (`updatedAt`, `appleUpdatedAt`) and the top apps. |
| `get_app_reviews` | Store reviews: most recent, highest rated or lowest rated first. |
| `search_ads` | Ads data in four modes (below). |
| `get_supported_countries` | The storefronts ASOSpy tracks. |
| `search_niches` | A keyword's market (apps, developers, installs, top apps) plus related keywords. |

`search_ads` modes:

- `publisher_apps` (`query`: a publisher ID from app-ads.txt): the apps whose app-ads.txt lists that ID.
- `keyword_advertisers` (`query`: a keyword): apps seen in Apple Search Ads results for it (iOS).
- `app_keywords` (`app`: an App Store app): the keywords the app was seen advertising on (iOS).
- `app_ad_networks` (`app`: an app on either store): the ad networks and publisher IDs in the app's app-ads.txt, networks with DIRECT lines (the app owner's own accounts) first. Pass a publisher ID to `publisher_apps` to see the other apps on that account.

