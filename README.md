# 2.6 Million Pump.fun Token Launches with 28 Features

A historical dataset of Pump.fun token launches on Solana, prepared for research, analysis, and reproducible data exploration.

## Dataset overview

| Property | Value |
|---|---|
| Network | Solana |
| Platform | Pump.fun |
| Records | 2,599,413 |
| Features | 28 |
| Coverage start | October 6, 2026 |
| Coverage end | December 5, 2026 |
| Primary format | JSON Lines (JSONL), Gzip compressed |

The dates describe the coverage of this exported dataset, not the full lifetime of Pump.fun.

## Download the dataset

**Complete historical dataset:**

[Download JSONL.GZ](https://github.com/Erin-Blockchain/2.6-Million-Pump.fun-token-launches-with-28-features/releases/download/v1.0.0/solana_pumpfun_launches_2026-10-06_to_2026-12-05.jsonl.gz)

The compressed JSONL file contains the complete exported dataset. Each line represents one JSON record.

## Repository contents

- `manifest.json` — dataset metadata, record count, coverage period, and file information.
- `dataset_schema.json` — dataset field definitions and schema.
- `docs/methodology.md` — collection and processing methodology.

## Reading the dataset with Python

The file can be processed directly without extracting it first.

```python
import gzip
import json

path = "solana_pumpfun_launches_2026-10-06_to_2026-12-05.jsonl.gz"

with gzip.open(path, "rt", encoding="utf-8") as file:
    for line in file:
        record = json.loads(line)
        print(record)
