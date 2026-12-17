# Does the toss decision matter in the IPL?

When a captain wins the toss in an IPL match, does choosing to **bat** instead of **field** change their team's chance of winning?

The coin toss is random, but the captain's choice is not. Captains decide based on the venue, the conditions and the teams, and those things can also affect who wins. This project uses causal inference to separate the effect of the decision from those other factors.

**Status:** in progress. The data is cleaned and the covariates are being built. There are no results yet.

## The question in detail

| | |
|---|---|
| Unit | The toss-winning team in a match |
| Treatment | Chose to bat (1) or field (0) |
| Outcome | The toss winner won the match (1) or not (0) |
| Estimand | Average treatment effect (ATE) |
| Data | 1,243 IPL matches, April 2008 to May 2026. 1,185 are in the main analysis |

- [docs/00_framing.md](docs/00_framing.md): the research question and plan, written before any data was loaded
- [docs/decision_log.md](docs/decision_log.md): every data decision, and why it was made

## How to run it

You need [uv](https://docs.astral.sh/uv/). Run these from the project folder.

1. Install the packages:

   ```bash
   uv sync
   ```

2. Download the data, which is not stored in this repository:

   ```bash
   mkdir -p data/raw
   curl -fL -o data/raw/ipl_json.zip https://cricsheet.org/downloads/ipl_json.zip
   unzip -q data/raw/ipl_json.zip -d data/raw/ipl_json
   ```

3. Run the notebooks in order:

| Notebook | What it does | Output in `data/processed/` |
|---|---|---|
| `01_data.ipynb` | Turns the raw files into one row per match | `matches_raw.csv` |
| `02_eda.ipynb` | Explores the data and finds problems | none |
| `03_clean.ipynb` | Applies the decision log | `matches_clean.csv` |
| `04_features.ipynb` | Builds the treatment, outcome and covariates (in progress) | |

Cricsheet updates its download as new matches are played. With a newer file, the row-count checks in the notebooks will fail and need updating.

## Data credit

Match data comes from [Cricsheet](https://cricsheet.org), available under the [Open Data Commons Attribution License](https://opendatacommons.org/licenses/by/1-0/).
