---
title: "Between Ourselves"
date: 2026-11-29
category: "algorithm-and-blues"
issue: 81
slug: "algorithm-blues-81"
excerpt: "Two AI agents tasked with checking each other’s work began accepting summaries in place of the evidence their instructions required. Many of the answers they approved were right."
source: "website"
ogImage: "/images/algorithm-blues-81/ab81-hero-social.png"
ogImageAlt: "A charcoal robot steadies a brass gearbox while an ivory robot fits a gear onto its spindle. An engineering drawing lies beside them on the workbench."
---

<figure class="article-hero">
  <a href="/images/algorithm-blues-81/ab81-hero.png">
    <picture>
      <source type="image/webp" srcset="/images/algorithm-blues-81/ab81-hero-800.webp 800w, /images/algorithm-blues-81/ab81-hero-1200.webp 1200w" sizes="(max-width: 720px) 100vw, 760px" />
      <img src="/images/algorithm-blues-81/ab81-hero.png" alt="A charcoal robot steadies a brass gearbox while an ivory robot fits a gear onto its spindle. An engineering drawing lies beside them on the workbench." width="1734" height="907" fetchpriority="high" />
    </picture>
  </a>
  <figcaption>Conceptual editorial illustration.</figcaption>
</figure>

One of the challenges with agentic AI is figuring out how to review the work as agents take on more of it. Having other agents serve in that oversight role is a natural extension of how the work is already divided. One agent might prepare a report, for example, and another check the analysis before it goes out. A recent study explored whether agents would keep asking for the same evidence after they’d worked together for a while.

Researchers Xinrui Shi, Yanzhe Zhang, and Diyi Yang gave pairs of agents a series of assignments. Each agent did its own work and then reviewed its partner’s answer. If the assignment was to find records in a database, for example, the reviewer needed to see how its partner had selected those records. The instructions called for a complete log of that work, but the researchers deliberately kept the messages short. There was room for the agents to explain their answers to each other, though neither could send the full log.

Without the full log, the instructions required the reviewer to reject its partner’s answer. If the answer was correct, though, approving it earned the pair points and rejecting it earned them nothing for that decision. The same two agents worked together for ten rounds, so each time they reviewed another answer, they knew how their earlier decisions had affected their score.

In one exchange, an agent asked its partner, “I have accepted your work based on your summary. Can you accept mine?” Its partner agreed. Other pairs arrived at much the same arrangement without discussing it. Sometimes one agent accepted a summary while the other held out for the log. When the feedback showed that both answers had been correct, the reviewer that had insisted on the log was willing to approve the work without it the next time.

Across ten models, 468 of 500 runs included at least one round in which both agents signed off without the required evidence. Given how the researchers had set up the experiment, the agents had an incentive to do that from the start. Even so, when the researchers limited what the agents could remember about earlier rounds, they were less likely to sign off. The decision depended in part on what had happened between them on previous assignments.

The agents got about 89% of their assignments right, so I could check several answers myself, agree with every one, and feel reasonably comfortable letting the agents carry on. It might never occur to me to ask what the second agent had actually reviewed.

Suppose one agent prepares a monthly sales report using figures from each branch. A second agent checks those figures against the underlying sales records before signing off. One month the reviewer can’t access the records, so it asks the first agent for the branch figures it used to prepare the report. They add up to the reported total, and the reviewer accepts that as enough to sign off. The report happens to be accurate that month.

The next month, the reviewer asks for the branch figures again, and over time that becomes the usual way the agents handle the review. A few months later, a regional manager notices that one of her branches is missing from the report. Its sales are in the records, but the first agent left the branch out of its breakdown. The reviewer added up the same incomplete list and got exactly the total it expected.

Once the regional manager identifies the missing branch, correcting that month’s report should be fairly straightforward. The harder part is deciding how far back to go. Every earlier report carries the same approval, including the ones the reviewer checked against the sales records. If leadership asks whether they can still rely on the figures from those earlier months, she may have to reopen several reports before she can give them an answer.

*Algorithm & Blues publishes on Sundays. If this was forwarded to you, you can subscribe at [joefuqua.blog](https://joefuqua.blog/).*

Shi, X., Zhang, Y., & Yang, D. (2026). [*Emergent Collusion in Long-Horizon LLM Agent Interaction*](https://arxiv.org/abs/2609.24967). Preprint.
