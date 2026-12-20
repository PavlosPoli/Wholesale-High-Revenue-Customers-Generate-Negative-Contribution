# Wholesale: Customer Profitability Review
### Management report

**Analysis window:** Oct 2025–Sep 2026 (prior window: Oct 2024–Sep 2025)
**Data cut-off:** 30 Sep 2026
**Prepared:** 15 Oct 2026

**Labels:**
- **[Obs]** observed or calculated from the data.
- **[Int]** our interpretation.
- **[Hyp]** a possible cause the data cannot prove.
- **[A]** an assumption used in an estimate.

Every impact is an **estimate**, shown as a range.

---

## Executive summary

**In one sentence:** The company's problem is not that its biggest customers lose money. It is that it has stopped charging for some of its costs: a paper cost rise never passed on, goods shipped to customers who stopped paying and one rep's discounts.

**What I found**

| # | Finding | Evidence | Confidence |
|---|---|---|---|
| 1 | **Revenue grew 6.8% (to €35.38M), but contribution after delivery stayed flat at €5.73M.** CM3 margin fell from 20.8% (Oct 22–Sep 23) to 16.2% | Model, reconciled | High |
| 2 | **All of the gross-margin decline is paper.** On 1 Feb 2025, paper purchase prices rose 15.6% (supplier invoices: +17%), but selling prices rose only about 2%. Paper margin fell from 21.7% to 8.2%; every other category held at about 28% | Two independent sources | High |
| 3 | **Big customers earn the most euros, at a lower margin.** Only 32 of 1,348 accounts lose money (−€54.9k, 1% of contribution), and only one of them is in the top 50 by revenue | Robust across allocation methods | High |
| 4 | **78% of all customer losses come from 7 accounts that stopped paying** (last payment between Dec 2022 and Jul 2025), yet Meltemi kept delivering to them (€97.7k in the window) | Actual unpaid balances | High |
| 5 | **One rep (REP-09) has given 8% manual discounts on most orders since Sep 2024.** The other 19 reps average about 0.45%. That is €159k a year above what the customer mix explains | Payments confirm the discounts were billed | High |
| 6 | **Since Jan 2026, customers order more often and in smaller amounts, mainly through the web shop** (drops +33%, revenue +8%). Small drops look loss-making on average cost, but an extra drop costs only about €1–2 in cash | Trip-level regression | High (pattern) / unknown (cause) |

**What I recommend:** seven actions, with an expected **€589k a year** (range €204k–€1.25M) plus about **€413k of one-off cash** from collections.

Three quick, low-risk actions carry 82% of the expected value:
1. Pass on the paper cost increase.
2. Put the 7 non-paying accounts on credit hold.
3. Introduce discount approval limits for REP-09 (and a threshold rule for all reps).

**I do not recommend dropping small customers.** It would save little cash and lose positive gross margin.

<img width="1760" height="896" alt="image" src="https://github.com/user-attachments/assets/dbf4ae63-a254-458b-b508-4596d6e5addb" />

---

## The decision this changes

| | Before this review | After this review |
|---|---|---|
| **Rule** | Protect accounts by revenue rank | Manage by *driver*: price recovery, credit control, discount governance, service terms |
| **View of large accounts** | Assumed to hide losses | They earn the most euros at lower margins. Only one top-50 account loses money, and its loss is smaller than its manual discount |
| **View of small accounts** | Candidates for exit | Losses are mostly *allocated* delivery cost that would stay. Change terms (fee, delivery days) instead of exiting |
| **Biggest lever** | Customer selection | **Paper pricing**, which accounts for most of the margin erosion. It is a pricing issue, not a customer one |

---

## Definitions

| Term | Definition (approved, Phase 4) |
|---|---|
| Net revenue | Delivered qty × list price × (1 − agreed %) × (1 − manual %). Rebuilt from lines; matches payments to the cent on 91.3% of invoices |
| **CM1** gross margin | Net revenue − cost of goods (purchase price in force on the order date) |
| **CM2** commercial contribution | CM1 − credit notes − bonuses (bonus derived: rate × qualifying sales; the rule is assumed) |
| **CM3** after delivery | CM2 − delivery cost. Base allocation = **hybrid**: crew and tolls per stop, fuel by kg |
| **CM4** after cash costs | CM3 − financing cost − estimated write-offs. Write-off and DSO rates come from a matured cohort (invoices Oct 2024–Dec 2025). **The financing rate is not supplied, so financing = €0 in CM4 for now** |
| Avoidable contribution | Range: low = CM4 (all costs leave with the account); high = CM4 + delivery cost (the truck still runs) |
| Rates | Always sum(numerator) ÷ sum(denominator), never an average of averages |

