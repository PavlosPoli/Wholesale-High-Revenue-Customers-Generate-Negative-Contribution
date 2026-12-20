# Wholesale: Customer Profitability Review (summary)

Oct 10, 2026 · @Pavlos Poli

The business sold more in the last 12 months, but it kept no more money: revenue rose 6.8% to €35.38M while contribution after delivery stayed flat at about €5.7M.

## Business context

The business is a wholesale distributor. It sells to 1,348 customers from 7 branches in Greece, Bulgaria and Cyprus and delivers on 22 routes. The window studied is Oct 2025–Sep 2026, compared with the same 12 months a year earlier.

- Margin after delivery (CM3) fell from 20.8% (Oct 2022–Sep 2023) to 16.2%.
- The brief’s belief: “our biggest customers are losing us money.”
- The business switched ERP systems on 31 May / 3 Jun 2024 (not in Oct 2023, as the brief said), so the history sits in two systems that share no IDs.

In simple words: the business sells more every year but the money left over has stopped growing. Someone had to find out where it goes.

## Business goal

The goal is to find out which customers really make money once every cost of serving them is counted, and to say what to change. The brief’s starting belief (big customers lose money) was a hypothesis to test, not a fact to build on.

- Rank 1,348 customers by contribution after discounts, credits, bonuses, delivery, late payment and write-offs, not by revenue.
- Explain why revenue grew 6.8% while contribution stayed flat.
- Turn the answer into actions with an owner, a measure, a guardrail and an impact range.

Shared overheads and sales-rep visit cost are outside the base case (the brief excluded them, and there is no visit data). The financing rate was not supplied, so financing is €0 in the final layer (CM4) for now.

In simple words: before deciding who to keep, count what each customer really costs.

## Dataset structure

The raw data has 45 tables (about 2.5M rows) from two ERP systems. It was cleaned and rebuilt into a model with one sales-line fact at the centre, and revenue ties to the cent across every level. Every join is a left join from the fact being built, and every row count was tested, so no join added or lost a record.

<img width="4266" height="1268" alt="image" src="https://github.com/user-attachments/assets/cb4cb4b3-0851-4610-8666-8d51f20426c3" />

Read it left to right: raw tables feed the sales lines, drops (deliveries) hold the trip and customer links, invoices follow drops one to one, and the marts roll everything up to one row per customer.

| Grain (one row is...) | Table | Used for |
| --- | --- | --- |
| a delivered order line | fct\_sales\_line | Cost of goods, product mix |
| a delivery (drop) | fct\_drop\_cost | Cost to serve: drop size, stops, kg |
| an invoice | fct\_invoice | Payment behaviour, write-offs |
| a customer by month | mart\_customer\_month | Trends over time |
| a customer (one row) | mart\_customer\_window | Ranking and the decision |

One order equals one drop equals one invoice. Contribution is built in layers: CM1 = revenue minus cost of goods; CM2 = CM1 minus credits and bonuses; CM3 = CM2 minus delivery cost; CM4 = CM3 minus estimated write-offs. Revenue of €300,591 that cannot be linked to a customer (UNATTRIBUTED) is kept in company totals but left out of customer rankings.

## Analytical techniques and why I used them

The core business question is whether the business's biggest customers really lose money, and if not, where the money goes. Each part of it was turned into an analytical question and matched to the simplest method that could answer it. Customer data is heavily skewed (the top 10% hold 56.3% of revenue), so most tests compare ranks or resample the data instead of using averages. No black-box model was needed, because none would have changed the decision.

