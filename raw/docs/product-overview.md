# AML Transaction Monitoring System — Product Overview

## Purpose
The system monitors financial transactions to detect potential money laundering activity. It generates alerts for compliance investigators to review.

## High-Level Capabilities
- Transaction ingestion from core banking feeds
- Rule-based pattern detection
- Alert generation and case routing
- Regulatory reporting (SAR/STR)

## Alert Types
Alerts are generated when transactions match known AML typologies. The system currently supports detection of several pattern types including structuring and layering. See architecture team for full list.

## Data Inputs
- Real-time transaction feed (core banking)
- Customer KYC data
- Account relationship data

## Known Limitations
- Rules are reviewed annually
- No ML-based scoring currently in place
- High false positive rate (~65%) — under review

## Contacts
- Architecture: Contact David (david@bank.internal)
- Compliance ops: Sarah's team handles alert triage