**Two CM4 totals appear and both are correct:**
- **€5.66M** includes the UNATTRIBUTED member (revenue that cannot be linked to a customer) and reconciles to the sales lines.
- **€5.61M** covers the 1,348 ranked customers.
- The €50.0k difference is the unattributed member.

## 5. Data quality: what was fixed and what remains

The data was reliable enough for decisions after cleaning. 23 issues were found in Phase 2, plus one more (DQ-24) during cleaning.

**What mattered most:**

| Issue | Treatment | Remaining effect |
|---|---|---|
| System switch on **31 May / 3 Jun 2024**, not Oct 2023 as in the brief; the two systems share no IDs | Joined through the ID map plus a same-digit rule. 67 customers and 20 products are pending confirmation | Pending links = 1.83% of window revenue. Switching them off leaves 18 of the bottom 20 unchanged |
| Invoices carry no amounts | Revenue rebuilt from lines | 97.9% of invoices match payments within 0.5% |
| Prices off by 100× (966 order lines; 18 price-history entries) | Fixed and checked against payments | None |
| BGN prices | Converted at the fixed 1.95583 | None |
| Duplicate customers and products (45 + 15) | Merged into their twin (pending confirmation) | None material |
| Trip-cost outliers (€183.7k) | Set to route medians; the recorded value is kept as a sensitivity | 16 of 20 bottom accounts unchanged |
| Bonuses never recorded | Derived from agreements (rule assumed) | Bonus = 1.2% of revenue; removing it keeps 19 of 20 |
| Unlinked payments (€1.36M); "X" payments (€243k) | Kept and flagged; "X" excluded by switch | Keeping "X" changes nothing in the ranking |
| Recent invoices still open (right-censoring) | Cash costs taken from a matured cohort | — |

**Reconciliation [Obs]:**
- **25 of 25** model integrity tests pass.
- Revenue agrees to the cent across sales lines, invoices, the monthly mart and the window mart.
- Settlement exceeds the rebuilt billing by 0.09–0.14% a year.
- **A tolerance has still not been agreed** (proposal: ±0.5%).

## 6. KPI summary

| KPI | Oct 22–Sep 23 | Oct 23–Sep 24 | Oct 24–Sep 25 | **Oct 25–Sep 26** | Change vs prior |
|---|---|---|---|---|---|
| Net revenue | €26.63M | €30.54M | €33.13M | **€35.38M** | +€2.24M (+6.8%) |
| CM1 % | 27.4% | 26.7% | 23.4% | **22.3%** | −1.1 pp |
| CM2 % | 25.7% | 24.7% | 21.6% | **20.5%** | −1.1 pp |
| CM3 € / % | €5.54M / 20.8% | €6.19M / 20.3% | €5.73M / 17.3% | **€5.73M / 16.2%** | +€5k (+0.1%) / −1.1 pp |
| CM4 excl. financing | €5.48M / 20.6% | €6.13M / 20.1% | €5.67M / 17.1% | **€5.66M / 16.0%** | −€6k (−0.1%) |
| Delivery cost % of revenue | 4.85% | 4.45% | 4.33% | **4.32%** | flat |
| Drops | 20,440 | 22,364 | 23,782 | **29,944** | +25.9% |
| Accounts with CM4 < 0 | | | | **32 of 1,348** (2.4%) | |
| Financing cost per 1 pp of rate | | | | **€72k/yr** | rate pending |

Margins are % of net revenue in the same window.

**What moved CM1, prior window → window** (continuing products, residual €0):

| Effect | € |
|---|---|
| Volume | +434k |
| Price | +755k |
| **Unit cost** | **−897k** |
| Mix | +4k |

**What moved CM3:** the drop count cost −€371k, offset by a lower cost per drop (+€275k).

---

## 7. Detailed findings

### 7.1 Revenue rank vs contribution (Q1)

![Big customers still earn the most; the 32 loss-makers are almost all small](charts/01_revenue_vs_contribution.png)

