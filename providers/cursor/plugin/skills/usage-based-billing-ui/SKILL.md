---
name: paddle-usage-based-billing-ui
description: Show customers their Paddle usage balances in a Next.js app and let them manage billing — `@paddle/usage-billing-react` and `@paddle/usage-billing-js`, the session-scoped wallet and customer auth token routes, `PaddleUBBProvider` and `PaddleWallet`, the paddle-ui usage registry components, and a "Manage billing" button that opens Paddle's billing embed.
---

# Show usage balances and manage billing in a Next.js app (early access)

## When to use this skill

Use this skill when an app already bills with usage-based billing and the user wants customers to see what they've used and have left, get warned before they run out, and change their plan or payment method without leaving the app.

It adds:

- **Live balances** from Paddle, through a wallet route on your server, shown with paddle-ui's usage balance card.
- **A usage notification** when a balance crosses 80%, 95%, or 100% used.
- **A "Manage billing" button** that opens Paddle's billing embed in a dialog, authorized with a customer auth token your server mints when the customer opens it.

Pair with:

- `usage-based-billing` — do this first. It creates the units, meters, and prices with allowances, sets up `getPaddleInstance()`, and records usage. This skill only reads balances and opens the embed.
- `subscription-sync` — map your signed-in users to Paddle customer IDs. Both routes in this skill need it.
- `customer-portal` — the hosted portal, for subscription management that the billing embed doesn't cover.

## Early access (beta) status

Usage-based billing is in early access (beta), so fields and behavior may change before general release. The facts in `usage-based-billing`'s "Early access (beta) status and tooling" section apply here too. Fetch the latest version of both skills before you start, if you can.

## How it fits together

```
Paddle API ── @paddle/paddle-node-sdk ── your server
                                           │ GET  /api/paddle-ubb/wallet               balances, for the signed-in customer
                                           │ POST /api/paddle-ubb/customer-auth-token  only when the customer opens billing
browser: <PaddleUBBProvider><PaddleWallet> ┘
           reads   → your wallet route, shown with paddle-ui components
           changes → Paddle's billing embed (an iframe), authorized by the customer auth token
```

The browser never calls the Paddle API, and never sees your API key. It reads balances from your own route. Changes, like a plan change or a new payment method, happen inside Paddle's embed, not in your code.

| Package                       | Use it from                                       | What's in it                                                                                                                              |
| ----------------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `@paddle/paddle-node-sdk`     | Server code only                                  | `usageBalances`, `usageBalanceUnits`, and `customers.generateAuthToken()`                                                                 |
| `@paddle/usage-billing-react` | Client components only (a `"use client"` module)  | `PaddleUBBProvider`, `usePaddleUBB`, `PaddleWallet`, `useWallet`, `useUsageBalance`, `PaddleEmbedFrame`, and the `CustomerAuthToken` type |
| `@paddle/usage-billing-js`    | Anywhere, including server code                   | Types like `Wallet` and `WalletBalance`, usage helpers, and `openEmbedDialog()` and `mountEmbed()` for apps without React                 |
| paddle-ui registry components | Client components, copied into your app by shadcn | `UsageBalanceCard`, `PaddleUsageBalanceCard`, `UsageNotification`, and `PaddleUsageNotification`. There's no package to import from.      |

`@paddle/usage-billing-react` installs `@paddle/usage-billing-js` for you.

## Prerequisites

You need:

- The `usage-based-billing` skill done, so customers have usage balances after checkout.
- `@paddle/paddle-node-sdk` 3.11.0 or later, and the `getPaddleInstance()` helper from that skill.
- An API key with `usage_balance.read`, `usage_balance_unit.read`, and `customer_auth_token.write`.
- React 18 or later. The paddle-ui components need Tailwind CSS v4 and a shadcn `components.json`. Step 5 covers apps that don't have them.
- Your domain approved for the billing embed. Paddle only lets approved origins frame it, so ask your Paddle contact to add your local, preview, and production origins during early access.

```bash
NEXT_PUBLIC_PADDLE_ENV=sandbox             # or "production". Also picks the billing embed's host.
PADDLE_API_KEY=pdl_sdbx_apikey_...         # server-side only; never expose to the browser
```

## Step 1: Install the packages

```bash
npm install @paddle/usage-billing-react server-only
```

There's no stylesheet to import. The billing dialog brings its own styles in a shadow root, so your CSS can't affect it.

