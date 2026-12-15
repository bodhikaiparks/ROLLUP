# Data methodology

## Sources
One frozen snapshot built from four public CMS releases. Each file is pinned by URL and SHA-256 before it is read.

| Source | Unit | Used for |
|---|---|---|
| Home Health Agency Enrollments | enrollment (PAC ID, CCN) | universe, geography, ownership type, branch designation |
| Home Health Agency All Owners | owner-role row | reported organizational ownership, CMS ownership flags |
| Home Health Care provider data (Care Compare) | CCN | quality star rating |
| Home Health Agency Cost Reports (HCRIS) | report | historical revenue, expenses, patient-services income, visits |

## Ingestion and lineage
1. **Verify** each file's hash and schema; any mismatch is fatal.
2. **Parse** every row into typed columns. Identifiers stay exact text: CCN suffixes and leading zeros are preserved. Rows that fail validation are quarantined with a reason, never silently dropped.
3. **Derive** versioned signals in exact decimal arithmetic (for example the latest cost report per CCN, eligibility reasons and ownership signals). Each derived row records its snapshot, rules version and the source rows it came from.
4. **Check** row accounting and a fixed set of validation checks, then **publish** explicitly. Publishing records a content fingerprint in an immutable audit table; rollback is supported.

## Rules that matter
- **Latest cost report.** If the most recent report for a CCN is tied or undated, the selection is *ambiguous*, and screening is blocked for that agency. The system never falls back to an older, possibly more favourable report.
- **Reporting scope.** Financials belong to one exact CCN reporting scope. Figures are never summed across agencies, PACs or unverified groupings.
- **Ownership flags.** CMS "private equity" and "chain" flags are shown as reported. A blank is *not reported*, never *no*. A PAC grouping or a shared owner is not proof of common control.
- **External research.** Outside claims are dated, sourced and reviewed. They are kept separate from CMS facts and never override them. Undated claims are not applied as of the snapshot date.

## The public (hosted) database

The deployed demonstration uses a minimized copy of the research database. Raw records and all individual-level ownership rows, identifiers, links and row-level fingerprints are removed. Individual owners appear only as aggregate counts. The final release passed 47 data-equivalence checks against the research environment.

The source datasets remain in the private research environment.
