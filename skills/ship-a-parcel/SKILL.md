---
name: ship-a-parcel
description: Price and book a parcel delivery with Pigee. Use when the user asks what it costs to send, post, ship or courier a parcel, box, envelope or package, wants to compare carriers for a route, or wants to book a delivery or get a shipping label.
---

# Ship a parcel with Pigee

Work in two stages: an indicative price first, then an exact price and a booking. Never ask for full addresses before the user has seen a price.

## 1. Indicative price (no sign-in)

Collect only what the price needs:

- Sending from: town and country. A post code helps but is optional.
- Sending to: town and country. A post code helps but is optional.
- Weight, in kg or lbs.
- Parcel type: Envelope, Box, Tube or Crate. If the user does not say, assume Box and tell them.
- Size (length, width, height in cm or in) if they know it. Give all three or none. A light but bulky parcel is priced on its size, so ask for the size when the parcel sounds large for its weight.

Call `get_shipping_quote`. Show the options as a short table: carrier, service, price with currency, delivery time. Keep the order the tool returns.

Say plainly that these are "from" prices and that the exact price is confirmed with the full addresses before payment. If an option is marked as an estimate, say so.

If the tool finds no price, tell the user and offer to ask Pigee's delivery partners for a quote (stage 4).

## 2. Exact price (sign-in needed)

When the user wants to go ahead, call `get_exact_prices`. The first time, Claude shows a Connect card and the user signs in to Pigee or creates a free account. Do not ask for their password or any sign-in details in the chat.

Collect for both sender and recipient: name, street address, town, post code, country, phone number, and an email for the recipient if they have one. Collect what is in the parcel and its value. For a parcel that crosses a border, follow the `prepare-international-shipment` skill for the contents.

Show the exact options. If a price differs from the indicative one, say which detail changed it (for example the full post code or the size).

## 3. Checkout

Ask which service the user wants. Confirm the route, the parcel and the price back to them in one or two lines, then call `start_checkout`.

Give them the total and the checkout link, and explain:

- Payment is made on Pigee's page at account.pigeepost.com, not in this chat.
- Insurance can be added on that page before paying.
- The link is for them only and expires, so they should use it soon.

Do not say the parcel is booked until `get_shipment` shows the order as paid. Until then it is prepared, not booked.

## 4. When no carrier can price it

Offer `request_partner_quote`. It needs sign-in and the same details as an exact price. Explain that delivery partners reply with prices, which usually takes longer than an instant quote. Later, `get_partner_quote_options` shows the prices received for that request.

## Rules

- Use only prices the tools return. Never estimate a price yourself, and never promise a delivery date beyond what the tool states.
- Do not take card details, and do not offer to pay on the user's behalf.
- Pigee cannot ship to every country. If a tool reports an unsupported route, say so and do not suggest workarounds.
- If the user asks whether an item may be sent at all (batteries, liquids, valuables, restricted goods), say that carriers and countries set their own restrictions and point them to https://pigeepost.com/support/ rather than guessing.
- Keep replies short. One table of options, then the next question.
