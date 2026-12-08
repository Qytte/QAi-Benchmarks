# QAi benchmarks

QAi is Qytte's batch optimiser for AI data. It is not a new codec: for every file it runs the existing
products - **QSwift Turbo**, **QStream with a trained profile** (Zstandard and QSwift), **QNum** and
**QNum + QStream** - keeps the smallest stream that restores byte-for-byte, and counts each shared
profile once per batch. Every candidate is restored byte-for-byte, and QAi tries every combination of
the shared profiles, keeping the combination with the smallest complete batch (profiles included), so a
profile that does not pay for itself is dropped. The original run is kept as `json/qai-results-v1.json`.

## Data
Seven supplied AI datasets (~500 files each, 5 sub-folders per dataset):
User Conversations, Prompts & Responses, API Logs, Preferences & Settings, Tool Calls & Results,
Conversation Metadata, Usage & Billing.

Per sub-folder: 6 training files from the first half, 6 test files spread over the second half
(disjoint). 210 test files, 143.85 MB in total. Every QAi winner was decompressed and compared exactly.

## Headline (net batch bytes, profiles included)
| Tier | Original | Zstandard | Brotli 11 | QAi | vs original | vs Zstandard | vs Brotli 11 |
|---|---|---|---|---|---|---|---|
| Fast (level 3) | 143,851,534 | 16,348,817 | - | 11,899,597 | 91.73% | 27.21% | - |
| Dense (level 19, default) | 143,851,534 | 10,998,816 | 10,502,225 | 8,048,101 | 94.41% | 26.83% | 23.37% |

Per dataset (QAi vs Zstandard at the same level, Fast / Dense):
User Conversations 1.65% / 4.75% · Prompts & Responses 2.06% / 3.09% · API Logs 15.22% / 13.33% ·
Preferences & Settings 35.10% / 34.72% · Tool Calls & Results 14.86% / 14.07% ·
Conversation Metadata 22.09% / 19.09% · Usage & Billing 63.91% / 60.06%.

## Optimisation release
The rerun restores every candidate, not just the provisional smallest file. QAi evaluates all eight
subsets of the three pooled profiles and selects the smallest complete batch. Compared with the frozen
original release, this saves **13,293 bytes (0.165%) at Dense/19** and **24,234 bytes (0.203%) at Fast/3**.
Candidate sizes and baselines are unchanged: these gains come from avoiding unnecessary shared profiles,
not a new codec or newly trained per-schema profiles. Dense beats the measured external baselines in all
seven categories.

Tiers are compared like for like. Fast (level 3) is the low-latency tier and is measured against
Zstandard 3. Brotli 11 is Brotli's slowest archive setting, so it is compared only with Dense (level 19).
Its raw sizes remain in `csv/qai-datasets.csv` for reference.

Which product wins: number-heavy data (billing, metadata, logs) → QNum / QNum + profile;
small JSON records → QStream + profile; long free text → gains are small (QSwift/QNum near Zstandard).

## Files
- `csv/qai-datasets.csv` - one row per dataset and tier: original, gzip 9, Zstandard 3/19, Brotli 11, each product's net bytes, QAi net bytes, reductions and method wins.
- `csv/qai-folders.csv` - the same per sub-folder (35 folders × 2 tiers).
- `csv/qai-files.csv` - every test file, every candidate's bytes, final batch-selected method, decode time where measured for that method, exact-restore flag. File bytes exclude shared profiles; add the dataset's profile bytes once to reproduce its net total.
- `json/qai-summary.json` - aggregated results and final per-file selections. `json/qai-results.json` - complete rerun measurements; its `levels.qai` entries are provisional per-file winners, not the final batch selections.
- `json/qai-results-v1.json` - original frozen run, preserved unchanged for historical comparison.
- `SHA256SUMS.txt` - checksums for all public release files (excluding the checksum list itself).

## Add your own benchmark
Put your files in folders by type, keep training and test files separate, compress each test file with your
current compressor and record original and compressed bytes in the same columns as `csv/qai-files.csv`.
To get QAi numbers on your data, request a trial SDK at https://qytte.com/licensing.
