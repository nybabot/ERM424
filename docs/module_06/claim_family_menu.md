# The claim-family menu (week 6)

A reference sheet for choosing your line claim while you write Thursday's analysis plan. Every loss event happened (a count over time), cost something (a size), occurred at a moment (a time) and was a kind of event (a type); the four families turn those four dimensions into questions. The worked examples use Fox River Health System, the hospital system from the Module 5 worked charter, so the genre is shown without an answer to copy. A good claim names a slice, a measure and a comparison, and a result could prove it wrong.

## 1. Frequency shift: did the rate change?

**Looks like:** a step in monthly counts at a dated change, or a level that differs between groups. Count per month with zero months kept; per unit of exposure when exposure moved.
**Worked example.** *Claim:* medication-error incidents per 10,000 patient days fell at the two largest hospitals after barcode scanning went live in March 2023. *Falsifier:* the interval for the after-minus-before difference in monthly rates includes zero or lies above it. *Exhibit:* the monthly rate as bars, 2020 to 2024, with the go-live month marked. *Test:* Welch's t on the monthly rates, with a shuffle of the month labels as its simulation twin.
**Tests that fit:** two-sample t on monthly counts or rates; permutation of months; bootstrap interval.
**Good:** the claim above. **Weak:** "Medication errors went down." (No slice, no measure, no date, nothing that could fail.)

## 2. Severity shift: did sizes change?

**Looks like:** a different median or tail between periods or groups, on closed amounts only (open amounts are estimates). Sizes are skewed: compare logs or medians.
**Worked example.** *Claim:* closed obstetric claims paid more at the two teaching hospitals than at the other three, 2020 to 2024. *Falsifier:* the interval for the ratio of typical paid amounts includes 1. *Exhibit:* paid amounts on a log axis, one strip per hospital group, medians marked. *Test:* Welch's t on log paid amounts, with a shuffle of the hospital labels on the difference in medians as its twin.
**Tests that fit:** t on log sizes; permutation or bootstrap on medians or an upper percentile.
**Good:** the claim above. **Weak:** "The average claim is bigger at the teaching hospitals." (The mean of skewed sizes moves with one large claim.)

## 3. Timing pattern: does when matter?

**Looks like:** seasonality, a day-of-week effect, or a change in how long reporting takes.
**Worked example.** *Claim:* incidents that occur on a weekend take longer to be reported than weekday incidents. *Falsifier:* the interval for the difference in median days to report includes zero. *Exhibit:* the distribution of days to report, weekend against weekday, with medians marked. *Test:* Welch's t on days to report, with a shuffle of the weekend label on the difference in medians as its twin.
**Tests that fit:** compare chosen months against the rest; compare reporting lags between periods or groups.
**Good:** the claim above. **Weak:** "Reporting is slow." (Slow against what?)

## 4. Mix shift: did the kinds of events change?

**Looks like:** one type's share of all events moves between periods or groups; comparable only if the classification did not change in between.
**Worked example.** *Claim:* the share of incidents involving agency (temporary) staff rose in 2024 compared with 2023. *Falsifier:* the interval for the difference in shares includes zero or lies below it. *Exhibit:* the share by quarter with its count beneath. *Test:* the two-proportion z test, with a shuffle of the year label as its twin.
**Tests that fit:** two-proportion z test; permutation of labels; check both cells have at least 10 events of each kind.
**Good:** the claim above. **Weak:** "Agency staff cause more incidents." (A share is not a cause.)

## A thin-cell plan: when the data cannot decide

Wrong-site surgery incidents at Fox River are rare: 6 in the 36 months before a 2023 checklist change, so a 24-month after window would expect about 4. The smallest change a test could reliably detect (5% significance, 80% power) is about 2.8 standard errors of the log rate ratio; that standard error is the square root of 1/6 plus 1/4, about two thirds, so the bound is roughly a factor of six up or down. So the plan's claim is the bound itself. *Claim:* "with these counts, only a change of about six times up or down could be told apart from chance; the plan tests for a change and reports that bound." *Falsifier:* a rate ratio beyond one sixth or six, which would be a change too large to be chance. A plan of this shape, carried out and reported straight, is a complete and correct analysis.
