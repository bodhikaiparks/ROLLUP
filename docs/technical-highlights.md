# Engineering highlights

## Historical reporting ambiguity
The cost-report selection policy refuses to silently substitute an older report when the latest report is ambiguous. Financial criteria remain unknown when the data cannot support a result.

## Exact financial thresholds
Financial comparisons use exact decimal values, avoiding boundary errors caused by comparing rounded ratios.

## Data provenance and reproducibility
Raw releases are fingerprinted before ingestion. Derived outputs preserve source lineage and rule versions; snapshot publication and rollback are recorded. The same evaluation contract drives screens and CSV exports.

## AI and human review
A language model proposes supported criteria and labels assumptions before the user approves them. It cannot query the database directly. Research drafts are checked against cited fact bundles; rejected output falls back to deterministic content. Validation reduces risk but is not a guarantee of factual correctness.

## Privacy-preserving public data
Individual-level owner records were eliminated from the hosted release after aggregate counts were computed. Result equivalence was checked between the research database and the sanitized public release.

## Deterministic ownership-network layout
Reported ownership is bipartite (organizational owner to provider PAC), so the diagram uses a pure, deterministic layout: owners in offset rows around the provider PACs, orthogonal routing and one summary label per owner. It opens on immediate relationships and expands on demand. Geometry tests verify that nodes and labels never overlap. This is in the latest private build.

## Performance
An optimization replaced repeated full-universe evaluations on single-provider pages with targeted evaluation while preserving the original screening semantics. The reported local rehearsal served 25 concurrent visitors without unexpected failures at one application and one database vCPU. This is a measured local result, not a production capacity guarantee.