| Business question | Analytical question | Technique | Why this one |
| --- | --- | --- | --- |
| Can we trust the numbers? (Q0) | Do the legacy and current systems join into one customer history that reconciles to invoiced revenue? | Reconciliation and join tests | Every later number depends on no join adding or losing a record. Revenue is €35,376,110 at every level and 25 of 25 tests pass |
| Do the biggest customers lose money? (Q1, Q8) | Does revenue rank predict contribution rank, and how many top accounts have negative CM4? | Contribution layers CM1–CM4, ranking and concentration | One profit figure hides the cause; layers show it. Rates are always total ÷ total, never an average of averages. Result: 32 loss-makers, 1 in the top 50 |
| Why did margin fall while revenue grew? (Q2) | Where does price leak between list price and what the business keeps, and which effect moved gross margin? | Price, volume, unit-cost and mix bridge | Splits one change into its causes with no unexplained remainder: unit cost −€897k, price +€755k, volume +€434k, mix +€4k |
| Is one rep’s discount level just chance? (Q2) | Is that rep’s manual discount beyond what customers of the same kind would produce? | Permutation test within segment and drop-size groups | Compares the rep with similar customers and assumes no distribution. Result: 7.5 times the expected level, Holm p = 0.004 |
| Do small, frequent orders drive delivery cost? (Q3, Q4) | Does delivery cost change with the allocation method, and what does one extra drop really cost? | Four allocation methods plus a marginal-cost regression on trips | Allocation is a choice, so I tested it. Average cost per drop overstates the saving from dropping small orders; an extra drop costs about €1–2 in cash |
| Why are orders smaller and more frequent? (Q4) | Did average drop value change suddenly or drift, and when? | Interrupted time series with placebo dates | Separates a step from a slow drift. Result: −20.8% in a step in Feb 2026, beyond any placebo date. This is why the web shop is not shown to be the cause |
| Which losses are real and avoidable? (Q5, Q6, Q9) | What do late payment and write-offs cost, how much of each loss leaves with the account, and does the bottom 20 survive other methods and cleaning choices? | Avoidable-cost range, matured-cohort write-off rates and sensitivity switches | Exiting saves only the costs that leave. Turning off pending links, trip-cost fixes or the bonus rule leaves 16–19 of the bottom 20 unchanged |
| What is each action worth, and how will we know it worked? (Q7) | What is the profit effect of each action as a range, and against which comparison group is it checked? | Scenario ranges and before-and-after comparison groups | The data has no price elasticities, so impacts are ranges with stated assumptions rather than single numbers |

Also used in the exploratory work, to describe and check patterns rather than decide: rank correlations (Spearman, with false-discovery control), outlier tests on the median and MAD, Kruskal–Wallis and Jonckheere–Terpstra rank tests, Fisher’s exact test with odds ratios, and bootstrap confidence intervals with a fixed seed. Statistical tests show that a pattern is unlikely to be chance. They do not show why it happened.

In simple words: I used simple, checkable methods, and asked each result: could this be luck, and does it survive a different way of counting?

## Insights summary

The big customers are not the problem. The business stopped charging for some of its costs: a paper cost rise never passed on, goods shipped to customers who stopped paying, and one rep’s discounts.

| # | Insight | Evidence (denominator) | Confidence |
| --- | --- | --- | --- |
| 1 | Revenue grew 6.8% to €35.38M, but contribution after delivery (CM3) stayed flat at €5.73M, and its margin fell from 20.8% to 16.2% | Reconciled model, 12-month window | High |
| 2 | All of the gross-margin decline is paper. Paper purchase prices rose 15.6% on 1 Feb 2025 (supplier invoices: +17%), selling prices rose about 2%. Paper margin fell from 21.7% to 8.2%; other categories held near 28% | Two independent sources | High |
| 3 | Only 32 of 1,348 accounts lose money (2.4%), together −€54.9k or 1% of contribution. Only 1 is in the top 50 by revenue. The top 10% bring 56.3% of revenue, but at a lower margin | Holds across four delivery-cost allocation methods | High |
| 4 | 7 accounts that stopped paying cause 78% of customer losses, yet the business kept delivering to them (€97.7k in the window) | Actual unpaid balances | High |
| 5 | One rep (anonymised here) gives manual discounts of about 8% on most orders; the other 19 reps average about 0.45%. That is €159k a year above what the customer mix explains. A permutation test puts this far beyond chance (Holm p = 0.004) | Payments confirm the discounts were billed | High |
| 6 | Since Jan 2026 customers order more often in smaller amounts: drops +33% and revenue +8% since Jan 2026. Over the full window, drops rose 25.9% (29,944 vs 23,782). Average drop value fell 20.8% in a sudden step in Feb 2026, beyond any placebo date | Trip-level regression and time-series test | High (pattern), unknown (cause) |
| 7 | 10.7% of drops (3,215 of 29,944) cost more to deliver than their value, but an extra drop costs only about €1–2 in cash, so small drops are not a reason to drop customers | Marginal-cost regression | Medium |

