# Start here | AvLü™ technical and venture review

**v2.15.0 | December 18, 2026 | Nathaniel Schroeder**

I created this public repository so an advisor can judge the seriousness of AvLü without being granted my implementation, data, source history or customer records.

## Start with a buying case

Open the equipment finder in **AvLü v2.99.0** or browse the full [English directory](https://getavlu.com/explore) and [Spanish directory](https://getavlu.com/es/explorar). Compare the dated Pemberton asking prices with the Silverado high bids, then use the Equipment Valuer to choose two dates for one listing. The lot worksheet lets you compare the bid, premium and pickup charges included in a tax estimate. [Equipment finder](https://getavlu.com/#deal-finder) · [Buying cases](https://getavlu.com/#case-observations) · [Current status](STATUS_SNAPSHOT.md#published-application)

For a short-term job, compare each machine’s dated price and transport first, then estimate how much cash a rental or purchase would require. [Compare equipment](https://getavlu.com/shortlist) · [Compare renting and buying](https://getavlu.com/rent-or-buy)

[Open the published tracker](https://getavlu.com/#market-engine) · [How I built the two layers](AUCTION_MARKET_ENGINE.md) · [Comparison against competitors](COMPETITIVE_MATRIX.md).

## First, what it is and why it is different

**AvLü is a working pre-acquisition review application** for vehicles, equipment and attachments discovered on Facebook Marketplace, at auctions, through dealers and in private sales. It keeps seller claims, missing proof, conditional total costs and documented next actions together.

**Versus normal AI:** the proposed product value is the persistent case/evidence and decision workflow, not unique prompting. Source automation and verified realized-profit feedback remain limited or planned.

**Versus competitors:** Tractor Zoom and Anvil already provide valuation/appraisal and dealer workflows, while EquipmentWatch provides sold/auction data. I am testing a narrower **proof-before-offer** process for poorly documented mixed-source inventory. It needs direct pilot evidence before claiming superiority.

[AI and competitor explanation](DIFFERENTIATION.md) · [Source-backed matrix](COMPETITIVE_MATRIX.md).

## Source coverage matters

AvLü's opportunity sources include **Facebook Marketplace for vehicles and equipment**, regional auctions, dealer sites and private listings. The private source-search workflow already recognizes Marketplace for both main categories. This is not a claim of a licensed live Facebook integration or automated collection.

[Facebook Marketplace strategy](FACEBOOK_MARKETPLACE_STRATEGY.md) · [Auction intelligence](AUCTION_INTELLIGENCE.md) · [Product modules](PRODUCT_MODULES.md).

## Shortest investor route

For investor or mentor review, I recommend starting with **[the three-minute investor experience](../investors.html)** and the [printable ten-slide pitch](../pitch.html). This makes the pricing assumptions, competition, proof limits and customer trial requirements visible without asking anyone to read the entire repository.

[Three-minute reading guide](INVESTOR_3_MINUTE_TOUR.md) · [Competitor matrix](COMPETITIVE_MATRIX.md) · [Dated traction](TRACTION_SCORECARD.md).

## Five-minute route

1. Open [Investor Experience](../investors.html), then [Investor Overview](INVESTOR_OVERVIEW.md), for the business case and unproven assumptions.
2. Open **https://getavlu.com**, then check [Product Modules](PRODUCT_MODULES.md) for live-versus-staged features.
3. Review [Pricing and Revenue](PRICING_REVENUE.md), [Funding](FUNDING_PLAN.md) and [Unit Economics](SAAS_UNIT_ECONOMICS.md).
4. Check [Status Snapshot](STATUS_SNAPSHOT.md), [Architecture](ARCHITECTURE.md) and [Autonomy](AUTONOMY.md).
5. Read [Go-to-Market](GO_TO_MARKET.md), [Investor Diligence](INVESTOR_DILIGENCE.md) and [Mentor Review](MENTOR_REVIEW.md).

## The founder's thesis

Dealers and other resale operators can review attractive asking prices much faster than they can assemble trustworthy evidence on identity, condition, total cost and feasible resale. I want AvLü to reduce that gap before acquisition decisions, then improve its calibration from actual, matched transactions.

I am not claiming this workflow is wholly new or impossible to imitate. The value proposition must be demonstrated in lower effort, better diligence, auditable decisions and justified pricing.

## The stage I am at

- I have a working published application with guided intake and protected owner functionality.
- I have built and tested additional reference logic for acquisition decisions, data persistence and shadow-only controls.
- I have source-level and synthetic QA evidence, including 2,000 synthetic regression cases.
- I do **not** have enough properly linked realized purchase-to-resale outcomes to claim validated profit prediction.
- No autonomous purchases, binding bids or profit-protection coverage are active.

## What I need mentors to challenge

**Is the first monetizable workflow small, painful and repeatable enough?** Specifically, can one buyer go from messy listing to an evidence-backed *next action* measurably faster or with fewer missed risks than with existing tools? If that result is weak, the correct response is to narrow or change the product.

Read [Pilot Plan](PILOT_PLAN.md) and [Differentiation](DIFFERENTIATION.md).

## Start with the origins that explain the product

This is **not primarily a car-pricing chatbot**. My work began with auction-purchased farm-adjacent and compact-equipment inventory, buyer cost analysis and proposed resale pricing. The retained historical inventory includes **79 units**, and missing completed resale data is a central motivation for the product's outcome-linking direction.

Read [Agriculture](AGRICULTURAL_EQUIPMENT.md), [Auction Intelligence](AUCTION_INTELLIGENCE.md), [Actual Research Cases](AG_AUCTION_CASE_STUDIES.md), [Timeline](PROJECT_ORIGINS_TIMELINE.md) and [Data Automation](AUCTION_DATA_AUTOMATION.md) before the rest of the architecture overview.

There are **two agricultural workstreams**: the **current auction/acquisition direction** and the **earlier service-readiness R&D**. Both matter historically, but they are not two proven live applications.

© 2026 Nathaniel Schroeder. All rights reserved.
