---
name: prepare-international-shipment
description: Prepare the contents, values and customs details for a parcel that crosses a border with Pigee. Use when the sender and recipient are in different countries, or the user asks about customs, duties, taxes, HS codes, commercial invoices or what paperwork an international parcel needs.
---

# Prepare an international shipment

A parcel that crosses a border is checked by customs on what it contains and what it is worth. Clear, specific contents details are the main thing the user controls. Use this skill alongside `ship-a-parcel`.

## What to collect

For each kind of item in the parcel:

- A specific description. "Men's cotton T-shirts" not "clothes". "Used paperback books" not "gift".
- Quantity.
- Value of one item, and the currency.
- Whether it is new or used, when that is not obvious.
- Country where it was made, if the user knows it.

Then ask the reason for sending: a sale, a gift, a return, a sample or personal belongings.

If a description is vague, ask one follow-up question to make it specific. Do not invent details the user has not given.

## What Pigee does with it

- Pigee produces the commercial invoice for the sender from these details. The user does not need to write one.
- Pigee assigns customs (HS) codes to the items from their descriptions after the order is paid. Do not ask the user for HS codes. If they already have one, pass it on with the item.
- Customs details never stop a label being made. Poor details can still delay a parcel at the border, so better descriptions are worth the minute they take.

## Duties and taxes

- The destination country sets duties and taxes. Pigee does not collect them in advance.
- Any duty or tax figure shown is a prediction, not a bill. Say so every time you mention one.
- Who pays depends on the service and the country. Usually the recipient is asked to pay before delivery. Tell the user to warn the recipient.

Do not calculate duties or taxes yourself, and do not state a country's rates or thresholds from memory. If the tools return a prediction, show it as a prediction. If they return none, say that Pigee has no prediction for this parcel.

## Responsibilities

- The sender is the exporter and is responsible for what they send and for declaring it truthfully. Pigee is not the exporter.
- Values must be the real values. Never suggest marking a sale as a gift or lowering a value to reduce duties.
- Some carriers or customs offices ask the sender for photo ID or an export number. If that is needed, Pigee asks for it after the order is placed.
- Countries and carriers restrict some goods. If the user asks whether an item is allowed, do not guess. Point them to https://pigeepost.com/support/.

## Output

Before the exact price, read the contents back as a short list (description, quantity, unit value) and ask the user to confirm it is right.
