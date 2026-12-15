# ROLLUP

**AI-assisted market intelligence for healthcare M&A research.**

What if researching an entire healthcare market started with a single sentence?

ROLLUP combines four public CMS datasets covering **11,522 Medicare home health enrollments**. It brings reported ownership, clinical quality and historical financial information into a unified research workspace.

> **Portfolio showcase** · This repository documents the application. The private source code, raw datasets and operational credentials are not included.

![ROLLUP market overview](screenshots/desktop-2-overview.png)

## Product demonstration

[Watch the narrated ROLLUP demo (MP4, 56 seconds)](demo/ROLLUP-LinkedIn-Narrated.mp4)

The recording shows genuine AI-assisted thesis interpretation and research brief generation in a private environment. The public-demo build disables paid AI. Waiting periods have been shortened; recorded thesis and brief responses took approximately 4 and 26 seconds. The comparison draft failed validation in this take, so the application displayed deterministic comparison notes instead. Examples are public-record research subjects, not vetted acquisition opportunities.

## What it does

- **Thesis builder:** translates an investment thesis into structured, reviewable criteria for geography, historical financials, quality and reported ownership.
- **Market explorer:** shows matches, needs-review cases and exclusions with criterion-level reasons and CSV export.
- **Provider profiles:** examines dated source facts and research claims with reporting scope and evidence.
- **Ownership network:** visualizes reported organizational relationships without inferring control.
- **Comparison and workspace:** compares up to three providers without ranking and saves research notes locally in the browser.

| Market explorer | Thesis builder |
|---|---|
| ![Explorer](screenshots/desktop-4-explorer.png) | ![Thesis builder](screenshots/desktop-3-thesis.png) |

[Provider profile](screenshots/desktop-5-profile.png) · [Ownership network](screenshots/desktop-6-network.png) · [Comparison](screenshots/desktop-8-compare.png) · [Workspace](screenshots/desktop-7-workspace.png)

## Engineering

**Built on real data and validated through nearly 700 automated tests.**

- Deterministic PostgreSQL evaluation separates AI interpretation from screening results.
- Source lineage and versioned rules support reproducibility.
- Exact decimal arithmetic preserves financial threshold decisions.
- Missing information is treated as unknown, not zero.
- Individual-level ownership records are removed from the hosted dataset; only aggregate counts remain.
- A production web application was deployed on Railway with paid AI disabled.

**Stack:** Next.js · React · TypeScript · PostgreSQL · Python · Docker · pytest · Vitest · Playwright

## Technical documentation

- [Architecture](docs/architecture.md)
- [Data methodology](docs/data-methodology.md)
- [Engineering highlights](docs/technical-highlights.md)
- [Test results](docs/test-summary.md)
- [Known limitations](docs/limitations.md)
- [Security](SECURITY.md)

Screenshots were captured before the final chart-accessibility patch. The local regression results documented here were reported for the subsequent release candidate. The video demonstrates a private AI-enabled build, not the deployed public-demo configuration.

## Data and limitations

Sources: CMS Home Health Agency Enrollments, Home Health Agency All Owners, Home Health Care Provider Data (Care Compare), and Home Health Agency Cost Reports (HCRIS).

ROLLUP is not affiliated with or endorsed by CMS, HHS or Medicare. Historical cost-report information may be unaudited, is scoped to the exact certification number, and is not EBITDA or consolidated financial information. Reported ownership is not proof of control or independence. This is research information only; no investment recommendation, valuation or sale intent is implied.

No open-source license is provided for the application. The repository is a documentation-only portfolio showcase.
