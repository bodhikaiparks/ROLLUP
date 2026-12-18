# Test summary

Two sets of results are reported here: the deployed public release, and the latest private build. These are recorded engineering test results, not an independent certification.

## Deployed release: nearly 700 tests

Reported for the demo-v1.0.1 release candidate (December 2026), which is the build deployed as the public demo.

| Suite | Result |
|---|---:|
| Database and pipeline (pytest) | 378 passed |
| Unit (Vitest) | 220 passed |
| Integration (Vitest) | 46 passed on each of two databases |
| Browser end-to-end (Playwright) | 45 passed on each of two databases |
| Type check and production build | Clean |

**689 distinct tests; 780 passing executions** counting both research and sanitized-release database runs of the integration and browser suites.

Coverage includes schema validation, lineage, source fingerprints, exact financial arithmetic, rule reproducibility, ownership graph bounds, privacy, database permissions, export consistency, web error handling, accessibility and AI proposal validation.

The final hosted release passed 47 public-output equivalence checks. A privacy crawl found no individual-owner names or IDs in the sampled public pages. Automated checks confirmed that paid AI remained disabled in the public build, including when runtime test settings attempted to enable it.

Live automated browser acceptance passed 23 of 24 checks after the chart-accessibility patch. One iPhone browser-engine thesis-assistant interaction was intermittent (passed three isolated reruns), and real-device/manual accessibility and spreadsheet checks remained open in the final report. No independent security or accessibility certification is claimed.

## Latest private build: 865 passing tests

Run offline in December 2026 on the private AI branch, which is not deployed. It adds stricter AI draft validation and the redesigned ownership-network diagram to the release above.

| Suite | Result |
|---|---:|
| Database and pipeline (pytest) | 378 passed |
| Unit (Vitest) | 389 passed |
| Integration (Vitest) | 46 passed on each of two databases |
| Browser end-to-end (Playwright) | 52 passed on each of two databases |
| Type check and production build | Clean |

**865 distinct tests, all passing; 963 passing executions** counting both database runs of the integration and browser suites. No paid AI calls were made by any automated test.

What the additional tests cover:
- **AI draft validation.** Stated output limits for comparisons and briefs, rejection of unsupported evaluative judgments ("A is the stronger agency"), and replays of recorded live model output, run offline.
- **Ownership-network layout.** Geometry checks on synthetic graphs (a lone node, a star, a dense network and 60 seeded random networks) confirm that no nodes or labels overlap and no relationship line passes through a node, at five layout widths and three expansion states. Browser tests on three real networks at desktop (1440 px) and phone (390 px) widths check fit, centring, on-demand expansion, keyboard operation and that the table still lists every relationship.

Private AI testing and filming used a limited number of live model calls; that experimental path is not the released public build.
