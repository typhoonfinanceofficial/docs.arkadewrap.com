# Partner integration

Partners use the same wrap and unwrap API as direct users. A partner quote adds your agreed fee on top of the Arkade Wrap service fee. Your app shows the fee before the user deposits, and you earn it in CX even when the user redeems to an external chain.

## 1. Get set up

Ask Arkade Wrap for your API key, enabled routes, and the base URL for the environment you'll test against. A route is a direction, chain, and ticker. For example, wrapping Ethereum USDT uses `POST /wrap` with `ticker: "USDT"`, while redeeming it on Ethereum uses `POST /unwrap` with `ticker: "USDT-CX"`.

Agree on your fee rate, weekly payout cutoff, and minimum payout per CX token. Provide an Arkade receiving address for verification before payouts can begin.

## 2. Create quotes from your backend

Send `X-API-Key` on [`POST /wrap`](/api/wrap) or [`POST /unwrap`](/api/unwrap). Keep the key on your backend. Your browser or mobile app calls your backend, which forwards the quote request to Arkade Wrap. The request body is the same as for direct quotes: `chain`, `ticker`, `sender`, and `receiver`. The server sets the fee rate.

```js
async function createPartnerQuote(direction, { chain, ticker, sender, receiver }) {
  const response = await fetch(`${process.env.ARKADE_WRAP_API_URL}/${direction}`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-API-Key": process.env.ARKADE_WRAP_PARTNER_KEY,
    },
    body: JSON.stringify({ chain, ticker, sender, receiver }),
  });

  if (!response.ok) throw new Error(`Quote request failed: ${response.status}`);
  const quote = await response.json();

  if (quote.service_fee_bps == null || quote.partner_fee_bps == null) {
    throw new Error("Expected a partner quote");
  }
  return quote;
}
```

Omitting the header creates a direct quote with no partner attribution. An invalid key returns `401`; a valid key used on a route that isn't enabled for you returns `403`. Fix the key or route rather than silently retrying without the header. Repeating the same request for the same partner can return an existing active quote, so always use the terms and deposit address in the response.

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

Ask the user to deposit to `quote.treasury` before `quote.expiry`, following the [wrap](/guide/wrap) or [unwrap](/guide/unwrap) flow. Poll [`GET /quote/:id`](/api/quote) using the returned ID. The status endpoint does not require the API key.

The rates and fixed network charge stay the same for the quote. If the user tops up a partial deposit, settlement uses the actual cumulative amount. Once a deposit is observed, `fee_amount` is the calculated service fee and `partner_fee_amount` is the calculated partner fee; neither is the final payout. Use `payout_amount` on a `completed` quote for the final amount sent to the user. A partial deposit that expires earns no partner fee.

## 5. Receive weekly payouts and statements

Wrap earnings become payable after the customer quote completes and the underlying funds are swept into treasury. Unwrap earnings become payable after the underlying payout completes. Failed or expired quotes earn nothing.

At the weekly cutoff, eligible earnings are grouped by CX token across routes. Balances below the agreed minimum carry forward. Qualifying balances are sent in full to your verified Arkade wallet; Arkade Wrap covers the BTC attached to the transfer and any transfer fee.

Arkade Wrap shares a weekly CSV with the quote IDs, earnings, unpaid balances, and confirmed payout transaction IDs. Use the transaction IDs to reconcile the statement with your Arkade wallet. To change the payout address, contact Arkade Wrap so the new address can be verified.
