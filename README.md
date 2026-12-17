# Best Deal Finder

**Ask your AI agent "Is this a good deal?" and get the real best price, without bias.**

An open [Agent Skill](https://skills.sh) from NineE. It works with
Claude, Claude Code, ChatGPT, Codex, Cursor, GitHub Copilot, Gemini CLI, Windsurf and other
agents that support the Agent Skills format.

## What it does

Share a product link, name or screenshot. Your agent may first ask one or two quick
multiple-choice questions (how you'll pay, how soon you need it), because bank offers and sale
timing change the best deal. Then it:

- checks the **exact same variant** across the brand's store, major marketplaces and other
  retailers
- finds bank and card offers, coupons, cashback and exchange offers, with **every condition**
- works out the **real final price** you'd pay after offers, shipping and fees
- checks whether the **"% off" is real** or measured against an inflated price
- checks **timing**: an upcoming sale or new model launch

Then it commits to a verdict:

- **Grab it now:** a genuinely good price that may not last
- **Fair price, buy when ready:** a normal price, no rush
- **Wait:** likely to drop soon, or the discount is inflated

Every verdict comes with a price comparison table, a confidence level, what the agent couldn't
verify, and the sources it used, including a flag on any source that earns commission.

## Install

```bash
npx skills add team-ninee/best-deal-finder
```

Or add it to Claude or ChatGPT by uploading the skill folder in their Skills settings.

## Use

Your agent needs web search or browsing. Then just ask, and your agent uses the skill on its own:

> Any good deals on this? https://example.com/product

> Where is the iPhone 16 128 GB cheapest right now?

> It says 70% off. Is this sale price real?

To call it directly, type `/best-deal-finder` in agents that support slash commands (such as
Claude Code), followed by your question or a product link.

If your agent can't read a store's prices or offers (common on phones, or without a browser
tool), it will ask you for a screenshot of the price and offers section.

## Principles

- The shopper's interest comes first: not a brand's, store's, coupon site's or platform's,
  including ours.
- The real final price matters, not the sticker price or the "% off".
- Verify every offer. No invented prices, coupons or price history.
- Same product, same variant, or it isn't a fair comparison.
- Ask, don't infer: it asks how you'll pay instead of guessing from your data.
- Never buys, adds to cart or applies coupons. It only advises.

## Limits

- It needs web access to check live prices. Without it, the agent gives a low-confidence view
  and tells you what to compare.
- Price history is often hard to access. When the agent can't verify it, it says so.
- Prices and offers change within hours, so every result notes when it was checked. Always
  confirm the final price at checkout.

## Testing

See [`tests/test-prompts.md`](tests/test-prompts.md) for test prompts and what a good answer
looks like.

## About

NineE works like your own [AI personal shopper](https://www.ninee.ai). It finds, compares and shortlists products across fashion, beauty, electronics, home and more, then sends you to buy directly from each brand's own store, with no marketplace in between. NineE is free for shoppers on web, iOS and Android.

## License

MIT