&#91;Int\] The size of the loss on small accounts depends on how delivery cost is shared, so those accounts are not clear exit cases. \[Hyp\] The web shop may have driven the smaller orders, but its share rose gradually (+1.1 pp, p = 0.20) while drop size fell suddenly, so the data does not support it as the cause. Correlation in this data cannot prove cause.

In simple words: the biggest customers are not losing money. The leaks are a price that was never raised, customers who stopped paying, and one person giving too many discounts.

## Recommendations

Manage customers by the driver of the loss, not by revenue rank, and start with the three low-risk fixes that carry most of the value.

- **Recover the paper cost increase through pricing.** This is the largest lever, and it is a price issue, not a customer issue.
- **Stop supplying customers who have stopped paying.** Put the 7 non-payers on credit hold and adopt a standing hold rule.
- **Govern discounts.** Set approval limits, starting with the one rep whose manual discounts stand out, and a threshold rule for all reps.
- **Reduce the cost of small orders without exiting small customers.** Use a fee on small web orders and denser routes, tested branch by branch.
- **Renegotiate retail-chain terms at renewal,** with a walk-away floor so no account turns loss-making.
- **Close the data gaps** (financing rate, bonus rule, the 67 customers and 20 products pending confirmation) and refresh the model every quarter.

## Estimated impact

The actions together are estimated at €589k a year (range €204k–€1.25M), plus about €413k of one-off cash from collections. This is an estimate, not a guaranteed result. For scale, CM4 excluding financing in the window is €5.66M.

| Action | Conservative (€/yr) | Expected (€/yr) | Optimistic (€/yr) | Confidence |
| --- | --- | --- | --- | --- |
| A2 Pass on the paper cost increase | 144,798 | 372,593 | 823,789 | Medium |
| A3 Discount limits (one rep, plus a threshold for all) | 34,298 | 75,895 | 117,492 | High / Medium |
| A4 Retail-chain terms at renewal | −16,844 | 66,645 | 185,780 | Low |
| A1 Credit hold on 7 non-payers | 35,700 | 35,954 | 44,813 | High |
| A6 More drops per trip on 3 routes | 2,733 | 23,740 | 56,695 | Low–Medium |
| A5 Fee on web orders under €100 | 3,739 | 13,863 | 21,826 | Low–Medium |
| **Total A1–A6** | **204,424** | **588,690** | **1,250,395** |  |

A7 (collections on late payers) adds one-off cash of €176.9k / €412.8k / €707.7k (conservative / expected / optimistic) and about €4.1k a year in saved financing per percentage point of rate. A1 also frees a one-off €6.9k (expected). A8 is a data and governance enabler with no value attached.

- **Where the value sits:** three quick, low-risk actions (A1, A2, A3) carry 82% of the expected value.
- **Not a clean sum:** A3 and A4 overlap on two retail chains and A2 and A4 overlap on retail-chain paper, so run A2 and A3 before A4.
- **Parameters are assumptions:** the data has no price elasticities or contract terms. A2 stays positive at a 3% price rise as long as paper volume loss stays below about 27%.
- **Costs:** mostly staff time, such as 10–15 person-days for A2 and 3–5 for A1. Staff rates were not supplied, so no euro cost is shown.

