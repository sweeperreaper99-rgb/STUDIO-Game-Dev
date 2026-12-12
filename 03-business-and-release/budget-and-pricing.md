# Estimated Budget and Pricing Math

All figures are planning estimates in USD for a small, part-time student studio. Hourly rates are pretend contractor rates to make labor visible; they are not offers of employment or a plan to spend money. The budget uses the 154 person-hours in [business-plan.md](business-plan.md).

## Budget estimate

| Cost row | Calculation | Estimate |
|---|---:|---:|
| Design | 22h × $20/h | $440.00 |
| Programming | 63h × $20/h | $1,260.00 |
| Art | 27h × $25/h | $675.00 |
| Sound | 6h × $25/h | $150.00 |
| QA labor | 11h × $15/h | $165.00 |
| Marketing labor | 6h × $20/h | $120.00 |
| Player support labor | 6h × $18/h | $108.00 |
| Producer labor | 13h × $20/h | $260.00 |
| Tools | 3 months × $20/month (estimate) | $60.00 |
| Testing materials/device access | Flat estimate | $40.00 |
| Store/release setup | Optional domain and release prep estimate; itch.io listing itself assumed $0 upfront | $25.00 |
| Ads | Small capped creative/promotion allowance | $120.00 |
| Subtotal before backup | Sum of rows above | **$3,423.00** |
| Backup reserve | 10% × $3,423 | **$342.30** |
| **Estimated project total** | $3,423 + $342.30 | **$3,765.30** |

**Math check:** labor = $440 + $1,260 + $675 + $150 + $165 + $120 + $108 + $260 = **$3,178**. Non-labor before reserve = $60 + $40 + $25 + $120 = **$245**. $3,178 + $245 = $3,423; 10% reserve is $342.30; estimated total is **$3,765.30**. Every unquoted amount is a guess.

## Two payment choices

| Choice | What a player gets | Advantage | Tradeoff |
|---|---|---|---|
| A. $4.99 one-time | Full small puzzle game; no ads, timer, or paid power-ups | Clear price and simple promise | Player pays before knowing if they like the short game |
| B. Free demo + optional $3.99 supporter pack | A short free sample; optional cosmetic lantern looks/soundtrack | Easier first try and optional support | Requires more content, store setup, and honest separation of cosmetics from puzzle access |

**Draft pick: Choice A, $4.99 once.** The plan is a focused 2–4 minute-per-level puzzle, not a live service. One price is easier to explain and keeps the core puzzle complete. If playtests show the amount of content feels too small, change the price or expand the demo before release; do not add pressure purchases.

## Store and fee assumption

**Draft platform: itch.io**, targeting a browser/tablet-friendly build. The creator can choose the platform revenue share. For this estimate use a **10% itch.io share** plus the documented example payment-processing assumption of **2.9% + $0.30** per card transaction. These are modeling assumptions; actual checkout fees can vary by payment method, region, tax, refunds, and account settings. See [itch.io's current payment and fee explanation](https://itch.io/docs/creators/payments).

### Expected-fee case

- Price: $4.99
- Platform share: $4.99 × 10% = $0.499
- Processor: $4.99 × 2.9% + $0.30 = $0.44471
- Estimated money kept: $4.99 − $0.499 − $0.44471 = **$4.04629, about $4.05 per sale**
- Copies to cover the $3,765.30 estimate: $3,765.30 ÷ $4.04629 = 930.58, so round up to **931 copies**

### Worse sales/fee case

Assume the average sale is discounted to **$3.99** and the creator share is set to **20%**. Keep the processor estimate at 2.9% + $0.30.

- Platform share: $3.99 × 20% = $0.798
- Processor: $3.99 × 2.9% + $0.30 = $0.41571
- Estimated money kept: $3.99 − $0.798 − $0.41571 = **$2.77629, about $2.78 per sale**
- Copies to cover the same estimate: $3,765.30 ÷ $2.77629 = 1,356.12, so round up to **1,357 copies**

**What this means:** the lower-price/higher-share case needs about 426 more copies to cover the same estimated work. Break-even is not a sales forecast. It excludes taxes, refunds, chargebacks, and any platform-specific adjustments, and many small games do not reach break-even. Keep the prototype and playtest gate before spending the ad allowance.

