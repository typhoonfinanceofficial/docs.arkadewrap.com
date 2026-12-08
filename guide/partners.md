# Partner integration

Use the wrap and unwrap API to add a fee and receive it in CX, even when the user redeems to an external chain. No account, API key, or onboarding is required.

## 1. Get set up

Choose a supported route from the [asset registry](/assets/mainnet) and use a receiving address on the same Arkade network and operator as the quote service. For example, wrapping Ethereum USDT uses `POST /wrap` with `ticker: "USDT"`; redeeming to Ethereum uses `POST /unwrap` with `ticker: "USDT-CX"`.

## 2. Create a quote with a fee

Add both fields to the JSON body on [`POST /wrap`](/api/wrap) or [`POST /unwrap`](/api/unwrap):

| Field | Description |
| --- | --- |
| `partner_fee_bps` | Positive integer in basis points, chosen by you. `20` is 0.20%. |
| `partner_payout_address` | Arkade address that receives your CX earnings. This is separate from the user's `receiver`. |

```js
async function createPartnerQuote(apiUrl, direction, { chain, ticker, sender, receiver }, payoutAddress) {
  const response = await fetch(`${apiUrl}/${direction}`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      chain, ticker, sender, receiver,
      partner_fee_bps: 20,
      partner_payout_address: payoutAddress,
    }),
  });

  if (!response.ok) throw new Error((await response.json()).message);
  const quote = await response.json();

  if (quote.partner_fee_bps !== 20 || !quote.partner_payout_address) {
    throw new Error("Expected a partner quote");
  }
  return quote;
}
```

Omit both fields for a direct quote. Your fee is added to the 0.30% service fee. Together the rates must total less than 100%, and the minimum deposit must leave a positive payout after both fees and the network charge. Invalid terms return `400`. The quote locks the fee rate and destination. Repeating a request with the same terms can return an existing active quote. Always use the deposit address in the response.

## 3. Show fees and net payout before deposit

Quote requests do not take a deposit amount. For a partner quote, the API returns `service_fee_bps` and `partner_fee_bps` as numbers, plus the fixed `network_fee_amount` and `min_amount` as base-unit strings. Use the amount entered by the user to preview the two fees, network charge, and estimated amount they'll receive. Below the minimum, show the required deposit instead of a payout estimate.

Compute each percentage fee separately in integer base units, rounding down. Use the asset's precision from the [asset registry](/assets/mainnet) when converting between display amounts and base units.

```js
function preview(quote, amountInBaseUnits) {
  const amount = BigInt(amountInBaseUnits);
  if (amount < BigInt(quote.min_amount)) throw new Error("Deposit below minimum");

  const serviceFee = amount * BigInt(quote.service_fee_bps) / 10_000n;
  const partnerFee = amount * BigInt(quote.partner_fee_bps) / 10_000n;
  const networkFee = BigInt(quote.network_fee_amount);
  return { serviceFee, partnerFee, networkFee, net: amount - serviceFee - partnerFee - networkFee };
}
```

For example, on a wrap of **100 USDT**, a service fee of **0.30 USDT**, partner fee of **0.20 USDT**, and fixed network charge of **1.00 USDT** yield **98.50 USDT-CX** to the user. On an unwrap of **100 USDT-CX** with the same illustrative charges, the user receives **98.50 USDT** and the partner still earns **0.20 USDT-CX**.

## 4. Track the customer transaction

Ask the user to deposit to `quote.treasury` before `quote.expiry`, following the [wrap](/guide/wrap) or [unwrap](/guide/unwrap) flow. Poll [`GET /quote/:id`](/api/quote) using the returned ID.

The rates and fixed network charge stay the same for the quote. If the user tops up a partial deposit, settlement uses the actual cumulative amount. Once a deposit is observed, `fee_amount` is the calculated service fee and `partner_fee_amount` is the calculated partner fee; neither is the final payout. Use `payout_amount` on a `completed` quote for the final amount sent to the user. A partial deposit that expires earns no partner fee.

## 5. Track weekly payouts

Wrap earnings become payable after the customer quote completes and the underlying funds are swept into treasury. Unwrap earnings become payable after the underlying payout completes. Failed or expired quotes earn nothing.

At the weekly cutoff, eligible earnings are grouped by payout address and CX token across routes. Balances below the minimum for that token carry forward. Qualifying balances are sent in full to the address on the quote; Arkade Wrap covers the attached BTC and any transfer fee. To use a different address, send it on future quotes. Earlier earnings stay with the original address.

Save your quote IDs to track earnings. On `GET /quote/:id`, `partner_payout_tx_hash` is `null` until the batch transfer is confirmed. Several quotes can share the same batch transaction ID. Use `partner_fee_amount` for each quote's share and the transaction ID to reconcile the transfer in your wallet.
