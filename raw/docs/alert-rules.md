# Alert Rules — Partial Documentation

> Note: This document is incomplete. Full rule logic lives in the codebase. Contact David for details.

## Rule Categories

### Structuring (Smurfing)
Transactions just below reporting thresholds (e.g., multiple $9,900 deposits).
Threshold: configurable, default $10,000 USD.

### Layering
Rapid movement of funds through multiple accounts to obscure origin.
Currently detected via fan-out/fan-in graph patterns.

### Round-Trip
Funds leaving and returning to same entity via intermediaries.
Detection window: 30 days.

### High-Risk Jurisdiction
Transactions involving accounts linked to FATF high-risk countries.
List updated quarterly by compliance team.

## Scoring
Alerts are scored LOW / MEDIUM / HIGH based on rule weight.
Weights are hardcoded — see conf.json in the codebase.

## What's Not Documented
- Exact graph traversal depth for layering detection
- Composite rule logic (when multiple rules fire simultaneously)
- Suppression rules (why some alerts are auto-closed)
