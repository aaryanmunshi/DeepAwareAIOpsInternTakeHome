# DeepAware AI (YC S25): Aaryan Munshi - Operations Intern Take-Home
# DeepAware AI (YC S25) — Operations Intern Take-Home

**Aaryan Munshi**

Take-home project for the Operations & Supply Chain Intern role at DeepAware AI — vendor sourcing, inventory system design, fulfillment SOP, unit economics, and crisis prioritization.

---

## 1. Supply chain: vendor sourcing & evaluation

The main idea is not to just compare the price of overseas and local suppliers. It is rather to look at the **total cost of ownership**. A cheap overseas motor isn't actually cheap once you add freight duties and the cost of holding 6–8 weeks of extra inventory.

Vendors should be scored on 5 criteria:

- Unit cost
- Lead time
- Quality and defect rate
- MOQ (minimum order quantity)
- Overall reliability

An overseas vendor may seem cheaper, but a 4–8 week lead time and harder quality control can make it the wrong decision for a specific part. A domestic vendor may seem pricier by 20–40%, but instead of 4–8 weeks, there's a 1–2 week lead time — easier to audit and lower risk across the board. We should only go overseas if the cost savings are big enough — greater than 15–20% — to justify the extra risk and inventory buffer that comes with it.

We should also segment parts by importance. Critical parts should have backup options and go to the more expensive, domestic supplier to be safe. Low-risk commodity parts like screws and cables should just go with the cheapest price, most likely overseas, on a scheduled recurring delivery since they're used across every unit shipped.

**Risk reduction tactics:**

- Dual-source anything critical — qualify a second vendor even if you don't order from them yet.
- Stagger purchase orders so delays don't all hit at once.
- Run quarterly vendor scorecards (on-time %, defect rate) to catch problems early.
- Add SLA penalty clauses once you have enough order volume to negotiate them.

---

## 2. Inventory management: tracking system design

Four stages should be tracked: **incoming components → work in progress → finished goods → shipped.**

I'd use Google Sheets to start, then upgrade to a lightweight ERP like Katana or Fishbowl once volume/headcount grows. Longer-term, I'd add Kanban boards via a tool like Jira to assign ownership per task.

**What to log at each stage:**

- **Incoming:** PO number, vendor, expected vs. actual date, quantity, pass/fail QC result
- **Work in progress:** serial number, current build stage, dwell time at current stage
- **Finished goods:** serial number, QA result, storage location
- **Shipped:** order number, tracking number, delivery confirmation, expected vs. actual delivery date

**Tables:** Part Master, Incoming Log, WIP Tracker, Finished Goods, Shipped Log

**Reorder point formula:** `(average weekly usage × lead time in weeks) + safety stock`. Once a part's quantity hits that number, reorder.

Safety stock should scale with **reliability** of the supplier, not just lead time length — an unreliable short-lead-time vendor still needs a buffer.

To keep the system accurate without slowing the team down: one single source of truth, weekly counts on expensive/critical parts only, and barcode tracking limited to where it actually matters.

