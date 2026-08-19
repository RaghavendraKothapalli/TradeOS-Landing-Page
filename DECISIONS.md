# DECISIONS.md

**1. Why this approach over the obvious alternative rejected?**
The obvious alternative was a generic invented SaaS with stock content. I used TradeOS instead — a real trading terminal I've built solo — with real screenshots and live Binance data fetched client-side. This satisfies the brief's no-fake-content rule directly rather than working around it.

**2. One trade-off made under the time limit, what I'd do with a real week**
I prioritized visual craft over motion restraint. The hero stacks several effects (falling-candlestick rain, cursor spotlight, parallax tilt, live ticker/chart) — more than the brief's "not five of them" guidance. With a week, I'd keep one signature moment (the candlestick rain, since it's tied directly to the product's own chart language) and cut the rest.

**3. Where I used AI, what I verified/changed**
I directed the design and made the key calls: choosing TradeOS as the subject, the TradingView-style direction, the candlestick-rain concept tying the background to real candle charts, and catching that the CTA copy didn't match the honest invite-only behavior behind it. Claude implemented the code from that direction. I verified the live API calls and fallback behavior, all links and buttons, and the mobile layout myself.