**[Obs] Revenue rank predicts contribution in euros, but not margin.**
- Rank correlation of revenue with CM4 €: **0.95**. With CM4 margin %: 0.39.
- 25 of the 32 loss-makers sit in the two smallest revenue deciles.
- The top decile brings 56.4% of revenue and 45.5% of CM4, at a 12.9% CM4 margin (19.9–21.5% in deciles 2–6).
- **H1 is partly supported:** big accounts earn lower margins, not losses.

![The last 32 accounts give back only €55k — 1% of total contribution](charts/05_whale_curve.png)

### 7.2 Paper: the main cause of margin erosion

![All of the margin decline is paper](charts/03_paper_margin.png)
![Paper margin dropped in one step](charts/04_paper_margin_monthly.png)

**[Obs] Paper costs jumped once and stayed up.**
- Purchase prices rose a median 15.6% on 1 Feb 2025, across all 91 paper products and all 3 suppliers.
- Supplier invoices confirm it: +17% from Mar 2025.
- List prices change each 1 Jan, and paper net price rose only about 2%.
- Paper is 30% of revenue. In the window its CM1 is €0.88M; at the 2022–23 margin it would have been €1.45M higher. This is the size of the gap, not a recoverable amount.

**[Hyp]** The annual price update missed the February cost step, or contracts fix paper prices. Neither can be tested without pricing records.

### 7.3 Price leakage and discounts (Q2)

**[Obs] Discounts are deepest for the biggest customers.**
- Leakage (agreed + manual + bonus + credits, as % of list): 25.9% in the top revenue decile and **29.6% for retail chains**, against 9.8–17.7% elsewhere.
- **H2 is supported.**

![From Sep 2024 one rep discounts 8% of value](charts/08_rep09_discount.png)

**[Obs] One rep, REP-09, stands apart on manual discounts.**
- 8.0% of value, against 0.42–0.49% for each of the other 19 reps.
- After adjusting for segment and drop size, that is 7.5× the expected level: **€159k above expectation** in the window.
- Fixed discount levels of 5, 8, 10, 12 and 15%.
- Payments confirm it was billed: 96.3% of invoices settle within 0.5%.
- Two retail chains (CUS-00261, CUS-00356) received €97.7k of it.
- **H3 is supported for REP-09 only.**
- **[Hyp]** The cause (authority change, instruction, or system default) cannot be tested without approval logs.

**[Obs] Credit notes are small and spread out.**
- 0.60% of revenue, across 999 customers.
- Price-error credits spiked briefly after the system switch (Jun–Sep 2024), then returned to normal.
- **H6 is not supported** for the window.

### 7.4 Delivery and order size (Q3–Q4)

![Drops under €100 are 19% of deliveries but 0.6% of revenue](charts/06_drop_size_bands.png)
![Since January 2026, customers order more often and in smaller amounts](charts/07_drop_trend.png)

**[Obs] Small drops are expensive at average cost, and there are many more of them.**
- On average (hybrid) cost, drops under €100 cost 105% of their revenue. **The size depends on the method:** 124% under stops, 15% under weight.
- **H4 is supported in direction.**
- From Jan 2026, revenue per drop fell about 20% and web-shop drops rose 73% (Jan–Sep vs Jan–Sep). 1,008 of 1,396 customers order more often.
- **[Hyp]** A web-shop change around January 2026. No policy history exists to confirm it.

**[Obs] Cost per drop on a route depends on drop density, not distance.**
- Correlation with drops per trip: r = −0.79. With km: r = −0.02. 22 routes.
- **H5 is not supported as stated.**

**[Calc] An extra drop costs very little in cash.**
- Crew cost is driven by trips, not drops: an extra drop adds €0.74–1.57 of crew cost (regression over 11,772 trips).
- **[Int]** Cutting small drops saves little cash. Cutting trips saves more.

### 7.5 Payment behaviour and write-offs (Q5)

**[Obs] Every segment pays later than its terms.** Value-weighted, from the matured cohort:

| Segment | Days past terms |
|---|---|
| Public sector | +33 |
| Restaurants | +24 |
| Hotels | +21 |
| Independent shops | +21 |
| Cleaning companies | +19 |
| Retail chains | +14 |

**[Obs] Write-offs are concentrated in a few accounts.**
- €79.8k in total; 14 customers, of whom the top 10 hold 97%.
- The 7 non-paying accounts have 96–100% of their Oct 2025–Mar 2026 invoices unpaid. Company-wide, only 2.8% of invoices that old are still open.
- **H7 is supported for write-offs.** Financing cannot be tested until the rate is given.

