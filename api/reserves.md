# `GET /reserves`

Returns the public proof-of-reserves view for every enabled mainnet pair:

- backing held in cold and hot wallets;
- funds held by quote-specific addresses and pending sweep;
- circulating supply of the wrapped Arkade asset;
- reserve status and absolute mismatch;
- Arkade control asset and its verified owner.

No authentication is required.

For the canonical response schema, use the
[live API reference](https://api.arkadewrap.com/docs).

## Request

```bash
curl https://api.arkadewrap.com/reserves
```

```js
const response = await fetch("https://api.arkadewrap.com/reserves");
if (!response.ok) throw new Error(`Reserves request failed: ${response.status}`);

const reserves = await response.json();
```

## Example response

```json
{
  "status": "surplus",
  "assets": [
    {
      "chain": "ethereum",
      "ticker": "USDT",
      "wrappedTicker": "USDT-CX",
      "kind": "erc20",
      "decimals": 6,
      "addresses": {
        "cold": "0xColdTreasury",
        "hot": "0xHotTreasury"
      },
      "balances": {
        "cold": "1000000000",
        "hot": "100000000",
        "pending": "25000000"
      },
      "circulatingSupply": "1100000000",
      "status": "surplus",
      "mismatchAmount": "25",
      "controlAsset": {
        "assetId": "control-asset-id",
        "owner": "ark1controlassetowner"
      }
    }
  ]
}
```

## Top-level status

The top-level `status` summarizes all returned assets:

| Status | Meaning |
| --- | --- |
| `ok` | Backing equals circulating supply for every wrapped asset |
| `surplus` | At least one asset has excess backing and none has a deficit |
| `deficit` | At least one asset has less backing than circulating supply |

Treat `deficit` as the highest-severity state.

## Asset fields

| Field | Type | Description |
| --- | --- | --- |
| `chain` | string | External chain holding the backing asset |
| `ticker` | string | Underlying asset ticker |
| `wrappedTicker` | string | Corresponding Arkade asset ticker |
| `kind` | string | `native`, `erc20` or `trc20` |
| `decimals` | integer | Number of decimal places for this asset |
| `addresses.cold` | string | Cold treasury address |
| `addresses.hot` | string | Index-0 hot-wallet address |
| `balances.cold` | string | Cold-wallet balance in base units |
| `balances.hot` | string | Hot-wallet balance in base units |
| `balances.pending` | string | Funds in wrap quote addresses awaiting sweep, in base units; excludes expired quotes |
| `circulatingSupply` | string | Arkade supply outside the treasury, in base units |
| `status` | string | `ok`, `surplus` or `deficit` |
| `mismatchAmount` | string | Absolute backing difference formatted with asset decimals |
| `controlAsset` | object \| null | Arkade control asset ID and verified owner |

## Backing calculation

Conceptually, backing is:

```text
cold balance + hot balance + pending-sweep balance
```

If cold and hot resolve to the same address, that wallet is counted only once,
even though both balance fields expose it for transparency.

For wrapped assets shared across chains, such as `USDT-CX`, backing is
aggregated across every pair using the same Arkade asset ID. The resulting
`status` and `mismatchAmount` are therefore repeated on each related chain row;
the individual balance fields remain chain-specific.

Circulating supply is calculated as:

```text
Arkade total supply − Arkade treasury balance
```

and is clamped to zero.

## Amount handling

`balances.*` and `circulatingSupply` are unsigned integer strings in base units.
Use `BigInt`, not JavaScript `Number`:

```js
const sameWallet =
  asset.addresses.cold.toLowerCase() === asset.addresses.hot.toLowerCase();

const backing =
  BigInt(asset.balances.cold) +
  (sameWallet ? 0n : BigInt(asset.balances.hot)) +
  BigInt(asset.balances.pending);
```

For an asset shared across chains, aggregate all related rows by Arkade asset
ID before comparing backing with supply. `mismatchAmount` is the only amount
already formatted using `decimals`.

::: warning Point-in-time data
The response is a live point-in-time view assembled from several networks.
Balances can change while the request is being evaluated. Do not use one
response as a permanent accounting record.
:::
