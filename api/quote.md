# `GET /quote/:id`

Returns the latest state of a quote.

For the canonical response schema, use the
[live API reference](https://api.arkadewrap.com/docs).

```bash
curl https://api.arkadewrap.com/quote/3f4c0b5a-2e1d-4a7b-9f8c-1a2b3c4d5e6f
```

## Lifecycle

```text
pending → deposited → processing → completed
   └──────────────→ expired       └→ failed
```

| Status | Meaning |
| --- | --- |
| `pending` | Waiting for a matching deposit |
| `deposited` | Deposit detected; may be waiting for confirmations or liquidity |
| `processing` | Mint, burn or payout is in progress |
| `completed` | Payout completed |
| `failed` | Processing failed and requires investigation |
| `expired` | The quote expired before receiving enough to process |

## Response fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Quote UUID |
| `type` | string | `wrap` or `unwrap` |
| `chain` | string | External source or destination chain |
| `ticker` | string | Requested asset ticker |
| `sender` | string | Required deposit origin |
| `receiver` | string | Final payout destination |
| `treasury` | string | Required deposit destination |
| `status` | string | Current lifecycle state |
| `amount` | string \| null | Cumulative observed deposit in base units |
| `fee_amount` | string \| null | Protocol fee in base units |
| `service_fee_bps` | integer | Service fee rate fixed at creation; partner quotes only |
| `partner_fee_bps` | integer | Additional fee rate fixed at creation; partner quotes only |
| `partner_fee_amount` | string \| null | Partner fee in base units; partner quotes only, `null` until a deposit is observed |
| `partner_payout_address` | string | Arkade destination fixed for the partner fee; partner quotes only |
| `partner_payout_tx_hash` | string \| null | Confirmed Arkade batch payout for the partner fee; partner quotes only, `null` until paid |
| `network_fee_amount` | string \| null | Fixed network charge in base units |
| `min_amount` | string \| null | Minimum cumulative deposit in base units |
| `remaining_amount` | string \| null | Additional deposit needed to reach the minimum |
| `payout_amount` | string \| null | Net payout in base units |
| `deposit_tx_hash` | string \| null | Detected deposit transaction |
| `mint_tx_hash` | string \| null | Arkade mint transaction for wrap |
| `burn_tx_hash` | string \| null | Arkade burn transaction for unwrap |
| `payout_tx_hash` | string \| null | Final payout transaction |
| `expiry` | number | Unix timestamp in milliseconds |

Use arbitrary-precision integers for base-unit strings. On a
[partner quote](/guide/partners), `fee_amount` excludes `partner_fee_amount`.