### 7.6 Where losses come from, and how avoidable they are (Q6, Q8)

![Non-payment drives 78% of all customer losses](charts/09_loss_drivers.png)

**[Obs] Two kinds of loss-making account.**
- **7 accounts** stay negative even if their delivery cost stays behind. These are the non-payers.
- **25 accounts** are negative only if their delivery cost leaves with them.
- Avoidable contribution of the 32: **−€54.9k to −€35.7k**.
- The 5 worst accounts hold 81% of all negative CM4.

**[Obs] Where low margins concentrate.**
- **Retail chains:** CM4 margin 9.0% on 38% of revenue.
- **Branch B05:** 10.3%, with 9 of its 66 customers negative. It runs the thinnest routes, R051 and R052.
- **Restaurants:** 16 negative accounts and the highest delivery cost (9.7% of revenue).

### 7.7 Robustness (Q9)

![The bottom-20 list survives most tests](charts/10_robustness.png)

**[Obs] How stable the bottom 20 is.**
- The 7 non-payers stay at the bottom under every test except overhead allocation.
- The small-account tail moves with the delivery-cost method: 13–18 of the bottom 20 stay.
- Allocating overheads by revenue makes 333 accounts negative, including the retail chains. This is a sensitivity only: overheads are mostly fixed.
- The system switch did not distort ranks: rank correlation was 0.64 across the switch, against 0.63–0.69 in periods without one. **H9 is supported.**
- Year to year, only 9 of the bottom 20 repeat. **[Int]** One year's list is a weak basis for exiting small accounts.

**Hypothesis scorecard:**

| | Verdict |
|---|---|
| H1 | Partly supported |
| H2 | Supported |
| H3 | Supported (REP-09 only) |
| H4 | Supported (direction) |
| H5 | Not supported |
| H6 | Not supported |
| H7 | Supported for write-offs; financing untested |
| H8 | Answered by the portfolio below |
| H9 | Supported |

---

## 8. Prioritised action portfolio

Every action has an owner, a primary KPI, a guardrail, an evaluation method and an evaluation period. The machine-readable version is `data/action_register.csv`.

| P | Action | Owner | Primary KPI | Guardrail | How evaluated | Reliable evaluation | Confidence |
|---|---|---|---|---|---|---|---|
| 1 | **A2** Pass on the paper cost increase | Commercial director (finance manager validates) | Paper CM1 % and net price per unit | Review if repriced paper volume falls more than 10% (same months, adjusted for non-paper volume) | Difference-in-differences: paper vs other categories; repriced vs not yet repriced | 6–12 months | Medium |
| 1 | **A1** Credit hold on the 7 non-payers, plus a standing hold rule | Finance manager | New unpaid invoices to the 7 (target 0); next cohort write-off rate | Finance manager signs off every exception | Invoice tracking; matured cohort | 7–9 months | High |
| 1 | **A3** Discount approval limits for REP-09; threshold rule for all reps | Commercial director | Manual discount % of base on REP-09 lines | Review if REP-09 customer volume falls more than 10% vs other reps | Difference-in-differences vs other reps' customers | 3–6 months | High / Medium |
| 2 | **A7** Collections on late payers (non-retail) | Finance manager | Value-weighted DSO and days beyond terms, new cohorts | Never block supply under A7 | Cohort DSO vs matched months | 6–9 months | Medium |
| 2 | **A5** Fee on web-shop orders under €100, branch by branch | Commercial director + web-shop owner (TBC) | Web orders under €100; drops per trip; trips | Pause if small customers' revenue falls more than 5% vs control branches | Staggered rollout by branch | 6–12 months | Low–Medium |
| 2 | **A6** More drops per trip on R051, R052, R031 | Logistics manager | Drops per trip; trips; cost per drop | At least 1 delivery a week; route revenue vs other routes | Difference-in-differences vs the other 19 routes | about 6 months | Low–Medium |
| 3 | **A4** Retail-chain terms at renewal | Commercial director + managing director | Per-account CM3; discount + bonus % of gross | Walk-away if account CM3 would turn negative; MD approves top-10 accounts | Before/after per account, with retention | 12+ months | Low |
| — | **A8** Close data gaps; quarterly model refresh | Finance manager | Open decisions closed; data feeds live | — | Quarterly refresh | first refresh about 3 months | n/a |

