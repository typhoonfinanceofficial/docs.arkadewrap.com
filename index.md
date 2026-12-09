---
layout: home

hero:
  name: "Arkade Wrap"
  text: "Move assets into Arkade"
  tagline: Integrate mainnet wrapping and redemption across Ethereum, Polygon and Tron with a small HTTP API.
  image:
    src: /logo.svg
    alt: Arkade Wrap
  actions:
    - theme: brand
      text: Start integrating
      link: /guide/getting-started
    - theme: alt
      text: Live API reference
      link: https://api.arkadewrap.com/docs

features:
  - title: One quote API
    details: Get a dedicated deposit address for each quote, then poll the quote through settlement.
  - title: Verifiable reserves
    details: Inspect backing balances, circulating supply and Arkade control-asset ownership through the public reserves API.
  - title: Multi-chain
    details: Support for native and token assets on Ethereum, Polygon and Tron, settled as Arkade assets.
  - title: Machine-readable assets
    details: Consume the public mainnet registry to discover identifiers, decimals, contracts and enabled directions.
---

## How it works

Arkade Wrap is a bridge between external chains and Arkade:

1. Your application requests a time-limited quote.
2. The API returns a new deposit address (`treasury`) for that quote.
3. The user sends the selected asset to that address and reaches the minimum before expiry.
4. The service detects and confirms the deposit.
5. The wrapped asset or underlying payout is sent to the declared receiver.

Use the production API at:

```text
https://api.arkadewrap.com
```

::: warning Mainnet funds
The production API moves real assets. Always validate the selected network,
ticker, amount, deposit address and payout address before asking the user to
transfer funds. Partial deposits are not refunded after expiry.
:::
