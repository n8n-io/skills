# n8n Skills (BC Gov CHW fork)

> Fork of [n8n-io/skills](https://github.com/n8n-io/skills) with extra skills for the BC Gov **Common Hosted Workflow (CHW)** platform: its custom `CUSTOM.*` n8n nodes and CHEFS integration. Install from this repo (`ratheesh-aot/n8n-skills`) to get both the official and the CHW skills. See [CHW skills](#bc-gov-common-hosted-workflow-chw-skills) and [Keeping the fork current](#keeping-the-fork-current).

<!-- TODO: add 15-second demo gif before the tagline -->

**n8n's MCP makes the connection. n8n Skills set the standard.**

Built by the n8n team to pair with n8n's instance-level MCP server. Your coding agent can now build and edit workflows through the MCP, organize them into folders and projects, and build n8n Agents. The skills enable it to get it right the first time.

**What's inside:**

- **The n8n MCP connection, set up for you** (Claude Code): the plugin bundles the `n8n-mcp` server and prompts for your instance URL at install, so there's no manual MCP config. Codex adds it with one `codex mcp add`.
- **14 official capability skills plus 6 CHW skills** covering best practices across the full workflow lifecycle: sub-workflow reuse, expressions, loops and pagination, n8n Agents, AI nodes, error handling, credentials, Data Tables, debugging, and more.
- **50+ reference docs and worked examples** loaded on demand: per-node gotchas, decision trees, and copy-pasteable workflow JSON / TypeScript SDK snippets.
- **A SessionStart hook** that loads the protocol on every session, including a compact reference for every n8n MCP tool.
- **PreToolUse hooks** that nudge your agent to consult the matching skill before high-impact MCP calls.

## Prerequisite

An n8n instance (any plan, Cloud or self-hosted) with the instance-level MCP server enabled (**Settings → Instance-level MCP**). Minimum **n8n 2.2.0**; for best results, run the latest stable. See [n8n's MCP setup guide](https://docs.n8n.io/build/ways-of-building-workflows/connect-to-n8n-mcp-server/?utm_source=github&utm_medium=readme&utm_campaign=official-skills-repo).

## Install

Pick your platform:

- [Claude Code (CLI)](#claude-code-cli)
- [Claude Code (Desktop app)](#claude-code-desktop-app)
- [Google Antigravity](#google-antigravity)
- [Codex](#codex)
- [OpenCode (CLI)](#opencode-cli)
- [OpenCode (Desktop app)](#opencode-desktop-app)
- [Other platforms](#other-platforms)

### Claude Code (CLI)

Inside a `claude` session:

1. **Add the marketplace.** Run `/plugin marketplace add ratheesh-aot/n8n-skills`.
2. **Install the plugin.** Run `/plugin install n8n-skills@bcgov-chw`, enter your **n8n instance URL** when prompted, then run `/reload-plugins`.
   - Just the base URL, e.g. `https://acme.app.n8n.cloud` (no path) — the plugin adds `/mcp-server/http`.
3. **Authorize the MCP.** Run `/mcp`, select **n8n-mcp**, and choose **Authenticate** to sign in via your browser.

> Already run the n8n MCP elsewhere? This adds its own `n8n-mcp` connection. Disable it from `/mcp` to avoid a duplicate toolset.

> Installed the upstream plugin before? Remove it first (`/plugin uninstall n8n-skills@n8n-io`, then `/plugin marketplace remove n8n-io`). Both register a plugin named `n8n-skills`, so running both duplicates every skill and hook.

**Install from a local clone** (to test a branch before it is pushed): run `/plugin marketplace add C:\path\to\n8n-skills` (any absolute path to the repo root), then install `n8n-skills@bcgov-chw` as above. After pulling or editing, run `/plugin marketplace update bcgov-chw` and `/reload-plugins`.

### Claude Code (Desktop app)

1. **Add the marketplace.** In the prompt box, run `/plugin marketplace add ratheesh-aot/n8n-skills`.
2. **Install.** Click **+** next to the prompt box → **Plugins** → **Add plugin**, select **n8n-skills** in the plugin browser, and pick a scope. Enter your **n8n instance URL** when prompted (just the base URL, e.g. `https://acme.app.n8n.cloud` — the plugin adds `/mcp-server/http`).
   - No prompt? Set it with `/plugin configure n8n-skills@bcgov-chw`, then reload.
3. **Authorize the MCP.** Open **Settings → Connectors**, find **n8n-mcp**, and connect (browser sign-in).

### Google Antigravity

Build the native Antigravity bundle with `pnpm build:antigravity`, then install `dist/antigravity/`. It includes all 21 skills and the MCP connection with native OAuth. See the [Antigravity setup guide](.antigravity-plugin/README.md). The build preserves the shared skills and existing client adapters.

### Codex

> Requires **Codex ≥ 0.142.0** (root-plugin marketplace support). Works in the Codex CLI and the Codex mode of the ChatGPT desktop app.

In a terminal:

1. **Add the marketplace.** Run `codex plugin marketplace add ratheesh-aot/n8n-skills`.
2. **Install the plugin.** Run `codex plugin add n8n-skills@bcgov-chw`, then restart Codex and approve the hook-trust prompt (enables the SessionStart, PreToolUse, and PostToolUse reminders).
3. **Add the MCP server.** Codex can't auto-configure it, so add it once (Codex has no config prompt like Claude Code):
   ```bash
   codex mcp add n8n-mcp --url https://<your-n8n-domain>/mcp-server/http
   ```
   - No terminal (desktop app only)? Add it in the GUI: **Settings → MCP servers → Add server → Streamable HTTP**, paste the URL, save, then **Restart**.
4. **Authorize the MCP.** Codex signs in via OAuth on first use, or click **Authenticate** in the MCP servers list.

### OpenCode (CLI)

Add one line to your `opencode.jsonc` (global `~/.config/opencode/`, or a project `.opencode/`) and restart:

```jsonc
{
  "plugin": ["n8n-skills@git+https://github.com/ratheesh-aot/n8n-skills.git"]
}
```

OpenCode fetches and installs the plugin, which registers the n8n skills and fires the bash hooks after n8n MCP tool calls. No clone, symlink, or `skills.paths`. Pin a version with `...skills.git#v1.2.0`.

### OpenCode (Desktop app)

The desktop app loads plugins from `~/.config/opencode/plugins/`. Get the repo (clone, or download and unzip [the ZIP](https://github.com/ratheesh-aot/n8n-skills/archive/refs/heads/main.zip)), then symlink the plugin file into that folder:

```bash
git clone https://github.com/ratheesh-aot/n8n-skills.git ~/.local/share/opencode/n8n-skills
mkdir -p ~/.config/opencode/plugins/
ln -s ~/.local/share/opencode/n8n-skills/opencode/plugin.ts \
      ~/.config/opencode/plugins/n8n-skills-hooks.ts
```

Fully quit and reopen the app. The plugin self-registers its skills, so no `skills.paths` is needed. Update later with `git pull` in the clone (or re-download the ZIP).

See [`opencode/README.md`](./opencode/README.md) for prerequisites and the experimental-API caveat.

### Other platforms

> *Each coding agent has its own skill format. Follow your platform's docs for installing skills*

[skills.sh](https://skills.sh) handles a few popular platforms via `npx`. From your project folder:

```bash
npx skills add ratheesh-aot/n8n-skills
```

Compatibility varies by agent. Check skills.sh for support on your specific platform.

#### Then add a snippet to your `AGENTS.md`

```markdown
This project uses n8n. When working with workflows, nodes, expressions, or
the n8n MCP tools, always start by loading the `using-n8n-skills-official` meta-skill
and follow its routing into the matching capability skill before acting.
For workflows on the BC Gov Common Hosted Workflow (CHW) platform, or any
CHEFS, WIL or `CUSTOM.*` node, also load `using-chw-custom-nodes`.
```

> *The plugins activate the entry-point skill through native hooks or rules. Plain skill installs don't include those reminders, so the snippet is what cues your agent to start every n8n task by loading `using-n8n-skills-official`.*

## Skills inside

| Skill | When it activates |
|---|---|
| `n8n-workflow-lifecycle-official` | Starting, designing, organizing, or finishing a workflow |
| `n8n-subworkflows-official` | Anything reusable, multi-step builds |
| `n8n-extending-mcp-official` | Need capabilities the MCP doesn't have |
| `n8n-expressions-official` | Writing `{{}}`, `$json`, `$node` |
| `n8n-node-configuration-official` | Configuring any node |
| `n8n-code-nodes-official` | Custom logic, Code node consideration |
| `n8n-loops-official` | Loops, batching, paginated APIs |
| `n8n-agents-official` | Building n8n Agents: Agent vs workflow, tools, approvals, skills, sub-agents, memory, channels, tasks |
| `n8n-ai-nodes-official` | AI inside workflows: AI Agent node, classifiers, extractors, chains, RAG, chat bot workflows |
| `n8n-error-handling-official` | Webhook APIs, production workflows |
| `n8n-credentials-and-security-official` | Auth, API keys, tokens |
| `n8n-binary-and-data-official` | Files, images, attachments, vision |
| `n8n-data-tables-official` | Data Tables: schemas, dedup, persistent state |
| `n8n-debugging-official` | Things break |

A meta-skill, `using-n8n-skills-official`, is loaded by the SessionStart hook in plugins and routes your agent to the right capability skill on every n8n task, including `using-chw-custom-nodes` for CHW work.

### BC Gov Common Hosted Workflow (CHW) skills

Skills for the CHW platform's custom nodes (`CUSTOM.*`) and its CHEFS integration. They complement the official skills, so agents load both. Public docs: https://bcgov.github.io/common-hosted-workflow/

| Skill | When it activates |
|---|---|
| `using-chw-custom-nodes` | Entry point for any CHW workflow: `CUSTOM.` prefix rule, node catalog, credentials, platform context, routing |
| `chw-chefs-integration` | CHEFS forms: Event Subscription, CHEFS Resubmit Wait, Submission Extractor, WIL Show Form, portal CHEFS Form trigger |
| `chw-human-in-the-loop` | Workflow Interaction Layer actions and messages, WIL Trigger, Multi Webhook Wait, actors and tenants |
| `chw-notifications` | Notify (email, SMS, templates, status) and Teams messages via DevX Message Connector |
| `chw-documents-and-decisions` | CDOGS document generation, Document Text Extractor (OCR), DMN Decision Table, Key Value Store |
| `chw-sharepoint-and-auth` | Site Selected SharePoint (Graph, Sites.Selected) and OIDC Token |

The official router (`using-n8n-skills-official`) lists `using-chw-custom-nodes` in its skill index, so the SessionStart hook points agents at the CHW skills too. Source docs live in [bcgov/common-hosted-workflow](https://github.com/bcgov/common-hosted-workflow/tree/main/docs); when a CHW node changes there, update the matching `chw-*` reference.

### Keeping the fork current

```bash
git remote add upstream https://github.com/n8n-io/skills.git   # once
git fetch upstream && git merge upstream/main
```

Fork-only edits to upstream files, which may conflict on merge:

| File | Change |
|---|---|
| `skills/using-n8n-skills-official/SKILL.md` | One skill-index row and one red-flag row for `using-chw-custom-nodes` |
| `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json` | Marketplace name `bcgov-chw` (avoids clashing with the upstream `n8n-io` marketplace) |
| `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.antigravity-plugin/plugin.json` | `homepage` / `repository` point to this fork |
| `tests/plugins.test.mjs` | Expected skill count (21) |
| `README.md` | Fork install instructions and this section |

After a merge, run `npm test` (or `pnpm test`).


## How it works

Each skill is a markdown file. Frontmatter tells the agent when to load it. Claude Code and Codex load the router through SessionStart hooks; PreToolUse hooks pull matching skills back into context before high-impact MCP calls. Antigravity uses an always-on rule to load its entry skill. It's all just markdown. Disagree with a call? Fork it.

## Related

- [Connect to the n8n MCP server](https://docs.n8n.io/build/ways-of-building-workflows/connect-to-n8n-mcp-server/?utm_source=github&utm_medium=readme&utm_campaign=official-skills-repo)
- [n8n](https://n8n.io?utm_source=github&utm_medium=readme&utm_campaign=official-skills-repo)

## Contributing

See [CLAUDE.md](./CLAUDE.md), the contributing guide for humans and AI agents alike. **Open an issue first.** We don't accept PRs that haven't been discussed in an issue.

**Looking for contributors:** feature parity plugins for other coding agents (Cursor, OpenCode, etc.). The skills are just markdown, the work is wrapping them so they activate in those harnesses the way they do in Claude Code.

## License

Apache 2.0. See [LICENSE](./LICENSE).
