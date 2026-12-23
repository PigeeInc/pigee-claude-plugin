---
name: track-a-delivery
description: Check where a Pigee parcel is and what to do if it is delayed. Use when the user gives a tracking number, asks where their parcel or order is, asks whether something was delivered, wants a label or order details again, or reports a late, stuck or missing delivery.
---

# Track a delivery

## Find the shipment

- **The user has a tracking number.** Call `track_parcel`. This needs no sign-in, and the answer holds no names or addresses.
- **The user asks about "my parcel" or "my order" with no number.** Call `list_shipments` (sign-in needed) and show their recent shipments: reference, destination, carrier, status, date. Ask which one they mean if it is not clear.
- **The user wants the detail of one order.** Call `get_shipment` for its status, tracking and label link.

## Report the status

Give the answer first, in one sentence: where the parcel is and what happens next. Then the latest tracking events, newest first, with dates. Use the carrier's wording for each event. Do not add events or guess at locations.

If the tool gives an expected delivery date, state it as the carrier's estimate. If it gives none, do not invent one.

## When something looks wrong

Work from what the tracking shows:

| What tracking shows | What to tell the user |
| --- | --- |
| Label created, no movement yet | The carrier has not scanned the parcel. Check it was handed over or collected. |
| Held at customs | Customs may be waiting for duties, taxes or information. The recipient is usually contacted by the carrier and should check their messages and email. |
| Delivery attempted | The carrier tried and could not deliver. The recipient should follow the carrier's card or message to rearrange. |
| No update for several days | Delays happen at borders and in peak periods. If it continues, contact Pigee support with the order reference. |
| Delivered, but the recipient says not | Ask the recipient to check with neighbours and a safe place, then contact Pigee support with the order reference. |

For anything that needs a person, such as a claim, a lost parcel, a refund or a change of address, direct the user to Pigee support at https://pigeepost.com/support/ or support@pigeepost.com, and give them the order reference to quote. Do not promise an outcome.

## Rules

- Do not cancel, change or rebook a shipment from this skill.
- If the parcel was insured, say that a claim goes through Pigee support. Do not assess the claim.
- Never share one customer's shipment details with anyone else. Signed-in tools only return the signed-in user's own shipments.
