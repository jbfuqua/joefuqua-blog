---
title: "The Station Across the Street"
date: 2026-12-06
category: "algorithm-and-blues"
issue: 82
slug: "algorithm-blues-82"
excerpt: "A pricing agent can try a discount and see how customers respond. When a competitor matches the price immediately, what can the agent learn from the sales that follow?"
source: "website"
ogImage: "/images/algorithm-blues-82/ab82-hero-social.png"
ogImageAlt: "Through a windshield at dusk, two gas stations on opposite sides of the road display the same fuel price as commuters pass between them."
---

<figure class="article-hero">
  <a href="/images/algorithm-blues-82/ab82-hero.png">
    <picture>
      <source type="image/webp" srcset="/images/algorithm-blues-82/ab82-hero-800.webp 800w, /images/algorithm-blues-82/ab82-hero-1200.webp 1200w" sizes="(max-width: 720px) 100vw, 760px" />
      <img src="/images/algorithm-blues-82/ab82-hero.png" alt="Through a windshield at dusk, two gas stations on opposite sides of the road display the same fuel price as commuters pass between them." width="1733" height="907" fetchpriority="high" />
    </picture>
  </a>
  <figcaption>AI-generated editorial illustration.</figcaption>
</figure>

When gas stations in Germany began using AI pricing software, how much difference it made depended partly on who else had bought it. In markets with two or three stations, researchers found no measurable increase in average margins when only some stations adopted the software. Where every station adopted it, margins eventually rose by roughly 38 percent relative to markets where none did. The increase began about a year after the last station made the switch.

The researchers had to infer when stations adopted the software from changes in their pricing behavior. What they could observe directly was how one station responded when another changed its price. Where all the stations had adopted the software, a competitor was more likely to match a price cut immediately. The researchers found no comparable change in the response to a price increase.

Suppose one station drops its price a few cents before the evening commute. If the station across the street matches it before most drivers head home, very few of them will ever see a difference. A pricing agent might try that several evenings in a row and have good reason to give up on the discount. What would be hard to tell from those sales is how many drivers would have stopped if the other station had left its price alone.

Economists Zach Brown and Alexander MacKay explored that interaction in a simulation. One seller could respond quickly and consistently to a competitor’s price. The other used a learning algorithm that tried different prices and tracked how profitable they were. The faster seller could respond to a price cut in a way that made the higher price more profitable for its rival. Even when the learning algorithm considered only what it earned in the current round, it could learn to keep its price up. That gives us a plausible explanation for the German findings, though the field study couldn’t establish what any particular station’s software had learned.

Consider a software company that gives an AI sales agent authority to negotiate with prospective customers. The sales team sets the discount limit. Within that limit, the agent can make an offer and use the outcome to guide its next negotiation. If the buyer already has a supplier, though, the agent’s offer may become part of a negotiation it never gets to see. A purchasing manager can take the quote back to the incumbent and ask them to match it.

Suppose the agent offers larger discounts on a few dozen bids and wins very little additional business. At the next pricing review, the sales team might reasonably ask why it’s giving the agent that much room on price. I’d want to know how many of those buyers used the offer to get a better deal from their current supplier. A purchasing manager who gets ten percent off a renewal may care quite a bit about price. All the agent sees is a lost sale.

I might well give the agent less room to discount when the incumbent usually gets the last look. Where I’d hesitate is putting that same limit on a bid for a customer buying the software for the first time. The sales history gives me a reason to question how much it’s worth conceding when a competitor gets another turn. I’d still like to know what the agent could win when its offer stands on its own.

*Algorithm & Blues publishes on Sundays. If this was forwarded to you, you can subscribe at [joefuqua.blog](https://joefuqua.blog).*

**Research references**

Stephanie Assad, Robert Clark, Daniel Ershov, and Lei Xu. [*Algorithmic Pricing and Competition: Empirical Evidence from the German Retail Gasoline Market*](https://doi.org/10.1086/726906). Journal of Political Economy, 2024.

Zach Y. Brown and Alexander MacKay. [*Algorithmic Coercion with Faster Pricing*](https://www.nber.org/papers/w34070). NBER Working Paper 34070, revised August 2026.