Both routes need the signed-in user's Paddle customer ID. Add a helper that reads it from your session, never from the request:

```ts
// utils/paddle/get-paddle-customer-id.ts
import "server-only";

// Returns the signed-in user's Paddle customer ID (ctm_...), or null if there's no session
// or the user isn't a Paddle customer yet. Look it up from your auth session and the
// customers table that subscription-sync keeps up to date.
export async function getPaddleCustomerId(): Promise<string | null> {
  // Replace with your app's own session lookup.
  throw new Error("getPaddleCustomerId is not implemented");
}
```

## Step 2: Add the wallet route

`PaddleWallet` reads `/api/paddle-ubb/wallet` by default. It needs `{ data: Wallet }` for the signed-in customer, or an error status with `{ error: { code, detail } }`:

```ts
// app/api/paddle-ubb/wallet/route.ts
import { connection } from "next/server";
import type { Wallet } from "@paddle/usage-billing-js";
import { getPaddleInstance } from "@/utils/paddle/get-paddle-instance";
import { getPaddleCustomerId } from "@/utils/paddle/get-paddle-customer-id";

const NO_STORE = { "Cache-Control": "private, no-store" };

async function all<T>(items: AsyncIterable<T>): Promise<T[]> {
  const out: T[] = [];
  for await (const item of items) out.push(item);
  return out;
}

export async function GET() {
  // Balances are per customer, so never prerender this route at build time.
  await connection();

  const customerId = await getPaddleCustomerId();
  if (!customerId) {
    return Response.json(
      { error: { code: "unauthorized", detail: "No customer for this session" } },
      { status: 401, headers: NO_STORE },
    );
  }

  try {
    const paddle = getPaddleInstance();
    const usageBalances = await all(paddle.usageBalances.list(customerId));
    const unitIds = [...new Set(usageBalances.map((b) => b.usageBalanceUnitId))];
    // Include archived units, so balances on retired units still get a name.
    const units = unitIds.length
      ? await all(paddle.usageBalanceUnits.list({ id: unitIds, status: ["active", "archived"] }))
      : [];

    const wallet: Wallet = {
      customerId,
      balances: usageBalances.map((b) => ({
        ...b,
        unit: units.find((u) => u.id === b.usageBalanceUnitId) ?? null,
      })),
      fetchedAt: new Date().toISOString(),
    };
    return Response.json({ data: wallet }, { headers: NO_STORE });
  } catch (error) {
    console.error("Paddle wallet request failed", error);
    // Paddle's error details can include IDs from other requests, so keep them server-side.
    return Response.json(
      { error: { code: "ubb_request_failed", detail: "Could not load usage balances" } },
      { status: 502, headers: NO_STORE },
    );
  }
}
```

- **Take the customer from the session.** If the route reads a customer ID from the query or body, anyone can read any customer's balances.
- **`private, no-store`** stops a CDN or the browser from serving one customer's balances to another, or serving stale ones.

## Step 3: Add the customer auth token route

The customer auth token is the billing embed's only credential. It identifies your account and the customer. The provider calls this route when the customer opens billing, never on page load, and needs `{ data: { customerAuthToken, expiresIn } }`, with `expiresIn` in seconds:

```ts
// app/api/paddle-ubb/customer-auth-token/route.ts
import { getPaddleInstance } from "@/utils/paddle/get-paddle-instance";
import { getPaddleCustomerId } from "@/utils/paddle/get-paddle-customer-id";

const NO_STORE = { "Cache-Control": "private, no-store" };

export async function POST() {
  const customerId = await getPaddleCustomerId();
  if (!customerId) {
    return Response.json(
      { error: { code: "unauthorized", detail: "No customer for this session" } },
      { status: 401, headers: NO_STORE },
    );
  }

  try {
    const { customerAuthToken, expiresAt } =
      await getPaddleInstance().customers.generateAuthToken(customerId);
    // Work out the seconds left on the server, so a wrong browser clock can't keep an expired token.
    const expiresIn = Math.max(0, Math.floor((Date.parse(expiresAt) - Date.now()) / 1000));
    return Response.json({ data: { customerAuthToken, expiresIn } }, { headers: NO_STORE });
  } catch (error) {
    console.error("Paddle customer auth token request failed", error);
    return Response.json(
      { error: { code: "customer_auth_token_failed", detail: "Could not open billing" } },
      { status: 502, headers: NO_STORE },
    );
  }
}
```