In simple words: if the plan works as expected, the business keeps about €0.6M more a year. It could be a third of that or double.

## 8. Actions

Every action has an owner, a main measure, a guardrail and a way to check whether it worked. Start A1, A2 and A3 now, then A5, A6 and A7, then A4 at each renewal, with A8 running throughout.

| P | Action | Owner | Main measure | Guardrail | Implementation | First results | Reliable answer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | A2 Pass on the paper cost increase | Commercial director (finance validates costs) | Paper margin and net price per unit | Review if repriced paper volume falls more than 10% | 4–8 weeks | 1–2 months | 6–12 months |
| 1 | A1 Credit hold on the 7 non-payers, plus a standing rule | Finance manager | New unpaid invoices to the 7 (target 0); next cohort write-off rate | Finance manager signs off every exception | 1–2 weeks | 1–2 months | 7–9 months |
| 1 | A3 Discount approval limits (one rep, then a threshold for all) | Commercial director | Manual discount % on that rep’s lines | Review if that rep’s customer volume falls more than 10% vs other reps | 2–4 weeks | 1 month | 3–6 months |
| 2 | A7 Collections on late payers (non-retail) | Finance manager | Value-weighted days to pay | Never block supply under A7 | 4–6 weeks | 2–4 months | 6–9 months |
| 2 | A5 Fee on web orders under €100, branch by branch | Commercial director with the web-shop owner (to be confirmed) | Web orders under €100; drops per trip | Pause if small customers’ revenue falls more than 5% vs control branches | 4–8 weeks | 1–3 months | 6–12 months |
| 2 | A6 More drops per trip on 3 thin routes | Logistics manager | Drops per trip; cost per drop | At least 1 delivery a week; route revenue vs other routes | 4–8 weeks | 1–2 months | about 6 months |
| 3 | A4 Retail-chain terms at renewal | Commercial director and managing director | Per-account CM3 after renewal | Walk away if account CM3 would turn negative; MD approves the top 10 accounts | 3–12 months (renewal dates unknown) | 1–2 months after new terms | 12+ months |
| Enabler | A8 Close data gaps; quarterly model refresh | Finance manager | Open decisions closed; data feeds live | n/a | 2–6 weeks | n/a | first refresh in about 3 months |

Implementation is the work to start. First results are the first business signals. A reliable answer needs a fair comparison (for example write-offs land about 210 days after the invoice, and paper is strongly seasonal).

## Decisions changed

The review changes the rule for protecting and fixing accounts: from managing by revenue rank to managing by the driver of the loss.

| Decision | Before this review | After this review |
| --- | --- | --- |
| Which customers to protect or fix | Rank by revenue; assume big accounts hide losses | Big accounts earn the most euros at lower margins. Only 1 of the top 50 loses money, and its loss is smaller than its manual discount |
| What to do with small accounts | Treat as exit candidates | Do not exit. Their losses are mostly allocated delivery cost that would stay. Change terms (a fee, delivery days) instead |
| Where the biggest lever is | Customer selection | Paper pricing. It explains the margin erosion and is a pricing issue, not a customer issue |
| Who gets credit and deliveries | Deliveries continued to the 7 non-payers (€97.7k in the window) | Hold supply to the 7 non-payers, which drive 78% of customer losses, and adopt a standing hold rule |
| How discounts are controlled | One rep averaged 8% manual discount, the other 19 about 0.45% | Approval limits, starting with the one rep whose discounts run about €159k a year above the mix, and a threshold rule for all |
| How to rank customers | Revenue rank, or fully loaded profit with allocated overheads | Contribution layers CM1–CM4, with the allocation method tested for rank stability before acting |

**Technical note.** The analysis was reproduced from raw data through a MS SQL Server model. Revenue ties to the cent across sales lines, drops and invoices.
