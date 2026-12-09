# API integration

The canonical, interactive API reference is published by the production
service:

[Open the live API reference →](https://api.arkadewrap.com/docs)

It is generated directly from the API schemas and should be considered the
source of truth for request and response definitions. The pages in this
section provide integration examples and explain the quote lifecycle.

## Base URL

```text
https://api.arkadewrap.com
```

Quote requests use `Content-Type: application/json`. To add a fee, send
`partner_fee_bps` and `partner_payout_address` in the JSON body of `POST /wrap`
or `POST /unwrap`. See [partner integration](/guide/partners). Quote creation
and status do not require authentication.

Both quote endpoints require `chain`, `ticker`, and `receiver`. Each successful
POST creates a new quote with its own deposit address (`treasury`), even if the
request body is identical to an earlier one.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | [`/wrap`](/api/wrap) | Create a quote to wrap an external-chain asset |
| `POST` | [`/unwrap`](/api/unwrap) | Create a quote to redeem an Arkade asset |
| `GET` | [`/quote/:id`](/api/quote) | Read the current quote status |
| `GET` | [`/reserves`](/api/reserves) | Inspect backing reserves and circulating supply |
| `GET` | `/health` | Check API availability |

Download the [OpenAPI 3.1 document](/openapi.json) or view the
[schema served by the production API](https://api.arkadewrap.com/openapi.json).

## Conventions

- Chain and ticker values are case-sensitive; use values exactly as published.
- Monetary values are base-unit integer strings.
- Quote expiry is a Unix timestamp in milliseconds.
- Transaction hash fields remain `null` until the corresponding step occurs.
