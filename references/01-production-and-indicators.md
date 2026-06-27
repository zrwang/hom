# Production & Indicators (Part I — The Breakfast Factory)

> Load for: broken/slow processes, missed deadlines, bottlenecks, quality problems, "how do I measure this?", building a dashboard, forecasting. (Ch 1–2)

## Production fundamentals (Ch 1)
**The limiting step.** Every process has one step that is longest / most difficult / most sensitive / most expensive. Build the whole flow **backward from the limiting step**, and **offset (stagger)** every other step so all components finish together. In the breakfast: the 3-minute egg is the limiting step (and the customer's most-valued item) — start it first, time toast/coffee to land with it.
> *"We construct our production flow by starting with the longest (or most difficult, or most sensitive, or most expensive) step and work our way back."* (Ch 1, p.27)

- **The limiting step can shift.** Add constraints (one toaster, limited plant-visit slots) and a different step becomes limiting; re-plan around the new one. *College recruiting:* the costly plant visit is the limiting step → phone-screen first to raise offers-per-visit.
- **Minimize consumption of the expensive limiting step** per unit of output.

**Three types of operation:** **process** (transform material — boil the egg), **assembly** (combine into a new entity — egg+toast+coffee = breakfast), **test** (examine characteristics). A failed test → **rework**. Maps to any knowledge work (specs → unit test → integrate → system test; raw data → strategy → program → dry run).

**Value is added stage by stage** (raw egg < boiled < assembled < served). **The cardinal rule:**
> *"Detect and fix any problem in a production process at the lowest-value stage possible."* (Ch 1, p.34)
Reject defects before you invest more value. Prefer **in-process** inspection (cheap, non-destructive) over **functional** tests that destroy product. Size **raw-material inventory** to replacement time; hold slack at the **lowest-value stage** (raw eggs, not finished breakfasts) for maximum flexibility at least cost.

**Watch for the wrong limiting step.** Grove's justice-system example: letting jail-cell availability (not obtaining a conviction) limit the process produces the wrong outcome. Ask: *is the thing constraining us the thing that should be?*

## Managing with indicators (Ch 2)
**The manager's dashboard.** Grove's breakfast-factory morning check = 5 indicators, each tied to a specific operational goal: (1) sales forecast vs. yesterday's actual, (2) raw-material inventory, (3) equipment condition, (4) manpower, (5) quality (complaint log). Check **early** so you fix problems before they materialize. *"A measurement — any measurement — is better than none."*

**Measure output, not activity.** A salesman by orders, not calls. Good indicators are **physical, countable** things (vouchers, sq ft, transactions, hires).

**THE paired-indicator rule.** Indicators steer behavior — *"like riding a bicycle: you will probably steer it where you are looking"* — so **always pair a quantity indicator with a countervailing quality indicator** to stop overreaction:
- inventory level ↔ incidence of shortages
- # vouchers processed ↔ errors found on audit
- sq ft cleaned ↔ a subjective cleanliness rating
- feature/unit completion date ↔ its capability/quality
This keeps you in the "optimum middle ground." **When you give someone a metric, design its counter-metric in the same breath** — or they will game the first one.

**Indicator types to deploy:**
- **Leading indicators** (machine downtime, customer-satisfaction index) — forecast trouble early. Only useful *"if you believe in their validity"* and act on them.
- **Linearity indicator** — cumulative progress vs. the ideal straight line; falling below the line flags an early warning (e.g. college acceptances by month; output bunched in the last week = poor resource use).
- **Trend indicator** — output vs. time and vs. a standard; forces you to extrapolate and ask *why*.
- **Stagger chart** — forecast the next several months, re-forecast monthly, lay each forecast beside the prior ones. The **month-to-month change in outlook** is the most valuable signal, and it makes forecasters accountable.

**The black box + windows.** Model any operation as input + labor → output. **Cut "windows" into the black box** (in-process indicators) to see inside and predict future output before it lands.

## Quality control / inspection (Ch 2)
- Inspect at **incoming**, **in-process**, and **final**; reject at the **lowest accumulated value**.
- Accept/reject of marginal material is an **economic** decision made by a balanced group (QA + manufacturing + design) — **except reliability/safety defects** (the pacemaker component), which must **never** pass.
- **Gate** inspection (hold all, pass/fail) vs. **monitoring** (sample, keep running, stop after N failures). Default to **monitoring** unless failure is catastrophic.
- **Variable inspection** — inspect *more* when quality slips, *less* when stable (the visa-office example: sample, don't 100%-check). Managers apply this by digging **selectively** rather than meddling everywhere.

## Productivity & work simplification
Productivity = output ÷ labor. Raise it by working faster **or** by changing the nature of the work (**leverage**: a compiler vs. ones-and-zeros). **Work simplification:** flow-chart every step, count them, then target a **30–50% cut** in the first pass by asking *why does each step exist?* (~30% achieved at Intel). *"Work smarter, not harder."*

## How to apply
1. **Name the limiting step** of the process in question; is it the *right* constraint? Re-sequence around it.
2. Ask **where the lowest-value detection point is** and whether problems are being caught there or expensively late.
3. Propose a **small dashboard (≤6 indicators)**, each **paired** with a quality counter-metric, reviewed regularly (in staff meetings).
4. For forecasting, propose a **stagger chart** and watch the change-in-outlook.
