# Architecture

ROLLUP uses a single Next.js web application, a PostgreSQL database and an offline Python ingestion pipeline.

```mermaid
flowchart TD
    CMS["Four pinned CMS datasets"] --> Ingest["Validate, parse and track lineage"]
    Ingest --> Research["Versioned research snapshot"]
    Research --> Release["Sanitize and verify public equivalence"]
    Release --> DB["Private PostgreSQL service"]
    User["Researcher"] --> UI["Web application"]
    UI --> Screen["Typed screening criteria"]
    Screen --> DB
    DB --> UI
    User --> Assistant["Optional private AI assistant"]
    Assistant --> Review["Review proposed criteria"]
    Review --> Screen
```

The private AI path proposes allowlisted criteria for human review and drafts research content using bounded fact bundles. It does not execute SQL or determine screening outcomes.

The deterministic database evaluator returns results, reasons and source coverage. The explorer, summaries, profiles and exports use the same rules. Historical versions remain available for reproduction.

The deployed public-demo build excludes the paid AI client and uses a minimized database, read-only application access and encrypted connections. Public AI is disabled. Private research records and operational configuration are not part of this repository.
