# AMLSim Architecture

## What This Is

AMLSim is a multi-agent simulator for generating synthetic anti-money laundering (AML) transaction data. It runs in two stages: a Python graph generator that builds the transaction network structure, then a Java simulator (using [MASON](https://cs.gmu.edu/~eclab/projects/mason/)) that replays transactions step-by-step through that graph. Output is labeled CSV data usable for ML research.

## Two-Stage Pipeline Architecture

```mermaid
flowchart TD
    A[paramFiles/ - accounts, degree, alertPatterns, transactionType] --> B
    C[conf.json] --> B
    B[transaction_graph_generator.py - Python, networkx] --> D
    D[tmp/ - intermediate CSVs] --> E
    E[AMLSim.java - Java, MASON SimState] --> F
    F[outputs/tx_log.csv - raw simulator log] --> G
    G[convert_logs.py - Python] --> H
    H[outputs/ - accounts.csv, transactions.csv, alert_transactions.csv]

    style B fill:#1e3a5f,stroke:#3b82f6,color:#e2e8f0
    style E fill:#1e3a5f,stroke:#3b82f6,color:#e2e8f0
    style G fill:#1e3a5f,stroke:#3b82f6,color:#e2e8f0
    style H fill:#0f3d2e,stroke:#00e5a0,color:#e2e8f0
```

```
paramFiles/          conf.json
    ↓                   ↓
transaction_graph_generator.py   (Python, networkx)
    ↓
tmp/                             (intermediate CSVs)
    accounts.csv
    transactions.csv
    alert_members.csv
    normal_models.csv
    ↓
AMLSim (Java, MASON SimState)
    ↓
outputs/                         (final labeled CSVs)
    ↓
convert_logs.py                  (Python)
    ↓
outputs/accounts.csv, transactions.csv, alert_transactions.csv, ...
```

**Stage 1 — Python graph generator** (`scripts/transaction_graph_generator.py`):  
Reads `paramFiles/` CSVs (`accounts.csv`, `degree.csv`, `alertPatterns.csv`, `transactionType.csv`, `normalModels.csv`) and builds a directed transaction graph using a configuration model. Writes intermediate CSVs to `tmp/` that the Java simulator reads.

**Stage 2 — Java simulator** (`src/main/java/amlsim/AMLSim.java`):  
Extends MASON's `SimState`. Each `Account` is a `Steppable` scheduled to run every simulation step. On each step, an account's transaction model fires `sendTransactions()`, which calls `AMLSim.handleTransaction()` to update balances and buffer log entries in `TransactionRepository`. Logs flush to `outputs/tx_log.csv` at the end.

**Stage 3 — Log conversion** (`scripts/convert_logs.py`):  
Reads the raw simulator log and reshapes it into the labeled output CSVs (including party, account mapping, and resolved entity files).

## Transaction Models

```mermaid
graph LR
    A[AbstractTransactionModel] --> B[Normal Models]
    A --> C[AML Typology Models]

    B --> B1[single]
    B --> B2[fan_out]
    B --> B3[fan_in]
    B --> B4[mutual]
    B --> B5[forward]
    B --> B6[periodical]

    C --> C1[FanOut - ID 1]
    C --> C2[FanIn - ID 2]
    C --> C3[Cycle - ID 3]
    C --> C4[Bipartite - ID 4]
    C --> C5[Stack - ID 5]
    C --> C6[Random - ID 6]
    C --> C7[ScatterGather - ID 7]
    C --> C8[GatherScatter - ID 8]

    style C fill:#1e3a5f,stroke:#3b82f6,color:#e2e8f0
    style C1 fill:#0f3d2e,stroke:#00e5a0,color:#e2e8f0
    style C2 fill:#0f3d2e,stroke:#00e5a0,color:#e2e8f0
    style C3 fill:#0f3d2e,stroke:#00e5a0,color:#e2e8f0
    style C4 fill:#0f3d2e,stroke:#00e5a0,color:#e2e8f0
    style C5 fill:#0f3d2e,stroke:#00e5a0,color:#e2e8f0
    style C6 fill:#0f3d2e,stroke:#00e5a0,color:#e2e8f0
    style C7 fill:#0f3d2e,stroke:#00e5a0,color:#e2e8f0
    style C8 fill:#0f3d2e,stroke:#00e5a0,color:#e2e8f0
```

There are two parallel model hierarchies, both extending `AbstractTransactionModel`:

**Normal models** (`src/main/java/amlsim/model/normal/`): assigned to `AccountGroup` objects. Types: `single`, `fan_out`, `fan_in`, `mutual`, `forward`, `periodical`. Controlled by `normalModels.csv` and the `model` field in `accounts.csv`.

**AML typology models** (`src/main/java/amlsim/model/aml/`): assigned to `Alert` objects (suspicious transaction groups). Created via `AMLTypology.createTypology(modelID, ...)`. Types (by integer ID): FanOut=1, FanIn=2, Cycle=3, Bipartite=4, Stack=5, Random=6, ScatterGather=7, GatherScatter=8. Scheduling modes: FixedInterval=0, RandomInterval=1, Unordered=2, Simultaneous=3.

`SARAccount` extends `Account` and is used for accounts flagged as suspicious (SAR = Suspicious Activity Report).

## Configuration

All paths and simulation parameters are controlled by `conf.json` (see `paramFiles/conf_sample.json` for an annotated reference). Key sections:

- `general`: `random_seed`, `simulation_name`, `total_steps`, `base_date`
- `input.directory`: selects which `paramFiles/<size>/` folder to use (e.g., `paramFiles/1K`, `paramFiles/100K`)
- `simulator`: `transaction_interval`, `sar_interval`, `numBranches`, `compute_diameter`
- `output.directory`: where final CSVs are written

Pre-configured parameter sets are in `paramFiles/` subdirectories: `100`, `1K`, `10K`, `100K`, `1M`, `10M`, `composite`, `small8/16/32`.
