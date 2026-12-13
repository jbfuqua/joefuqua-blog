---
title: "Where to Dig"
date: 2026-12-13
category: "algorithm-and-blues"
issue: 83
slug: "algorithm-blues-83"
excerpt: "In Flint, machine learning helped crews decide where to dig. A buyer facing a deadline might use an agent to decide what to check on visits already scheduled."
source: "website"
ogImage: "/images/algorithm-blues-83/ab83-hero-social.png"
ogImageAlt: "A technician shines a flashlight into an open belt drive beside a green industrial pump. A replacement belt rests on the tool bag."
---

<figure class="article-hero">
  <a href="/images/algorithm-blues-83/ab83-hero.png">
    <picture>
      <source type="image/webp" srcset="/images/algorithm-blues-83/ab83-hero-800.webp 800w, /images/algorithm-blues-83/ab83-hero-1200.webp 1200w" sizes="(max-width: 720px) 100vw, 760px" />
      <img src="/images/algorithm-blues-83/ab83-hero.png" alt="A technician shines a flashlight into an open belt drive beside a green industrial pump. A replacement belt rests on the tool bag." width="1672" height="941" fetchpriority="high" />
    </picture>
  </a>
  <figcaption>AI-generated editorial illustration.</figcaption>
</figure>

After lead from aging pipes contaminated Flint’s drinking water, the city set out to replace the service lines that carried water from the mains into people’s homes. One of the first questions was where to send the crews. Flint’s records were incomplete, and at some homes the city had to pay for an excavation just to find out what kind of pipe was underground.

Researchers working with Flint used the available records, along with the age and location of each home, to estimate where crews were likely to find lead or galvanized steel. Each time a crew reported what it found, the researchers could use that information to revise their estimates for other homes. Choosing the next address mattered. The city paid contractors $5,000 to replace a line and $3,000 for an excavation that found nothing requiring replacement.

In 2018, an engineering firm took over the work and chose sites using its own priorities. That year, only about 15 percent of excavations turned up a line that needed replacing. The share rose again when Flint returned to using the model to help select homes.

Sometimes the visit is already scheduled, and the decision is what to ask someone to check while they’re there. Suppose a supplier is discontinuing a pump and purchasing has a month to place a final order. Buy too few and a machine could sit idle for lack of a spare. Buy too many and the company could be stocking pumps for machines that no longer use them. Before deciding how many to order, the buyer asks an AI agent to work out how many machines still have that model installed.

The original parts lists are a reasonable place to start, though several machines have been rebuilt over the years. The maintenance records settle the question for some of them. One work order names the newer pump a technician installed in place of the old one. Another shows that a spare was ordered for a machine and later returned unused. That tells the buyer what happened to the spare, but leaves open which pump was in the machine when the technician left.

One of the better records might come from a technician who went out to replace a drive belt. While the housing was open, he noticed a leak around the pump and wrote down its model number. The visit was filed as a belt repair, though for the buyer’s purposes it’s a recent sighting of the very pump the company may need to keep in stock.

For the machines it still can’t account for, the agent could check the service schedule. The note from the belt repair gives it a reason to look beyond work scheduled on the pumps themselves. If a technician will have one of those machines open for another job next week, the agent could add a request to the work order asking the technician to record the pump’s model number.

A bank preparing to renew a software contract might face much the same question. Its records show which applications were built to use the product, though some have since been modernized. If a few of those applications are due for release before the contract comes up for renewal, an agent could ask the teams to check during testing whether they still use the software. The person negotiating the renewal would know which of those applications still depend on the product and which can come out of the discussion.

If the pump order or the renewal were due that afternoon, a careful reading of the records might be the best either buyer could expect. With a month to go, the agent could get a question onto a work order or into a release test while there’s still time for the answer to change the purchase.

*Algorithm & Blues publishes on Sundays. If this was forwarded to you, you can subscribe at [joefuqua.blog](https://joefuqua.blog).*

**Research references**

Jacob Abernethy, Alex Chojnacki, Arya Farahi, Eric Schwartz, and Jared Webb. [ActiveRemediation: The Search for Lead Pipes in Flint, Michigan](https://www.kdd.org/kdd2018/accepted-papers/view/activeremediation-the-search-for-lead-pipes-in-flint-michigan). KDD, 2018.

Jared Webb, Jacob Abernethy, and Eric Schwartz. [Getting the Lead Out: Data Science and Water Service Lines in Flint](https://storage.googleapis.com/flint-storage-bucket/d4gx_2019%20%282%29.pdf). 2020.