**Considered and not recommended [approved Phase 6]:**
- **Exit the 25 small delivery-driven accounts.** It saves little cash and loses positive CM1; their ranking is also unstable.
- **Exit CUS-00261.** Its €49.9k manual discount is larger than its €6.8k loss.
- **Rank customers on fully loaded profit.** The overhead allocation has no causal basis.
- **Target "remote" routes.** Density, not distance, drives cost.

## 9. Impact calculations

![Three quick actions carry 82% of the expected €589k a year](charts/11_impact_ranges.png)

All amounts are €/year at window volumes. Parameters marked [A] are assumptions; the data has no price elasticities or contract terms. Staff time is shown in person-days, because Meltemi has not supplied staff rates.

| Action | Formula (plain text) | Baseline | Eligible population | Controllable share / improvement [A] (cons / exp / opt) | Conservative | **Expected** | Optimistic | Costs |
|---|---|---|---|---|---|---|---|---|
| A2 | ΔCM1 = R × [(p + m0) × (1 − v) − m0] | Paper CM1 €880,773; m0 = 8.21% | R = paper revenue €10,732,196 × e | e = 64 / 80 / 100%; p = 3 / 5 / 8%; v = 8 / 5 / 2% | 144,798 | **372,593** | 823,789 | 10–15 person-days |
| A1 | L × (WO − CM2 + drops × mc) + K × WO; one-off = r × open | CM4 −€42,818; WO €65,483; CM2 €29,783; 155 drops; open €68,563 | 7 accounts, €97.7k revenue | L/K = 100/0, 100/0, 70/30%; mc = €0 / €1.64 / €1.64; r = 0 / 10 / 25% | 35,700 | **35,954** (+6,856 one-off) | 44,813 (+17,141 one-off) | 3–5 person-days |
| A3 | excess × r − c × revenue × CM3 margin | Excess €159,090 | REP-09 orders, €2,123,615 revenue; CM3 margin 8.59% | r = 25 / 50 / 75%; c = 3 / 2 / 1% | 34,298 | **75,895** | 117,492 | 2–4 person-days + configuration |
| A7 | cash = revenue ÷ 365 × days; annual = cash × rate | Non-retail revenue €21,524,360 | Non-retail customers | days = 3 / 7 / 12 | one-off 176,913 | **one-off 412,796** | one-off 707,650 | 0.2–0.5 FTE |
| | | | | | €1,769/yr per 1 pp | €4,128/yr per 1 pp | €7,077/yr per 1 pp | |
| A5 | N × (pay × F + (combined + lost) × mc) − small revenue × lost × 31% | 4,500 web drops under €100; €160,378 revenue | Same | F = €5 / 8 / 10; pay/combined/lost = 40/45/15, 40/50/10, 45/50/5%; mc = €0.81 / 1.64 / 1.64 | 3,739 | **13,863** | 21,826 | Web-shop change (cost unknown) |
| A6 | trips avoided × (fuel + tolls + s × crew) − v × route revenue × 10% | 3 routes, 684 trips | R051, R052 (+ R031) | target 3.5 / 4.0 / 4.5 drops per trip; s = 0 / 50 / 100%; v = 1 / 0.5 / 0% | 2,733 | **23,740** | 56,695 | 5–10 person-days |
| A4 | gross × pp × (1 − v) − v × CM3 | Retail CM3 €1,219,344 | 46 chains, gross €18,577,990 | pp = 0.25 / 0.5 / 1.0; v = 5 / 2 / 0% | **−16,844** | **66,645** | 185,780 | Negotiation time |
| **Total A1–A6** | | | | | **204,424** | **588,690** | **1,250,395** | |

Context: window CM4 excluding financing is €5.66M.

**Why the total is not a clean sum:**
- A3 and A4 overlap on two retail chains, so A4 negotiates only agreed discounts and bonuses.
- A2 and A4 partly overlap on retail-chain paper.
- Run A2 and A3 before A4, so their effects can be measured separately.

**Confidence of each estimate:**

| Action | Confidence | Why |
|---|---|---|
| A2 | Medium | The cost gap is certain; customer reaction is assumed. The result stays positive at p = 3% as long as volume loss is below about 27% |
| A1 | High | |
| A3 | High (baseline) / Medium (reaction) | |
| A7 | Medium | |
| A5 | Low–Medium | |
| A6 | Low–Medium | Whether crew cost varies by trip is unknown |
| A4 | Low | The conservative case is negative |

## 10. Results timeline

![First results 2–6 months after go-ahead; reliable answers take 7–14 months](charts/12_timeline.png)

