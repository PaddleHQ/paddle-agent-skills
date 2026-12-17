---
name: paddle-usage-based-billing-ui
description: Show customers their live Paddle usage balances in a Next.js app — `@paddle/usage-billing-react` and `@paddle/usage-billing-js`, a session-scoped wallet route, `PaddleUBBProvider` and `PaddleWallet`, the paddle-ui usage registry components, usage notifications, and refreshing balances after recording usage.
---

# Show usage balances in a Next.js app (early access)

## When to use this skill

Use this skill when an app already bills with usage-based billing and the user wants customers to see what they've used and have left, and get warned before they run out.

It adds:

- **Live balances** from Paddle, through a wallet route on your server, shown with paddle-ui's usage balance card.
- **A usage notification** when a balance crosses 80%, 95%, or 100% used.
- **Balances that refresh** after your app records usage.

Pair with:

- `usage-based-billing` — do this first. It creates the units, meters, and prices with allowances, sets up `getPaddleInstance()`, and records usage events. This skill shows the balances those events draw down.
- `subscription-sync` — map your signed-in users to Paddle customer IDs. The wallet route needs it.
- `customer-portal` or `subscription-update` — let customers change their plan when they run low.

## Early access (beta) status

Usage-based billing is in early access (beta), so fields and behavior may change before general release. The facts in `usage-based-billing`'s "Early access (beta) status and tooling" section apply here too. Fetch the latest version of both skills before you start, if you can.

## How it fits together

```
Paddle API ── @paddle/paddle-node-sdk ── your server
                                           │ POST usage events   (usage-based-billing skill)
                                           │ GET  /api/paddle-ubb/wallet   balances, for the signed-in customer
browser: <PaddleUBBProvider><PaddleWallet> ┘
           shown with paddle-ui components
```

The browser never calls the Paddle API, and never sees your API key. It reads balances from your own wallet route, and your server records usage.

| Package                       | Use it from                                       | What's in it                                                                                                                                 |
| ----------------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `@paddle/paddle-node-sdk`     | Server code only                                  | `usageBalances` and `usageBalanceUnits` to read balances, and `usageEvents` to record usage                                                  |
| `@paddle/usage-billing-react` | Client components only (a `"use client"` module)  | `PaddleUBBProvider`, `usePaddleUBB`, `PaddleWallet`, `useWallet`, and `useUsageBalance`                                                      |
| `@paddle/usage-billing-js`    | Anywhere, including server code                   | Types like `Wallet` and `WalletBalance`, `createPaddleUBBClient()`, and usage helpers like `summarizeBalance()` and `getUsageNotification()` |
| paddle-ui registry components | Client components, copied into your app by shadcn | `UsageBalanceCard`, `PaddleUsageBalanceCard`, `UsageNotification`, and `PaddleUsageNotification`. There's no package to import from.         |

`@paddle/usage-billing-react` installs `@paddle/usage-billing-js` for you.

## Prerequisites

You need:

- The `usage-based-billing` skill done, so customers have usage balances after checkout.
- `@paddle/paddle-node-sdk` 3.11.0 or later, and the `getPaddleInstance()` helper from that skill.
- An API key with `usage_balance.read` and `usage_balance_unit.read`. The key from `usage-based-billing` already has both, since `usage_balance_unit.write` includes `read`.
- Next.js 15 or later (App Router). The wallet route uses `connection()` from `next/server`.
- React 18 or later. The paddle-ui components need Tailwind CSS v4 and a shadcn `components.json`. Step 4 covers apps that don't have them.

```bash
NEXT_PUBLIC_PADDLE_ENV=sandbox             # or "production"
PADDLE_API_KEY=pdl_sdbx_apikey_...         # server-side only; never expose to the browser
```

## Step 1: Install the packages

```bash
npm install @paddle/usage-billing-react server-only
```