**Workflow diagram and Example Kanban board** (team names change depending on who's actually on the team):


**

https://docs.google.com/document/d/1SqQPRlaTYJvC3ShxFqZ9ht060UP3MaHafkfO2YXNw3E/edit?usp=sharing


---

## 3. Internal workflow: order-to-fulfillment SOP

**Flow:** Payment confirmed (Sales) → Parts kitting (Ops) → Assembly (Robotics) → QA/testing (independent QA) → Packaging (Ops) → Shipping (Ops/Logistics) → Post-delivery support (Customer success)

https://docs.google.com/document/d/1mm_Kn3Ek_P1ItrBvEByhtKse791lu2dqR-R4DQ58q0s/edit?usp=sharing

**Where small startups typically break:**

- No written build instructions — knowledge lives in one person's head instead of a shared, organized system.
- The same person assembling also does QA — self-checked QA misses more defects.
- No hard stop before shipping under deadline pressure — units go out "to test later," which causes defects downstream.
- Nobody owns the customer after the sale closes, turning a relationship into a one-time transaction.

**Checkpoints to add:**

- Verify parts match the Bill of Materials before assembly starts (BOM includes part name, quantity needed, part number/spec, and often vendor + cost per part) — prevents assembly from stalling mid-build.
- Mandatory QA sign-off before packaging — a hard gate, not optional.
- 48-hour post-delivery check-in call or email to catch shipping damage or setup issues early, and to build the customer relationship before the next shipment goes out.

---

## 4. Cost & margin model: robotic arm at $3,500

**Assumptions (per unit):**

| Line item | Cost | Notes |
|---|---|---|
| Components / BOM | $1,400 | Motors, controllers, machined parts, cables, fasteners |
| Assembly labor | $250 | ~2.5 hrs at $35/hr loaded rate |
| QA / testing labor | $75 | ~30 min functional test + calibration |
| Packaging & shipping | $180 | Custom foam crate + domestic freight |
| Payment processing | $102 | 2.9% + $0.30 standard card fee |
| Support / warranty reserve | $100 | Returns, replacement parts, RMAs |
| **Total cost** | **$2,107** | |

**Gross profit:** $1,393 → **40% gross margin** (of the $3,500 sale price)

Worth noting: 40% is gross margin, not net profitability — it doesn't yet account for overhead like rent, salaries outside direct labor, or R&D, so actual profitability per unit will be meaningfully lower until volume grows.

**Which cost line to attack first:** Components — at **~66% of total cost** (and 40% of the sale price), even a 10% cut (via bulk pricing) saves $140/unit, more than double the equivalent cut on any other line. Assembly labor is next, but the better lever there is speeding up the process, not cutting wages.

**Volume thresholds:**

- **Bulk pricing:** Vendors typically offer 8–12% discounts once you're ordering enough parts for 25–50 units/month. Below that, focus on winning more customers before trying to negotiate.
- **Dedicated assembly tech:** Worth hiring once volume fills a 40-hour week — at 2.5–4 hrs/build, that's 12–15 units/month. Below that, a contractor or founder-led assembly is cheaper than a full-time hire.

---

## 5. Open-ended: crisis prioritization

**First: Enterprise client call.** This is a live customer relationship with real revenue and reputational risk — the longer the defect goes unaddressed, the more damage it does. I'd go in with root-cause questions ready and a concrete remediation offer on the table (expedited replacements, an onsite fix, or partial credit), so the client leaves with a next step, not just an apology.

**Parallel/same day: Customer communication on the delay.** I'd first contact the supplier to understand the cause and get a realistic new ETA, then send a proactive update to the 8 affected customers — honest about the delay, framed around delivering a more reliable product, with priority placement in the next batch offered. Clear communication protects trust far better than customers finding out after the fact.

**Delegate: Supplier escalation.** While I'm on the client call, an ops teammate works the supplier side in parallel — pushing for partial early shipment, expedited freight, and checking a backup vendor for the same motor spec if needed.

**Defer: Month-end financial records.** Not due for 4 days, so this is safe to delay. I'd block time tomorrow, or delegate data entry (possibly with AI tools) while keeping final review on myself.

**Communication plan:**

- **Enterprise client:** same-day call + written follow-up confirming next steps
- **8 affected customers:** proactive same-day email with new ETA and reorder-priority option
- **Supplier:** same-day escalation call pushing for partial mitigation
- **Leadership:** short end-of-day summary of what happened, what was done, what's still open

**Why this order:** Customer-facing problems directly impact revenue and reputation, so they come first. The supplier delay is already in motion regardless of when I attend to it, so the highest-value move — clear communication — can happen in parallel with the live client issue. Financial records have real breathing room (4 days), making them the one thing safe to delay and delegate.

---

## Prioritization note

I focused most of my time on Tasks 5, 3, and 2 — crisis response, the fulfillment SOP, and inventory tracking. These are the areas where operational discipline gets tested first at a small company, and getting them right early prevents breakdowns that are much harder to fix once volume grows. This keeps the company organized throughout the growth journey.

Tasks 1 and 4 mattered too, since vendor strategy and unit economics become the foundation other teams build on as headcount and order volume increase, even if they're less of a daily fire right now.

With more time, I'd turn Task 2 into an actual working spreadsheet template instead of a description, and expand Task 4 into a fuller model that includes overhead and burn rate alongside gross margin.
