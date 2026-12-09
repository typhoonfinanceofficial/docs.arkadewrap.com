# Getting started

The API accepts and returns JSON over HTTPS without authentication.
To create quotes with a partner fee, follow the
[partner integration guide](/guide/partners).

```js
const API_URL = "https://api.arkadewrap.com";
```

## 1. Select an asset

Read the [mainnet asset registry](/assets/mainnet) or fetch it directly:

```js
const registry = await fetch(
  "https://docs.arkadewrap.com/assets/mainnet.json",
).then((response) => response.json());

const asset = registry.assets.find(
  ({ chain, ticker }) => chain === "ethereum" && ticker === "USDT",
);
```

The registry's `operations` array indicates whether a pair supports `wrap`,
`unwrap`, or both.

## 2. Create a quote

For a wrap, choose the source chain and the Arkade payout address:

```js
const response = await fetch(`${API_URL}/wrap`, {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({
    chain: "ethereum",
    ticker: "USDT",
    receiver: "ark1yourarkadeaddress",
  }),
});

if (!response.ok) throw new Error(await response.text());
const quote = await response.json();
```

## 3. Fulfil the quote

Send the selected asset:

- **to exactly** `quote.treasury`;
- on the network for that deposit: the source chain for wrap, Arkade for unwrap;
- in time for the total to reach `quote.min_amount` before `quote.expiry`
  (Unix time in milliseconds).

The deposit address and asset identify the quote. `quote.receiver` is the
destination for the payout. If a partial deposit is observed, poll the same
quote and use `remaining_amount` to top up to the same address before expiry.

::: danger Use the deposit address from the quote
Always create a quote before transferring. Use its quote-specific `treasury`
address; a transfer without an active matching quote may not be credited.
Partial deposits are not refunded after expiry.
:::

## 4. Poll the status

```js
async function waitForQuote(id) {
  while (true) {
    const response = await fetch(`${API_URL}/quote/${id}`);
    if (!response.ok) throw new Error(await response.text());

    const quote = await response.json();
    if (["completed", "failed", "expired"].includes(quote.status)) return quote;

    await new Promise((resolve) => setTimeout(resolve, 5_000));
  }
}
```

Use backoff and stop polling after a terminal status. See
[quote lifecycle](/api/quote) for every state.

## Amounts and precision

All amounts returned by the API are decimal strings in the asset's smallest
unit. Do not parse them as JavaScript `Number`; use `BigInt` or a decimal-safe
library.

```js
const amount = BigInt(quote.amount);
const decimals = asset.decimals;
```
