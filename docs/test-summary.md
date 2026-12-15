# Test summary

Reported results for the demo-v1.0.1 release candidate (December 2026). These are recorded engineering test results, not an independent certification.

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

Private AI testing and filming used live model calls; that experimental path is not the released public build.