Use `POST`, so the token is never prefetched, cached, or logged as a URL. Don't store tokens: mint a new one each time the provider asks.

## Step 4: Add the provider

Wrap the signed-in part of your app in `PaddleUBBProvider` and `PaddleWallet`, in a client component:

```tsx
// components/paddle/billing-providers.tsx
"use client";

import type { ReactNode } from "react";
import {
  PaddleUBBProvider,
  PaddleWallet,
  type CustomerAuthToken,
} from "@paddle/usage-billing-react";
import { UsageToast } from "@/components/paddle/usage-toast";

async function getCustomerAuthToken(): Promise<CustomerAuthToken> {
  const response = await fetch("/api/paddle-ubb/customer-auth-token", { method: "POST" });
  if (!response.ok) throw new Error(`Customer auth token request failed (${response.status})`);
  return ((await response.json()) as { data: CustomerAuthToken }).data;
}

// Module scope: a new object on each render makes the provider refetch everything.
const embed = {
  environment: process.env.NEXT_PUBLIC_PADDLE_ENV === "production" ? "production" : "sandbox",
  getCustomerAuthToken,
} as const;

export function BillingProviders({ children }: { children: ReactNode }) {
  return (
    <PaddleUBBProvider embed={embed}>
      <PaddleWallet>
        {children}
        <UsageToast />
      </PaddleWallet>
    </PaddleUBBProvider>
  );
}
```

Render it from the layout that only signed-in users see, like `app/(dashboard)/layout.tsx`, not the root layout. Signed-out visitors would get a `401` from the wallet route on every page.

- **Tokens.** The provider calls `getCustomerAuthToken` the first time billing opens. It keeps the token in memory and reuses it until less than 5 minutes are left, then fetches a new one.
- **Switching accounts.** The provider and its cached token belong to one customer. If users can switch accounts without a full page load, render `<BillingProviders key={userId}>` from a server component, so it remounts and clears the token.
- **Optional `embed` settings.** `theme: { mode: "dark" }` to match a dark app, `readyTimeoutMs` (10000 by default) for how long to wait for the embed to load, and `onError` to report errors to your monitoring.
- **Server-rendered first paint.** To skip the wallet's first client fetch, build the same `Wallet` on the server and pass it as `<PaddleWallet initialWallet={wallet}>`.

## Step 5: Add the paddle-ui registry components

paddle-ui is a shadcn registry. `shadcn add` copies each component's source into your app, so you import it from your own `components` folder, not a package.

**If the app has no `components.json`,** run `npx shadcn@latest init` first. In an existing app that doesn't use Tailwind CSS, `init` rewrites the global CSS and can restyle the whole app. Ask the user before running it, and compare existing pages before and after.

Add the `@paddle` registry to `components.json`:

```json
{
  "registries": {
    "@paddle": "https://developer.paddle.com/r/{name}.json"
  }
}
```

Then add the components:

```bash
npx shadcn@latest add @paddle/usage-balance-card @paddle/usage-notification
```

This also adds `@paddle/usage-meter`, `@paddle/usage-helpers`, and the shadcn primitives they use, like `card`, `button`, and `progress`. Imports below use the default `components` alias, `@/components`. Change them if your `components.json` uses another alias.

| Registry item                    | What it adds                                                                                                                                                 |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `@paddle/usage-balance-card`     | `UsageBalanceCard`, with a meter for each balance and optional "Change plan" and "Top up" buttons, and `PaddleUsageBalanceCard`, which takes Paddle balances |
| `@paddle/usage-notification`     | `UsageNotification`, a toast or inline notice for a balance that's running low, and `PaddleUsageNotification`                                                |
| `@paddle/usage-balance-overview` | Optional. The usage balance card with a table of where each balance comes from.                                                                              |
| `@paddle/usage-meter`            | One balance as a meter. Added for you by the card.                                                                                                           |

Treat the added files as vendored. `shadcn add --overwrite` replaces them, so wrap them in your own components instead of editing them.

## Step 6: Show live balances

Feed the card from the wallet:

