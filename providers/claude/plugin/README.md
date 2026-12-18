# Paddle

[Paddle Billing](https://developer.paddle.com/?utm_source=dx&utm_medium=paddle-agent-skills) is the developer-first merchant of record for SaaS, AI, mobile app, and digital product businesses. Paddle takes care of payments, tax, subscriptions, and metrics with one API.

This plugin gives Claude step-by-step skills for the most common Paddle Billing integration tasks, and connects the Paddle docs and Paddle API MCP servers so Claude can check the latest docs and work in your sandbox or live account.

These skills are written for Paddle Billing. They don't cover Paddle Classic.

For setup details, see the [Paddle documentation for Claude Code](https://developer.paddle.com/get-started/ai/claude-code/?utm_source=dx&utm_medium=paddle-agent-skills).

## Install

Install the plugin from the Claude plugin directory, or from Paddle's marketplace in Claude Code:

```text
/plugin install paddle --marketplace PaddleHQ/paddle-agent-skills
```

On Claude Code versions before 2.1.275, add the marketplace first with `/plugin marketplace add PaddleHQ/paddle-agent-skills`, then run `/plugin install paddle@paddle-agent-skills`.

## Skills

- **billing-history**: show signed-in customers their past transactions, with invoice download links.
- **catalog-setup**: create the Paddle products and prices that the other skills depend on.
- **checkout-web**: add an overlay or inline Paddle Checkout to a Next.js app, with event handling and customer pre-fill.
- **customer-portal**: create authenticated customer portal sessions, so customers can manage subscriptions, payment methods, and invoices.
- **migrate-lemon-squeezy**: move a Lemon Squeezy integration to Paddle, from codebase audit to the subscriber file for a Paddle-assisted migration.
- **onboarding**: check an account's onboarding status in sandbox or live against the go-live checklist, and fix the gaps the API allows.
- **pricing-pages**: show localized prices with `Paddle.PricePreview()`, a billing frequency toggle, and currency formatting.
- **sandbox-testing**: test the integration end to end in the Paddle sandbox, with test cards, the webhook simulator, and local tunnels.
- **subscription-cancel**: build a cancel-at-end-of-period flow with ownership checks and webhook reconciliation.
- **subscription-sync**: keep subscription and customer state in your database in step with Paddle through webhooks.
- **subscription-update**: upgrade, downgrade, or change subscription items, with proration handling.
- **usage-based-billing**: add usage-based billing (early access) to a Next.js app: meters, usage events, allowances, and balance checks.
- **usage-based-billing-ui**: show customers their live usage balances and usage notifications in a Next.js app.
- **webhooks**: receive and verify Paddle webhooks in a Next.js Route Handler, with idempotency and retry handling.

Ask Claude something Paddle-shaped, like "help me verify a Paddle webhook in Next.js," and it picks the right skill.

## MCP servers

The plugin connects to three remote MCP servers. It has no hooks, scripts, or local servers of its own.

| MCP server       | URL                                | Run by  | Authentication                    |
| ---------------- | ---------------------------------- | ------- | --------------------------------- |
| `paddle-docs`    | https://paddlehq.mcp.kapa.ai       | Kapa.ai | Google or GitHub sign-in          |
| `paddle-sandbox` | https://sandbox-mcp.paddle.com/mcp | Paddle  | Sandbox API key                   |
| `paddle-live`    | https://mcp.paddle.com/mcp         | Paddle  | OAuth (authorize in your browser) |

- **`paddle-docs`** searches the Paddle developer docs. It's hosted for Paddle by [Kapa.ai](https://kapa.ai), and it receives the questions Claude asks about the docs. The first time you connect, it asks you to sign in with Google or GitHub, which Kapa uses only for per-user rate limiting and abuse prevention. It requests the `openid` scope from Google and no scopes from GitHub. It needs no Paddle credentials.
- **`paddle-sandbox`** calls the Paddle API in your sandbox account. It needs a sandbox API key (prefixed `pdl_sdbx_`). Create one under **Paddle > My account > Settings > Authentication** in the [sandbox dashboard](https://sandbox-vendors.paddle.com/settings/authentication), granting only the permissions you want Claude to use. Then, in Claude Code, run `/plugin configure paddle@paddle-agent-skills` and paste the key. Claude Code stores it in its credential store (the macOS Keychain, or `~/.claude/.credentials.json` on Linux and Windows).
- **`paddle-live`** calls the Paddle API in your live account. It authorizes with OAuth, so there's no key to store. The first time Claude uses it, your browser opens to sign in to Paddle and approve access. Connections start with read access. Grant write access, or review and revoke connections, under **Paddle > Connectors > MCPs**.

The skills default to sandbox and ask before every change in live. You only need to connect the environments you use.

## Data and privacy

The plugin sends data only to the three MCP servers above, and only when Claude calls one of their tools. Requests to `paddle-sandbox` and `paddle-live` contain the API calls Claude makes for you, such as creating a product or reading a subscription. Requests to `paddle-docs` contain docs search questions. The plugin doesn't collect or store anything itself.

If the [Paddle CLI](https://developer.paddle.com/sdks/cli?utm_source=dx&utm_medium=paddle-agent-skills) is installed and logged in, some skills can run `paddle` commands instead of using the MCP servers. Those commands call the Paddle API with your saved CLI login.

- [Paddle privacy policy](https://www.paddle.com/legal/privacy)
- [Paddle MCP server docs](https://developer.paddle.com/sdks/ai/paddle-mcp?utm_source=dx&utm_medium=paddle-agent-skills)
- [Paddle docs MCP server](https://developer.paddle.com/sdks/ai/docs-mcp?utm_source=dx&utm_medium=paddle-agent-skills)

## Support

For help with your Paddle integration, contact [sellers@paddle.com](mailto:sellers@paddle.com). For feedback on the plugin or the skills, open an issue in [PaddleHQ/paddle-agent-skills](https://github.com/PaddleHQ/paddle-agent-skills/issues) or email [team-dx@paddle.com](mailto:team-dx@paddle.com).

To report a security vulnerability, see the [Paddle Vulnerability Disclosure Policy](https://www.paddle.com/vulnerability-disclosure-policy).

## License

[Apache-2.0](https://github.com/PaddleHQ/paddle-agent-skills/blob/main/LICENSE)
