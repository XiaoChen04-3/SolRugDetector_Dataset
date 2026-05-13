# SolanaRugPull_Dataset

Official dataset for the paper: **"From Hype to Collapse: Investigating Rug Pull Scams on Solana"**.

Full paper in [https://arxiv.org/abs/2603.24625](https://arxiv.org/abs/2603.24625)

## 📌 Introduction

We construct the first comprehensive dataset of Solana Rug Pull incidents, comprising a small-scale benchmark of 117 manually verified Rug Pull tokens and a large-scale dataset containing 76,469 fraudulent tokens detected in the wild during the first half of 2025.

## 📂 Dataset Structure

The repository is organized as follows:

- `solana_rugpull_benchmark.csv`: Manually verified ground-truth dataset (117 samples) with rich behavioral features.
- `solana_rugpull_large_dataset.csv`: Large-scale dataset (76,469 samples) detected in H1 2025 for broad analysis.
- `benchmark_detail_data/`: Granular data for the 117 benchmark tokens, including:
  - `info.json`: Basic token metadata.
  - `defi2detect.csv`: DeFi behavioral event sets.
  - `market2detect.csv`: Liquidity pool and market-related data.
  - `signatures.csv`: The latest 1,000 transaction hashes and timestamps.

## 📊 Data Dictionary

### 1. Small-scale Benchmark (`solana_rugpull_benchmark.csv`)
| Column              | Description                                                  |
| :------------------ | :----------------------------------------------------------- |
| `mint_address`      | Unique identifier for the Solana token.                      |
| `report_url`        | Source or audit report link for Solana token.                |
| `rug_pull_label`    | Binary label (True for Rug Pull).                            |
| `rug_pull_type`     | Specific type (e.g., Honeypot, Liquidity Manipulation, Pump-and-dump). |
| `jupiter_verified`  | Whether the token is verified on Jupiter.                    |
| `jup_organic_score` | Organic growth score from Jupiter.                           |
| ...                 | *Refer to the file for full behavioral features.*            |

### 2. Large-scale Dataset (`solana_rugpull_large_dataset.csv`)
| Column                   | Description                                       |
| :----------------------- | :------------------------------------------------ |
| `mint_address`           | Unique identifier for the Solana token.           |
| `Honeypot`               | Fag for Honeypot scam detection.                  |
| `Liquidity Manipulation` | Flag for suspicious liquidity movements.          |
| `Pump-and-dump`          | Flag for price manipulation patterns.             |
| ...                      | *Refer to the file for full behavioral features.* |

## 🛠 Usage

To use the dataset for training or evaluation:
```python
import pandas as pd

# Load benchmark
benchmark_df = pd.read_csv('solana_rugpull_benchmark.csv')

# Load large-scale dataset
large_df = pd.read_csv('solana_rugpull_large_dataset.csv')
