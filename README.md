# Paddle agent skills

[Paddle Billing](https://developer.paddle.com/?utm_source=dx&utm_medium=paddle-agent-skills) is the developer-first merchant of record, designed for modern SaaS, AI, mobile app, and digital product businesses. We take care of payments, tax, subscriptions, and metrics with one unified API that does it all.

This repo contains a collection of agent skills that help you implement Paddle in your product. Load them into Claude Code, Codex, Cursor, Gemini CLI, or any agentic coding tool that supports the skills format and your assistant gains step-by-step guidance for the most common Paddle integration tasks.

> **Important:** These skills are written for Paddle Billing. They don't cover Paddle Classic. If you're working with Paddle Classic, see the [Paddle Classic dev docs](https://classic.paddle.com/?utm_source=dx&utm_medium=paddle-agent-skills).

## What's included

A batch of skills covering the most common Paddle integration tasks:

- **[`paddle-billing-history`](skills/billing-history/SKILL.md)** — show authenticated customers their past Paddle transactions with invoice download links.
- **[`paddle-catalog-setup`](skills/catalog-setup/SKILL.md)** — create the Paddle products and prices that other skills depend on.
- **[`paddle-checkout-web`](skills/checkout-web/SKILL.md)** — add a Paddle Checkout (overlay or inline) to a Next.js app, with event handling and customer pre-fill.
- **[`paddle-customer-portal`](skills/customer-portal/SKILL.md)** — mint authenticated customer portal sessions so users can self-serve subscriptions, payment methods, and invoices.
- **[`paddle-migrate-lemon-squeezy`](skills/migrate-lemon-squeezy/SKILL.md)** — move a Lemon Squeezy integration to Paddle: audit the codebase, inventory the store, map the catalog and webhooks, rebuild license keys, and prepare the subscriber file for a Paddle-assisted migration.
- **[`paddle-onboarding`](skills/onboarding/SKILL.md)** — check your account's onboarding status in sandbox or live, see what's missing against the go-live checklist, and fix the gaps the API allows.
- **[`paddle-pricing-pages`](skills/pricing-pages/SKILL.md)** — render country-localized prices using `Paddle.PricePreview()`, with billing frequency toggle and currency formatting.
- **[`paddle-sandbox-testing`](skills/sandbox-testing/SKILL.md)** — exercise the integration end-to-end in the Paddle sandbox: test cards, webhook simulator, local tunnels.
- **[`paddle-subscription-cancel`](skills/subscription-cancel/SKILL.md)** — build a "cancel at end of period" flow with the right ownership checks and webhook reconciliation.
- **[`paddle-subscription-sync`](skills/subscription-sync/SKILL.md)** — mirror Paddle subscription and customer state into your database via webhooks.
- **[`paddle-subscription-update`](skills/subscription-update/SKILL.md)** — upgrade, downgrade, or change subscription items via the API with proration handling.
- **[`paddle-usage-based-billing`](skills/usage-based-billing/SKILL.md)** — add usage-based billing (early access) to a Next.js app: usage balance units, meters, price allowances, usage events, and balance checks.
- **[`paddle-usage-based-billing-ui`](skills/usage-based-billing-ui/SKILL.md)** — show customers their live usage balances and a usage notification in a Next.js app, with `@paddle/usage-billing-react` and paddle-ui components.
- **[`paddle-webhooks`](skills/webhooks/SKILL.md)** — receive and verify Paddle webhooks in a Next.js Route Handler, with idempotency and retry handling.

Each skill lives in its own directory under [`skills/`](skills) and ships with a `SKILL.md` containing the skill's frontmatter and instructions. The same skills are mirrored into each provider's plugin folder under [`providers/`](providers) by [`scripts/sync-skills.mjs`](scripts/sync-skills.mjs) — see [CONTRIBUTING.md](CONTRIBUTING.md) for the layout.

## Install as a Claude Code plugin

The Paddle plugin is listed in Paddle's plugin marketplace, which lives in this repo. Inside [Claude Code](https://claude.com/claude-code), run:

```text
/plugin marketplace add PaddleHQ/paddle-agent-skills
/plugin install paddle@paddle-agent-skills
```

Then ask Claude something Paddle-shaped, like "help me verify a Paddle webhook in Next.js," and the relevant skill is selected automatically.

The sandbox MCP server needs your Paddle sandbox API key ([how to get one](#sandbox-set-an-api-key)). After installing, run this command and paste your key when prompted:

```text
/plugin configure paddle@paddle-agent-skills
```

Claude Code stores the key in its credential store (the macOS Keychain, or `~/.claude/.credentials.json` on Linux and Windows), so no shell environment variables are needed. The live MCP server authorizes with OAuth in your browser, so it needs no key.

To update later, run `/plugin marketplace update paddle-agent-skills`.

## Install as a Codex plugin

From your terminal, run:

```sh
codex plugin marketplace add PaddleHQ/paddle-agent-skills
```

Then install the `paddle` plugin from the Codex plugin directory.

## Install as a Cursor plugin

Cursor doesn't have a `/plugin install` style command yet, so install via the skills CLI (which adds skill files to your project) and the Cursor MCP deeplinks (which wire up the Paddle MCP servers).

```sh
pnpm dlx skills add https://developer.paddle.com/
```

See the [Cursor setup guide](https://developer.paddle.com/get-started/ai/cursor) for the MCP deeplinks and a Paddle rules file.

## Install as a Gemini CLI extension

From your terminal, run:

```sh
gemini extensions install PaddleHQ/paddle-agent-skills
```

Gemini auto-discovers the bundled [`skills/`](skills) directory at the extension root and wires up the docs and Paddle MCP servers via [`gemini-extension.json`](gemini-extension.json). Export `PADDLE_SANDBOX_API_KEY` for the sandbox server (see [Connect the Paddle MCP servers](#connect-the-paddle-mcp-servers)); the live server authorizes with OAuth.

> **Note:** Since June 18, 2026, Gemini CLI only serves paid Gemini API keys and Gemini Code Assist Standard and Enterprise licenses. Google recommends that everyone else moves to [Antigravity CLI](https://antigravity.google/docs/cli/gcli-migration/). To bring this extension across, install it with Gemini CLI, then run `agy plugin import gemini` to convert it to an Antigravity plugin. Antigravity CLI has an [open issue](https://github.com/google-antigravity/antigravity-cli/issues/25) with OAuth for HTTP MCP servers, so `paddle-docs` and `paddle-live` might not connect there yet.

## Connect the Paddle MCP servers

All of the plugins wire up the same three MCP servers. How you authenticate depends on the environment:

| MCP server       | URL                                  | Authentication                    |
| ---------------- | ------------------------------------ | --------------------------------- |
| `paddle-docs`    | `https://paddlehq.mcp.kapa.ai`       | Google or GitHub sign-in          |
| `paddle-sandbox` | `https://sandbox-mcp.paddle.com/mcp` | Sandbox API key                   |
| `paddle-live`    | `https://mcp.paddle.com/mcp`         | OAuth (authorize in your browser) |

You only need the environments you use. The skills default to sandbox unless you've explicitly opted into live, so the sandbox key is the one to set up first.

`paddle-docs` is hosted by [Kapa.ai](https://kapa.ai) and needs no Paddle credentials. It does ask you to sign in with Google or GitHub the first time you connect, which Kapa uses only for per-user rate limiting and abuse prevention — it requests the `openid` scope from Google and no scopes at all from GitHub. In Codex, start the sign-in with `codex mcp login paddle-docs` (Codex 0.107 or later).

### Sandbox: set an API key

`paddle-sandbox` authenticates with a sandbox API key. Generate one at **Paddle > My account > Settings > Authentication** in the [sandbox dashboard](https://sandbox-vendors.paddle.com/settings/authentication) (keys are prefixed `pdl_sdbx_`), granting the permissions you want the agent to use.

How you supply it depends on the tool:

- **Claude Code** — run `/plugin configure paddle@paddle-agent-skills` and paste the key. Claude Code stores it in its credential store (the macOS Keychain, or `~/.claude/.credentials.json` on Linux and Windows). No shell setup. (See [Install as a Claude Code plugin](#install-as-a-claude-code-plugin).)
- **Codex** and **Gemini CLI** — read the key from the process environment of whatever launches your editor. Set it in your shell profile:

  ```sh
  export PADDLE_SANDBOX_API_KEY=pdl_sdbx_...
  ```

  Restart your editor afterwards so the MCP server picks it up.

- **Cursor** — you paste the key into the install deeplink. (See the [Cursor setup guide](https://developer.paddle.com/get-started/ai/cursor).)

See [`.env.example`](./.env.example) for the full list of variables and inline guidance.

### Live: authorize with OAuth

`paddle-live` authorizes with OAuth, so there's no key to create or store. The first time your agent uses the server, your client opens a browser window to sign in to Paddle and approve access. Depending on the client you may need to trigger this manually — Claude Code and Gemini CLI use `/mcp`, Codex uses `codex mcp login paddle-live`.

An OAuth connection starts with **read** access to what your Paddle user's role permits. To let the agent make changes in live, grant write permissions under **Paddle > Connectors > MCPs**, where you can also review or revoke connections.

If a browser sign-in isn't practical (an automated environment, for example), `paddle-live` also accepts a live API key as a Bearer token. See the [Paddle MCP server docs](https://developer.paddle.com/sdks/ai/paddle-mcp) for that configuration.

### Picking the right MCP at runtime

With both servers connected, the agent sees two parallel toolsets. Be explicit in your prompts about which environment you mean. For example, "create a product in sandbox" routes to `paddle-sandbox`; "create the equivalent product in live" routes to `paddle-live`. Sandbox keys only authenticate against the sandbox URL, so a mismatch surfaces as an auth failure.

## Use the Paddle CLI

The skills that set up or check your Paddle account can also use the [Paddle CLI](https://developer.paddle.com/sdks/cli) (`paddle`, v0.2.0 or later). If the MCP servers aren't connected but `paddle` is installed and logged in, the agent runs the commands itself with your saved login. The CLI is also the way to run Paddle tasks from scripts and CI/CD pipelines, like the webhook simulator check in `sandbox-testing`.

The CLI starts in your live account, so log in to sandbox with an API key:

```bash
paddle login --environment sandbox --api-key YOUR_SANDBOX_API_KEY
```

A live login with OAuth gives the CLI everything your Paddle user's role allows, including changes, so the skills ask before every live change. For CI/CD, use an API key with only the permissions the pipeline needs, set as `PADDLE_API_KEY` with `PADDLE_ENVIRONMENT`.

## Use the skills outside a plugin

Skills also work in any agentic tool that supports the agent-skills format. Use the [`skills` CLI](https://github.com/vercel-labs/skills) to add them to your project:

```sh
pnpm dlx skills add https://developer.paddle.com/
```

You can also add skills manually by copying the contents of a skill's directory into your project's `.agents/skills/` directory, or a global `~/.agents/skills/` directory to share across projects.

## Contributing

Found a bug or want to suggest an improvement? See [CONTRIBUTING.md](CONTRIBUTING.md) and open an issue.

## Get help

For help with your Paddle integration, contact our support team at [sellers@paddle.com](mailto:sellers@paddle.com).

For feedback about Paddle's developer experience or these skills specifically, contact the Paddle DX team at [team-dx@paddle.com](mailto:team-dx@paddle.com).

## Learn more

- [Paddle developer docs](https://developer.paddle.com/?utm_source=dx&utm_medium=paddle-agent-skills)
- [Paddle agent skills](https://developer.paddle.com/sdks/ai/agent-skills?utm_source=dx&utm_medium=paddle-agent-skills)
- [Paddle docs MCP server](https://developer.paddle.com/sdks/ai/docs-mcp?utm_source=dx&utm_medium=paddle-agent-skills)
- [Paddle MCP server](https://developer.paddle.com/sdks/ai/paddle-mcp?utm_source=dx&utm_medium=paddle-agent-skills)
- [Sign up for Paddle Billing](https://login.paddle.com/signup?utm_source=dx&utm_medium=paddle-agent-skills)