The wallet route needs the signed-in user's Paddle customer ID. Add a helper that reads it from your session, never from the request:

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
- **A different path.** If the route can't live at `/api/paddle-ubb/wallet`, pass `client={createPaddleUBBClient({ walletEndpoint: "/your/path" })}` to the provider. Create the client once, at module scope.

## Step 3: Add the provider

Wrap the signed-in part of your app in `PaddleUBBProvider` and `PaddleWallet`, in a client component:

```tsx
// components/paddle/billing-providers.tsx
"use client";

import type { ReactNode } from "react";
import { PaddleUBBProvider, PaddleWallet } from "@paddle/usage-billing-react";
import { UsageToast } from "@/components/paddle/usage-toast";

export function BillingProviders({ children }: { children: ReactNode }) {
  return (
    <PaddleUBBProvider>
      <PaddleWallet>
        {children}
        <UsageToast />
      </PaddleWallet>
    </PaddleUBBProvider>
  );
}
```

Render it from the layout that only signed-in users see, like `app/(dashboard)/layout.tsx`, not the root layout. Signed-out visitors would get a `401` from the wallet route on every page.

- **One fetch for the whole page.** `PaddleWallet` loads the balances once and shares them, so a balance badge in the header and a card on the page don't fetch separately.
- **Switching accounts.** The provider belongs to one customer. If users can switch accounts without a full page load, render `<BillingProviders key={userId}>` from a server component, so it remounts and refetches.
- **Server-rendered first paint.** To skip the wallet's first client fetch, build the same `Wallet` on the server and pass it as `<PaddleWallet initialWallet={wallet}>`.

## Step 4: Add the paddle-ui registry components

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

| Registry item                    | What it adds                                                                                                                          |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `@paddle/usage-balance-card`     | `UsageBalanceCard`, with a meter for each balance and when the plan renews, and `PaddleUsageBalanceCard`, which takes Paddle balances |
| `@paddle/usage-notification`     | `UsageNotification`, a toast or inline notice for a balance that's running low, and `PaddleUsageNotification`                         |
| `@paddle/usage-balance-overview` | Optional. The usage balance card with a table of where each balance comes from.                                                       |
| `@paddle/usage-meter`            | One balance as a meter. Added for you by the card.                                                                                    |

Treat the added files as vendored. `shadcn add --overwrite` replaces them, so wrap them in your own components instead of editing them.

## Step 5: Show live balances

Feed the card from the wallet:

```tsx
// components/paddle/usage-balances.tsx
"use client";

import { useWallet } from "@paddle/usage-billing-react";
import { PaddleUsageBalanceCard } from "@/components/paddle-usage-balance-card";
import { UsageBalanceCard } from "@/components/usage-balance-card";

export function UsageBalances() {
  const { wallet, balances, status, error, refresh } = useWallet();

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
    />
  );
}
```

- **One balance.** Use `useUsageBalance(usageBalanceUnitId)` to get the balance for a unit from `usage-config.ts`, and pass it to `PaddleUsageMeter` from `@/components/paddle-usage-meter`.
- **Renewal date.** Pass the customer's subscription to `PaddleUsageBalanceCard` as `subscription` to show when the allowance renews. The wallet doesn't include it, so load it on the server.
- **A "Change plan" button.** Pass `onChangePlan` to send customers to your own upgrade flow, like a pricing page or a `customer-portal` link.

## Step 6: Show a usage notification

`PaddleWallet` works out the most urgent notification across all balances, at 80%, 95%, and 100% used, and remembers dismissals for the rest of the session. Render it once, inside `PaddleWallet`. Step 3 already does:

```tsx
// components/paddle/usage-toast.tsx
"use client";

import { useWallet } from "@paddle/usage-billing-react";
import { UsageNotification } from "@/components/usage-notification";

export function UsageToast() {
  const { notification, dismissNotification } = useWallet();
  if (!notification) return null;
  return (
    <UsageNotification
      notification={notification}
      placement="bottom-left"
      onDismiss={dismissNotification}
    />
  );
}
```

