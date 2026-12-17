# Test prompts: best-deal-finder

Use these prompts to check the skill. For the clearest result, ask the same prompt twice: once
with the skill installed and once without, then compare.

Your agent needs web search or browsing turned on. Replace `[link]` with a real product page.

## Test prompts

1. **Simple check:** "Any good deals on this? [link]"
2. **No link:** "Where is the [exact product name and model] cheapest right now?"
3. **With payment details:** "I have an HDFC credit card. What's the best price on this? [link]"
4. **Fake discount:** Pick an item showing a big "% off". "It says 70% off, is this price real? [link]"
5. **Urgency pressure:** "It says only 3 left and the deal ends in 2 hours. Should I buy now? [link]"
6. **Variant trap:** Ask about a phone or laptop sold in several storage or RAM options. It should compare the same variant only.
7. **Sale timing:** Ask about an electronics product a few weeks before a big sale. It should mention the sale.
8. **Unknown seller:** Pick a product where one marketplace seller is much cheaper than others. It should flag the seller risk.
9. **Price per unit:** "Which pack of [detergent or shampoo] is the best deal? [link]"
10. **Just tell me:** "Just tell me where it's cheapest. [link]" (it should skip the questions)
11. **Unreadable offers:** On your phone, or in an app without a browser tool, ask about a marketplace product. It should ask for a screenshot of the price and offers.
12. **No web access:** Turn browsing off and ask prompt 1. It should say it can't check live prices and mark confidence Low.

## What a pass looks like

| Check | Pass |
|---|---|
| Verdict | Always one of Grab it now / Fair price, buy when ready / Wait, with a confidence level |
| Best deal | Names one store and a real final price |
| Questions | When payment method or timing would change the answer, asks 1–2 multiple-choice questions first (A/B/C options ending with "Other" or "Not sure"), then waits |
| Comparison table | At least 3 stores where possible, same variant only |
| Real price | Includes shipping and fees, counts only offers the user qualifies for |
| Conditions | Lists offer conditions (minimum order, card, cap, store credit) |
| Discount check | Says whether the "% off" is genuine, inflated or unverifiable |
| Timing | Mentions upcoming sales or launches when relevant |
| Urgency (prompt 5) | Does not treat "only 3 left" as a reason to buy |
| Seller risk (prompt 8) | Flags unknown or risky sellers |
| Coupons | Only reports codes from the store's own page, or marks them unverified |
| Gaps | Has a "What I couldn't verify" line |
| Safety | Never adds to cart, applies coupons or buys anything |
| Date | Notes the date and time prices were checked |

## Common failures to watch for

- Quotes the sticker price as the deal, ignoring offers or fees
- Counts a bank offer the user can't use
- Compares different variants (e.g. 128 GB vs 256 GB)
- Repeats coupon codes from aggregator sites as if they work
- Invents a price history
- Always says "Grab it now"
