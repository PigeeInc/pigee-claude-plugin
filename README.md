# Pigee Shipping

Get parcel shipping prices, book deliveries and track them with [Pigee](https://pigeepost.com), from a conversation with Claude.

Pigee is a platform for domestic and international parcel shipping. This plugin gives Claude the steps for shipping with Pigee and connects it to your Pigee account through the Pigee connector.

## What you can do

- **Get a price.** Tell Claude where a parcel is going, what it weighs and what kind of parcel it is. You get prices from the carriers that serve the route. No account is needed for this.
- **Book a shipment.** Sign in to Pigee when Claude asks, give the full addresses and contents, and choose a service. Claude prepares the order and gives you a link to Pigee's checkout page.
- **Pay on Pigee.** You pay on account.pigeepost.com, where you can also add insurance. Claude never takes payment and never sees your card details.
- **Track and follow up.** Ask where a parcel is with a tracking number, or ask about your recent shipments once you are signed in.
- **Ask delivery partners.** If no carrier can price a parcel online, Claude can send it to Pigee's delivery partners for a quote.
- **Quote a batch.** Give Claude a spreadsheet of parcels and get a table of prices back.

## How to use it

Add the plugin, then connect the Pigee connector from the plugin's Connectors tab. Prices and tracking work straight away. Claude asks you to sign in to Pigee the first time you book or look at your own shipments. If you do not have a Pigee account, you can create one free on the sign-in page. The parcel you were pricing is kept, so you carry on where you left off.

Step-by-step help: https://pigeepost.com/claude/

Things to try:

- "How much to send a 2 kg box from London to Lagos?"
- "I'd like to send this parcel. Use the cheapest option and give me the payment link."
- "Where is my parcel? The tracking number is ..."

## Skills in this plugin

| Skill | Use it for |
| --- | --- |
| `ship-a-parcel` | Pricing and booking one parcel |
| `prepare-international-shipment` | Describing contents and values for a parcel that crosses a border |
| `track-a-delivery` | Checking where a parcel is and what to do if it is delayed |
| `quote-a-batch` | Pricing many parcels from a list or spreadsheet |

## Data

The plugin itself stores nothing. Pigee keeps a shipment you have not finished for up to 7 days, so you can complete it after signing in; before you sign in, it holds no names or street addresses. Pigee also keeps a record of prices asked for, without your identity. Through the Pigee connector at `mcp.pigeepost.com`, Claude sends Pigee only what a shipment needs: the route, the parcel's weight and size, and, once you sign in and book, the sender and recipient addresses and a description and value of the contents. Pigee does not receive the rest of your conversation.

Pigee's privacy policy: https://pigeepost.com/privacy-policy/

Terms and conditions: https://pigeepost.com/terms-conditions/

## Prices and payment

Prices shown before you sign in are indicative. The exact price is confirmed with the full addresses before you pay. Customs duties and taxes, where they apply, are set by the destination country and are not collected by Pigee in advance.

## Support

Help: https://pigeepost.com/support/

Email: support@pigeepost.com

## Licence

MIT. See `LICENSE`.