```tsx
// components/paddle/usage-balances.tsx
"use client";

import { usePaddleUBB, useWallet, type EmbedStatus } from "@paddle/usage-billing-react";
import { PaddleUsageBalanceCard } from "@/components/paddle-usage-balance-card";
import { UsageBalanceCard } from "@/components/usage-balance-card";

const OPENING: EmbedStatus[] = ["authorizing", "loading"];

export function UsageBalances() {
  const { wallet, balances, status, error, refresh } = useWallet();
  const { openEmbed, embedStatus, embedView } = usePaddleUBB();

  if (!wallet) {
    // With no balances, the card shows a loading skeleton.
    return status === "error" ? (
      <UsageBalanceCard message={error?.message ?? "Couldn't load your usage."} onRetry={refresh} />
    ) : (
      <UsageBalanceCard />
    );
  }

  return (
    <PaddleUsageBalanceCard
      usageBalances={balances.map((b) => ({ usageBalance: b, usageBalanceUnit: b.unit }))}
      emptyMessage="Subscribe to a plan to get usage."
      onChangePlan={() => openEmbed("change-plan")}
      changePlanPending={embedView === "change-plan" && OPENING.includes(embedStatus)}
    />
  );
}
```

- **One balance.** Use `useUsageBalance(usageBalanceUnitId)` to get the balance for a unit from `usage-config.ts`, and pass it to `PaddleUsageMeter` from `@/components/paddle-usage-meter`.
- **Renewal date.** Pass the customer's subscription to `PaddleUsageBalanceCard` as `subscription` to show when the allowance renews. The wallet doesn't include it, so load it on the server.
- **Top-ups.** Only pass `onTopUp={() => openEmbed("top-up")}` if the account has top-ups. They aren't part of usage-based billing early access (beta).

## Step 7: Show a usage notification

`PaddleWallet` works out the most urgent notification across all balances, at 80%, 95%, and 100% used, and remembers dismissals. Render it once, inside `PaddleWallet`. Step 4 already does:

```tsx
// components/paddle/usage-toast.tsx
"use client";

import { usePaddleUBB, useWallet } from "@paddle/usage-billing-react";
import { UsageNotification } from "@/components/usage-notification";

export function UsageToast() {
  const { notification, dismissNotification } = useWallet();
  const { openEmbed } = usePaddleUBB();
  if (!notification) return null;
  return (
    <UsageNotification
      notification={notification}
      placement="bottom-left"
      onDismiss={dismissNotification}
      onUpgrade={() => openEmbed("change-plan")}
    />
  );
}
```

- **Different thresholds:** `<PaddleWallet notificationThresholds={[90, 100]}>`.
- **From a webhook:** if you store `usage_balance.depleted` (see `usage-based-billing`), pass it as `<PaddleWallet notification={...}>` to override the thresholds. `null` turns notifications off.
- **A dismissal holds until the next threshold.** Each notification's `id` is per balance and threshold, so a customer who dismisses the 80% warning still sees the 95% one.

## Step 8: Add a "Manage billing" button

`openEmbed(view)` fetches a customer auth token, then opens Paddle's billing embed in a dialog. The views are `billing`, `change-plan`, `payment-method`, and `top-up`. Use `button` from the shadcn primitives the registry added:

```tsx
// components/paddle/manage-billing-button.tsx
"use client";

import { usePaddleUBB } from "@paddle/usage-billing-react";
import { Button } from "@/components/ui/button";

export function ManageBillingButton() {
  const { openEmbed, embedStatus, embedView, embedError } = usePaddleUBB();
  const opening =
    embedView === "billing" && (embedStatus === "authorizing" || embedStatus === "loading");

  return (
    <>
      <Button
        onClick={opening ? undefined : () => openEmbed("billing")}
        aria-disabled={opening || undefined}
      >
        {opening ? "Opening…" : "Manage billing"}
      </Button>
      {embedStatus === "error" && embedView === "billing" && (
        <p role="alert">Couldn't open billing: {embedError?.message}</p>
      )}
    </>
  );
}
```

- **`embedStatus`** goes `authorizing` (fetching the token), then `loading` (the dialog is hidden while the embed loads), then `open`. It's `error` if either step fails, and clicking again retries.
- **Use `aria-disabled`, not `disabled`,** while it opens. A disabled button loses focus, so the dialog can't return focus to it when it closes.
- **Balances refresh on their own.** When the customer changes something in the embed, the provider refetches the wallet.

To show an embed in the page instead of a dialog, use `<PaddleEmbedFrame page="invoices" />` or `<PaddleEmbedFrame page="billing" view="payment-method" />`. Pass `initialHeight` close to the embed's height so nothing shifts, `fallback` for a skeleton while it loads, and `renderError` for when it can't. Without React, use `openEmbedDialog()` and `mountEmbed()` from `@paddle/usage-billing-js`, and fetch a new token from your route each time the customer opens billing.