| Action | Implementation | First leading indicator | First business result | Reliable evaluation | Why the evaluation takes this long |
|---|---|---|---|---|---|
| A1 | 1–2 weeks | 1–4 weeks | 1–2 months | 7–9 months | Write-offs land about 210 days after the invoice (p90 242) |
| A2 | 4–8 weeks | 1–2 weeks after the price date | 1–2 months | 6–12 months | Paper is strongly seasonal, so volume loss needs same-month comparison |
| A3 | 2–4 weeks | 1–2 weeks | 1 month | 3–6 months | Churn among about 70 customers needs at least a quarter |
| A7 | 4–6 weeks | 1–3 months | 2–4 months | 6–9 months | New invoices must reach terms (27–88 days), then mature |
| A5 | 4–8 weeks | 2–4 weeks | 1–3 months | 6–12 months | The July peak must pass, with branch comparisons |
| A6 | 4–8 weeks | 1–2 weeks | 1–2 months | about 6 months | Customer retention plus a seasonal check |
| A4 | 3–12 months (renewal dates unknown) | At signature | 1–2 months after new terms | 12+ months | Bonuses settle by calendar year |

**Suggested sequence:** start A1, A2 and A3 now; A5, A6 and A7 next; A4 at each renewal; A8 throughout.

## 11. Limitations and what cannot be concluded

| Gap | What it means | Data needed |
|---|---|---|
| No financing rate | CM4 excludes financing; A7 is shown as cash plus a saving per 1 pp | Cost of debt or required return |
| Bonus rule assumed | Bonus is 1.2% of revenue, unverified | Bonus payment records |
| No crew hours or overtime | The A5 and A6 savings depend on whether crew cost varies by trip | Driver hours, overtime |
| No pricing or contract history | Cannot say why paper prices lagged, or which contracts allow change | Price-update log, contract clauses, renewal dates |
| No web-shop policy history | Cannot say why small orders grew | Minimum-order and delivery-fee history |
| No credit limits or holds | Cannot say why non-payers kept receiving goods | Credit-control settings |
| No discount approval log | Cannot say why REP-09's practice began | Approval records |
| No sales-visit cost | Accounts that need many visits may look better than they are | Visit log |
| Customer attributes are a snapshot | Segment and terms are applied to the whole window | Attribute history |
| Window ends 30 Sep 2026 | Late credits and write-offs are still arriving | Refresh after Q1 2027 |
| Correlation is not cause | The drop trend, route density and REP-09 findings are patterns, not proven causes | The data above |

**Decisions still open (needed before go-live):**
- reconciliation tolerance;
- bottom-20 stability threshold;
- financing rate;
- base delivery method and the avoidable split;
- bonus rule;
- keep or drop the pending links;
- action owners for credit control and the web shop.

## 12. Changes since approval and open inconsistencies

| # | Item | Status |
|---|---|---|
| **E1** | **Marginal cost per drop** in A1 and A5 was €2.30 in the approved Phase 6. It wrongly added the hybrid *average* fuel cost (€0.70) to the regression crew cost. The regression gives €1.64. Effect: A1 expected −€102, A5 expected −€1,782; portfolio expected €590,574 → **€588,690**, optimistic €1,252,100 → **€1,250,395**. No priority or conclusion changes | **Corrected** in all deliverables. The approved version is kept in `audit_outputs/K_impact_scenarios_v1_approved.csv` |
| I1 | The brief and the Phase 1 charter (H9) date the system switch to Oct/Nov 2023; the data shows 31 May / 3 Jun 2024 (DQ-02) | Deliverables use Jun 2024. **Awaiting Meltemi confirmation** |
| I2 | Two CM4 totals, €5.66M and €5.61M | Not an error: the €50.0k difference is the UNATTRIBUTED member. Both are labelled |
| I3 | The approved Phase 6 timings did not say whether "first result" and "evaluation" periods run from go-ahead or from go-live | The timeline chart counts them from go-live (upper bounds). **Please confirm** |
| I4 | Small-drop counts: Jan–Sep 2025 → 2026 figures (854 → 5,520) include unattributed drops; window figures (5,711) exclude them | The direction is unaffected. Both are labelled |
| I5 | Reconciliation tolerance and stability threshold not agreed (success criteria 1–2 of the brief) | **Open.** Results are reported against the proposals (±0.5%; 13–18 of 20 observed) |
