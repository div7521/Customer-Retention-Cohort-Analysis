# Product Brief — Customer Retention Interventions
**Dataset:** Instacart Market Basket Analysis (3.4M orders · 206K users)  
**Author:** Divyanshi Gupta  
**Date:** May 2026

---

## Situation

Cohort retention analysis across 206K users reveals a consistent and
predictable drop in activity between months 3 and 5 post first order.
Month-1 retention holds at ~99%, falls to 77% by Month-3, and reaches
only 35% by Month-7.

The user loyalty distribution is sharply polarised: 47.9% of users
are highly loyal (11+ orders), while the middle tiers are thin. This
tells us that users either convert to a grocery habit quickly, or they
churn — there is very little natural "drift back." Intervention has to
be early and precise.

---

## Data Findings

### Finding 1 — The Order 4–6 Drop-off Zone
The retention funnel holds near 100% through the first 3 orders (which
makes sense — users who placed even a few orders are already somewhat
engaged). The steepest cumulative decline happens between orders 4 and 6,
where retention drops from ~96% to 76%. This is the window where habit
either forms or breaks.

**Implication:** Interventions timed to orders 3–5 will catch users at
the moment they're most likely to churn but haven't yet.

### Finding 2 — Basket Size Is Flat (~10 items), Not Growing
Unlike typical e-commerce where loyal users expand their spend per trip,
basket size in this dataset stays essentially flat at ~10 items from
order 1 to order 15. This means the revenue opportunity from retained
users comes almost entirely from *order frequency*, not from upselling
per basket. Retention is the primary lever — not AOV.

**Implication:** Interventions should focus on bringing users back sooner,
not on adding items to their cart.

### Finding 3 — Anchor Categories Drive Habitual Behaviour
Reorder rates by department reveal a clear hierarchy:

| Department | Reorder Rate |
|---|---|
| Dairy & Eggs | 67.0% |
| Beverages | 65.4% |
| Produce | 65.1% |
| Bakery | 62.8% |
| Personal Care | 32.2% |

Dairy, beverages, and produce are "anchor" categories — items users
run out of and need to replenish. Personal care attracts trial but not
habit. Users who purchase from anchor categories on their first order
are significantly higher-probability long-term retainers.

**Implication:** First-order merchandising should surface anchor category
products prominently, even if margins are lower, because they seed habit.

### Finding 4 — The 21-Day Churn Threshold
The reorder interval distribution shows a median of 7 days, but a
meaningful tail extending past 21 days. Users who go 21+ days between
orders show substantially lower long-term retention. This creates a
clear early-warning signal that can be acted on in real time.

**Implication:** Day 10–14 post last order is the optimal intervention
window — before the 21-day threshold, while reactivation probability
is still high.

---

## Proposed Interventions

### Intervention 1 — Week-2 Reactivation Nudge

**Problem it solves:** Catching users before they cross the 21-day
churn threshold.

**Trigger:** User has not placed a second order within 10 days of their
first order (or 10 days since their most recent order for existing users
who have gone quiet).

**Mechanic:** Personalised push notification + email showing:
- The 2–3 items from their last basket most likely to need replenishment
  (prioritised by their department's reorder rate)
- A soft urgency message ("Your [dairy/produce] staples might be running low")

**Hypothesis:** Personalised restock reminders before the 21-day gap
will recover 8–12% of at-risk users who would otherwise churn.

**Success metric:** 30-day repeat order rate (treatment vs. control)  
**Guardrail:** Email unsubscribe rate (cap at +2pp over baseline)  
**Experiment:** 50/50 split, 4-week run, minimum 10K users per arm

---

### Intervention 2 — Anchor Category First-Order Prompt

**Problem it solves:** Users who try a platform for a one-off purchase
(personal care, household) don't return because they haven't discovered
the anchor categories that drive habitual ordering.

**Trigger:** User's first order contains zero items from Dairy, Produce,
or Beverages (the three highest reorder-rate departments).

**Mechanic:** Post-checkout prompt: "Most of our regulars also grab [X]
from [department] — add to your next basket?" — with 3 curated items,
framed as a convenience suggestion rather than upsell.

**Hypothesis:** Exposing first-time users to anchor categories before
their second order increases the probability they return for staples,
lifting Month-1 retention.

**Success metric:** % of targeted users who place a second order
containing at least one anchor category item  
**Guardrail:** First-order cart abandonment rate must not increase  
**Experiment:** Triggered only on first-order confirmation screen,
50/50 split, 3-week run

---

### Intervention 3 — Loyalty Milestone Unlocks

**Problem it solves:** The orders 4–6 drop-off zone, where users have
ordered a handful of times but haven't yet formed a true grocery habit.
There is no visible progress or reward signal keeping them engaged.

**Trigger:** User approaching order 3, 6, and 10 milestones.

**Mechanic:** In-app progress bar ("You're 1 order away from [reward]")
visible on the home screen and in the post-order confirmation. Rewards
unlocked at milestones:
- Order 3: Priority delivery slot for 2 weeks
- Order 6: Free delivery on next 3 orders
- Order 10: Permanent loyalty tier status with ongoing benefit

**Hypothesis:** Making the loyalty journey tangible and rewarded bridges
the mid-funnel gap, increasing the share of users who reach 11+ orders
beyond the current 47.9%.

**Success metric:** Order-6 to order-10 retention rate lift  
**Guardrail:** Reward cost per retained user must remain below LTV
threshold (requires finance input on LTV by segment)  
**Experiment:** New user cohort only (avoid retroactive fairness issues),
50/50 split, 8-week run to capture full milestone journey

---

## What I Would Measure if This Were Live

If I had access to live product data rather than a public dataset, the
three additional signals I'd build into the retention model would be:

1. **Session-to-order conversion rate** — do users browse but not buy?
   That's a different problem from churn entirely.
2. **Support ticket themes** before churn — quality complaints, delivery
   issues, or pricing concerns each point to different fixes.
3. **Day/time of notification delivery** — the data shows peak ordering
   at 10 AM, suggesting reactivation nudges sent at 9 AM Sunday (the
   highest-volume ordering window) may outperform other send times.