## Step 9: Refresh after recording usage

Paddle applies usage events shortly after it accepts them, and the `usage-based-billing` outbox sends them in the background. So a single refetch straight after the metered action usually shows the old balance. In the client component that runs the action, refetch a few times after it returns:

```ts
const { invalidate } = usePaddleUBB();

async function onGenerate() {
  await generateReport(); // your Server Action that does the metered work
  for (const ms of [2_000, 5_000, 10_000]) setTimeout(invalidate, ms);
}
```

`invalidate()` refetches everything under the provider. `useWallet().refresh()` refetches only the wallet.

## Common pitfalls

- **Taking `customerId` from the request.** Anyone can then read any customer's balances or open their billing. Both routes must read it from the session.
- **Calling `@paddle/usage-billing-react` from a server component.** It's client-only, so you get "Attempted to call … from the server". Import it in a `"use client"` module.
- **Creating the `embed` object or a client inside a component.** A new object each render makes the provider refetch and drop its state. Keep it at module scope, or in `useMemo`.
- **Fetching a customer auth token on page load.** Tokens are then minted for customers who never open billing. Let the provider fetch them through `getCustomerAuthToken`.
- **Returning `expiresAt` to the provider.** It needs `expiresIn`, the seconds left. Work it out on the server.
- **Putting the provider in the root layout.** Signed-out pages call the wallet route and get a `401`.
- **Showing `used.subscription` and `used.total` as separate numbers.** They're always equal during early access (beta). The card shows the right figures.
- **Editing the paddle-ui files you added.** `shadcn add --overwrite` replaces your changes. Wrap them instead.
- **The embed shows a blank or refused frame.** Paddle hasn't approved the app's origin for the embed. Ask your Paddle contact, and include every origin you test from.

## Verify the integration

1. **Wallet route.** `curl -i http://localhost:3000/api/paddle-ubb/wallet` without a session returns `401`. Signed in as a customer with a usage balance, it returns `200`, `{ data: { customerId, balances, fetchedAt } }`, and `Cache-Control: private, no-store`. Each balance has a `unit` with a `name`.
2. **Token route.** `curl -i -X POST http://localhost:3000/api/paddle-ubb/customer-auth-token` without a session returns `401`. Signed in, it returns `{ data: { customerAuthToken, expiresIn } }`, with `expiresIn` a whole number of seconds.
3. **Build.** `next build` lists both routes as dynamic (`ƒ`).
4. **Balances.** The card shows a skeleton, then a meter for each balance. Record usage with the `usage-based-billing` worker, and the meter moves within a few seconds.
5. **Manage billing.** Loading the page doesn't call the token route. Clicking "Manage billing" calls it once, shows "Opening…", then opens the dialog. Closing and reopening within a few minutes doesn't call it again, and focus returns to the button after closing.
6. **Notification.** To preview it, temporarily pass `<PaddleWallet notification={{ id: "preview", level: "warning", usageBalanceId: "ubl_preview", usageBalanceUnitId: "ubu_preview", usedPercent: 92, used: 92, remaining: 8, allowance: 100, unitName: "credits" }}>`. Confirm it shows, dismisses, and its button opens the change plan view. Remove the override afterwards.
7. **Errors.** Stop the dev server's network to Paddle, or use an invalid API key. The card shows its error message with a retry button, and the button shows the error message instead of hanging.

## Related docs

- [`@paddle/usage-billing-react`](https://www.npmjs.com/package/@paddle/usage-billing-react) — the provider, wallet hooks, and embed components.
- [`@paddle/usage-billing-js`](https://www.npmjs.com/package/@paddle/usage-billing-js) — the wallet route contract, embed options, and `openEmbedDialog()` and `mountEmbed()` for apps without React.
- [Paddle UI components](https://developer.paddle.com/sdks/components/) — live previews and props for the usage registry components.
- [Generate a customer auth token](https://developer.paddle.com/api-reference/customers/generate-customer-authentication-token) — API reference.
- [Set up usage-based billing](https://developer.paddle.com/build/usage-based-billing.md) — the end-to-end tutorial and early access limitations.
- [Usage balances](https://developer.paddle.com/api-reference/usage-balances) and [Usage balance units](https://developer.paddle.com/api-reference/usage-balance-units) — API reference.
