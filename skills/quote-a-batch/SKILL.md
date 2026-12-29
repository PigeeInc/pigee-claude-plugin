---
name: quote-a-batch
description: Price many parcels at once with Pigee from a list, CSV or spreadsheet. Use when a merchant or seller shares several orders or destinations and asks for shipping costs for all of them, wants to compare shipping costs across countries, or wants to set shipping prices for a shop.
---

# Quote a batch of parcels

Turn a list of parcels into one table of indicative prices. This uses `get_shipping_quote` only, so it needs no sign-in.

## 1. Read the list

Each row needs: from town and country, to town and country, weight, and parcel type. Size and post codes are optional.

- If every parcel leaves from the same place, ask for the sending address once.
- If the weight unit is not stated, ask once. Do not assume.
- If the parcel type is missing, use Box and say so above the table.
- If a row is missing something the price needs, list those rows and ask, instead of guessing.

## 2. Keep it reasonable

- Price up to 25 rows in one go. For a longer list, do the first 25, show the result, and ask whether to continue.
- Rows with the same route, weight, type and size get the same price. Quote each distinct combination once and reuse the answer.
- If a call is refused for being too frequent, stop, tell the user, and continue only when they ask.

## 3. Show the result

One table, one row per parcel:

| Ref | To | Weight | Cheapest option | Price | Delivery time |
| --- | --- | --- | --- | --- | --- |

- Use the user's own order reference if the list has one.
- Show the currency on every price. Do not convert currencies yourself.
- Mark estimates as estimates.
- Fill in a delivery time only where the tool gives one. Carriers often give none, so leave the cell empty rather than guess, and do not call any option the fastest unless the tool's delivery times show it.
- Put rows with no price at the bottom with the reason the tool gave.

Under the table, give the total of the cheapest options, worked out by adding the listed prices, and say how many rows it covers. If prices are in more than one currency, give one total per currency.

If the user works in a spreadsheet, offer the table as a CSV.

## 4. Next step

These are "from" prices. Say that exact prices are confirmed per parcel with full addresses when each one is booked, and offer to book any of them with the `ship-a-parcel` skill.

For a merchant setting shop shipping rates, point out the range (lowest and highest price per destination country) and leave the choice of what to charge customers to them.