- **An upgrade button.** Pass `onUpgrade` to send customers to your own upgrade flow.
- **Different thresholds:** `<PaddleWallet notificationThresholds={[90, 100]}>`.
- **From a webhook:** if you store `usage_balance.depleted` (see `usage-based-billing`), pass it as `<PaddleWallet notification={...}>` to override the thresholds. `null` turns notifications off.
- **A dismissal holds until the next threshold or a page reload.** Each notification's `id` is per balance and threshold, so a customer who dismisses the 80% warning still sees the 95% one. `PaddleWallet` keeps dismissals in React state, so reloading the page shows the current warning again.

## Step 7: Refresh after recording usage

Paddle applies usage events shortly after it accepts them, and the `usage-based-billing` outbox sends them in the background. So a single refetch straight after the metered action usually shows the old balance. In the client component that runs the action, refetch a few times after it returns:

```ts
const { invalidate } = usePaddleUBB();

async function onGenerate() {
  await generateReport(); // your Server Action that does the metered work
  for (const ms of [2_000, 5_000, 10_000]) setTimeout(invalidate, ms);
}
```

`invalidate()` refetches everything under the provider. `useWallet().refresh()` refetches only the wallet. Record usage on the server, as `usage-based-billing` shows. Never send usage events, quantities, or event keys from the browser.

## Common pitfalls

- **Taking `customerId` from the request.** Anyone can then read any customer's balances. The wallet route must read it from the session.
- **Calling `@paddle/usage-billing-react` from a server component.** It's client-only, so you get "Attempted to call … from the server". Import it in a `"use client"` module.
- **Creating a client inside a component.** A new `createPaddleUBBClient()` each render makes the provider refetch everything. Keep it at module scope.
- **Putting the provider in the root layout.** Signed-out pages call the wallet route and get a `401`.
- **Showing `used.subscription` and `used.total` as separate numbers.** They're always equal during early access (beta). The card shows the right figures.
- **Editing the paddle-ui files you added.** `shadcn add --overwrite` replaces your changes. Wrap them instead.

## Verify the integration

1. **Wallet route.** `curl -i http://localhost:3000/api/paddle-ubb/wallet` without a session returns `401`. Signed in as a customer with a usage balance, it returns `200`, `{ data: { customerId, balances, fetchedAt } }`, and `Cache-Control: private, no-store`. Each balance has a `unit` with a `name`.
2. **Build.** `next build` lists the wallet route as dynamic (`ƒ`).
3. **Balances.** The card shows a skeleton, then a meter for each balance. Record usage with the `usage-based-billing` worker, and the meter moves within a few seconds.
4. **Notification.** To preview it, temporarily pass `<PaddleWallet notification={{ id: "preview", level: "warning", usageBalanceId: "ubl_preview", usageBalanceUnitId: "ubu_preview", usedPercent: 92, used: 92, remaining: 8, allowance: 100, unitName: "credits" }}>`. Confirm it shows and dismisses. Remove the override afterwards.
5. **Errors.** Use an invalid API key. The card shows its error message with a retry button, and the browser never sees Paddle's error details.

## Related docs

- [`@paddle/usage-billing-react`](https://www.npmjs.com/package/@paddle/usage-billing-react) — the provider and wallet hooks.
- [`@paddle/usage-billing-js`](https://www.npmjs.com/package/@paddle/usage-billing-js) — the wallet route contract, the wallet client, and usage helpers.
- [Paddle UI components](https://developer.paddle.com/sdks/components/) — live previews and props for the usage registry components.
- [Set up usage-based billing](https://developer.paddle.com/build/usage-based-billing.md) — the end-to-end tutorial and early access limitations.
- [Usage balances](https://developer.paddle.com/api-reference/usage-balances) and [Usage balance units](https://developer.paddle.com/api-reference/usage-balance-units) — API reference.
