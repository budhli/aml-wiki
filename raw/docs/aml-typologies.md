# AML Typologies — Detected Pattern Types
*Extracted from IBM/AMLSim transaction_graph_generator.py and alertPatterns.csv*

The system defines 8 AML transaction typologies. Each maps to a graph pattern in the transaction network.

## 1. Fan-Out (ID: 1)
One source account sends funds to many recipient accounts in rapid succession.
**What it detects:** Money being distributed to multiple mules or shell accounts to avoid detection.
**Config:** Minimum 2, max 4–5 intermediate accounts. Amount range: $100–$200 per transaction.

## 2. Fan-In (ID: 2)
Multiple source accounts converge funds into a single destination account.
**What it detects:** Aggregation of illicit funds from many sources into one account for withdrawal.
**Config:** Minimum 2, max 4–5 source accounts. Amount range: $100–$200.

## 3. Cycle (ID: 3)
Funds travel in a circular path and return to the originating account.
**What it detects:** Round-trip layering — funds moved through intermediaries to obscure origin and return.
**Config:** 2–6 accounts in the cycle. Detection window: 30 days.

## 4. Bipartite (ID: 4)
Two distinct groups of accounts transact heavily between themselves but rarely outside the group.
**What it detects:** Isolated financial networks operating as laundering cells.

## 5. Stack (ID: 5)
Funds pass through a linear chain of accounts one at a time (A → B → C → D).
**What it detects:** Simple layering through a chain of intermediary accounts.

## 6. Random (ID: 6)
Transactions with no obvious pattern — used to model noise and test false positive rates.

## 7. Scatter-Gather (ID: 7)
Funds scattered to many accounts, then re-aggregated into a single destination.
**What it detects:** Two-stage laundering — disperse then collect.
**Config:** 5–10 intermediate accounts. Amount range: $2,700–$3,000.

## 8. Gather-Scatter (ID: 8)
Funds aggregated from many sources, then dispersed to many destinations.
**What it detects:** Hub-and-spoke laundering networks.
**Config:** 7–11 accounts involved.

## Undocumented Constraints (from architecture meeting, May 2024)
- Transactions below $500 skip graph traversal entirely (performance optimization, added 2021)
- Pattern definitions are shared between the simulator and the production detector via schema.json
- Composite pattern scoring is additive with a cap at HIGH — weights not tuned since 2020
- Round-trip/cycle rule generates ~40% false positives from intra-company treasury movements
