# The driver menu (week 7)

A reference sheet for choosing your candidate driver while you write Thursday's brief. A driver is a column with a mechanism: a reason, in business terms, why a change in it would change how large losses are or how often they happen. A brief argues for one candidate and names the strongest reason it might be wrong. The examples use Fox River Health System, the hospital system from the Module 5 worked charter (five acute-care hospitals, incidents from 2020 to 2024, a new incident platform in July 2022, barcode medication scanning live in March 2023, monthly inpatient days by hospital), so the genre is shown without an answer to copy. Each desk member takes one category; three-person desks drop structural, since it enters every model anyway.

## 1. Control and process drivers

**Definition:** columns describing how well the line is run: control scores, staffing, automation.
**Kinds of columns:** ratings of the control environment, staffing against plan, whether a manual step has been automated, the age of the systems the work runs on.
**Fox River candidate:** `nurse_fill_rate`, filled nursing shifts over planned shifts, by unit and month.
**Sharpest concern:** a unit with a run of incidents may lose staff afterward, so a low fill rate can follow incidents rather than cause them.

## 2. Volume and exposure drivers

**Definition:** columns describing how much activity the line handles, and how large the account or case behind an event is.
**Kinds of columns:** activity counts for the month, the number of accounts or patients served, the size of what was at stake when an event began.
**Fox River candidate:** `inpatient_days`, patient days by hospital and month.
**Sharpest concern:** more activity means more chances for an incident, so a raw count rises with volume whatever else is going on; activity belongs in the model as the exposure a rate is measured against, not as a driver to manage.

## 3. Structural descriptors

**Definition:** line, event type, region.
**Kinds of columns:** which part of the organization, what kind of event, where.
**Fox River candidate:** `hospital`, one of the five.
**Sharpest concern:** a hospital label stands in for everything that differs between hospitals (case mix, size, teaching status), so it describes where losses happen without saying why.

## 4. Temporal and regime drivers

**Definition:** the dated flags in the dictionary, and seasonality.
**Kinds of columns:** before and after a recorded change, the month of the year, a known event window.
**Fox River candidate:** `post_scanning`, 1 for incidents from March 2023, when barcode scanning went live.
**Sharpest concern:** the incident platform changed eight months earlier, so a step in recorded incidents could be the new way of recording them rather than the scanning itself.

## A worked brief

**(1) Candidate driver.** `nurse_fill_rate` (control and process).

**(2) Mechanism.** When a unit runs below its planned nursing shifts, each nurse carries more patients, medication rounds are rushed, and checks get skipped. The prediction is about rate, not size: more medication incidents per 1,000 patient days on short-staffed unit-months, with no reason to expect each incident to be more severe.

**(3) Evidence.** *Exhibit:* monthly medication incidents per 1,000 patient days against the fill rate, one point per unit-month, with a fitted line. *Caption:* unit-months below 90% fill show a higher incident rate than those at plan. The pattern holds within each hospital, not only between them.

**(4) Concern.** Reverse causation and a third thing. Units that have had incidents can lose staff to burnout, and winter respiratory surges both strain staffing and raise incident rates. To separate them: use the fill rate from the month before, and hold the month of the year fixed.

**(5) Provisional call.** Actionable: the hospital can fund cover shifts and recruit to plan.

## A weak brief

**(1) Candidate driver.** `garage_occupancy`, the share of parking spaces in use.

**(2) Mechanism.** "Busy garages go with more incidents."

**(3) Evidence.** A scatter with a strong upward slope.

**(4) Concern.** None given.

**(5) Provisional call.** Actionable: build more parking.

Why it is weak: there is no mechanism, only a correlation, and a third thing drives both. More patients and visitors fill the garage and also produce more incidents. Measured against inpatient days, the relationship would likely vanish, and building parking would change nothing. The concern heading is where this brief should have caught itself.
