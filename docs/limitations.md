# Limitations

## What ROLLUP does not do
- It does not identify, rank or qualify acquisition opportunities. Results are candidates for the user's own research.
- It does not estimate valuation, EBITDA, revenue forecasts, payer mix, census, growth, distress or seller intent. Requests for these are flagged as unsupported.
- It does not establish enterprise ownership or independence. A PAC ID groups enrollments, and a shared owner is not proof of common control.
- It does not publish individual owners' names or individual-level ownership records.

## Data
- **One frozen snapshot.** Enrollment and ownership data are as of the CMS release dates; cost reports are historical (fiscal years ending 2023–2025).
- **Financial data** is cost-report information for one certification number. It may be unaudited and is not consolidated. Whether a branch reports separately is not resolved.
- **External research** covers a small sample of agencies. Classifications were reviewed, but the underlying claims were not independently verified.

## Text assistant
In the public build, the optional text assistant is a limited, rule-based matcher, not live AI. The video shows genuine live AI in a private environment; its validation can reject malformed or unsupported output and is not infallible. On a 32-case holdout set, written and committed before its single run, it scored 20/32. That is a result on hand-written cases, not a measure of general accuracy. Every interpretation is shown to the user and must be approved before it runs. The manual criteria builder is the primary path.

The checks on drafted briefs and comparisons are pattern- and citation-based, not comprehensive semantic validation. For example, they cannot tell "none reported" from "none exists", so a statement that turns missing data into a negative finding can still pass. In the filmed comparison, one displayed statement said PAC-level signals "show no" shared equity owner where the source says "none reported".

## Ownership diagram
- The redesigned diagram shown in the network screenshot and video is in the latest private build, not yet in the deployed demo.
- When every connection is shown, relationship lines to different provider PACs share a horizontal channel; the exact owner-to-PAC pairs are clear on hover and in the relationship table.
- Fully expanded large networks render small on a phone; the zoom buttons and the table remain available.

## Security and operations
- The system has not had an independent penetration test or an independent accessibility audit. The checks described here are engineering checks. Real-device and manual accessibility acceptance remained open in the final report.
- Per-visitor rate limits are kept in one process, so the deployment runs exactly one replica.
- There are no user accounts. Saved candidates and notes live in the browser and are not synchronized.
- **Capacity.** With one vCPU each for the application and the database, 25 concurrent visitors were served with no failures, and 50 with a 0.04% failure rate. Requests may be rate-limited or rejected under overload.
- Performance figures come from a local rehearsal on one machine with platform-equivalent CPU and memory limits. They are not a production capacity guarantee.
