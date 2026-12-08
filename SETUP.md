# The Second Burst: WR Explosiveness and NFL Performance

2027 NFL Big Data Bowl project. Do wide receivers' Combine movement characteristics predict how explosively they come out of cuts in NFL games?

## Repository layout

```
data/                 raw CSVs + generated clean files (NOT in GitHub)
  clean/              created by notebook 02
notebooks/
  01_data_exploration.ipynb   exploration and the reasoning behind every cleaning decision
  02_build_wr_dataset.ipynb   the cleaning pipeline: raw CSVs -> data/clean/
outputs/              figures and tables
requirements.txt      exact package versions
```

## Setup (UNC Charlotte server)

1. **Clone the repo** into your home folder and move into it:
   ```bash
   git clone <repo-url>
   cd <repo-folder>
   ```
2. **Copy the 9 raw CSVs** into the repo's `data/` folder:
   ```bash
   mkdir -p data
   cp /projects/class/spoa4001_u01/BigDataBowl2027/*.csv data/
   ```
3. **Create the Python 3.12 environment** and install the packages:
   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate
   pip install --upgrade pip
   pip install -r requirements.txt
   ```
4. Open the repo folder in VS Code, open `notebooks/02_build_wr_dataset.ipynb`, select the `.venv` kernel (Python 3.12), and click **Run All**. It takes a few minutes and writes the clean files to `data/clean/`.

Everyone who runs notebook 02 on the same raw files gets the identical dataset.

**Memory note:** the server limits each user to 4 GB. Notebook 02 is built to stay under that. Avoid loading all the raw tracking CSVs at once in your own notebooks; use the clean Parquet files instead.

## Clean files

See the data dictionary at the bottom of notebook 02. Summary:

| File | One row = |
|---|---|
| `wr_players.csv` | one WR (106) |
| `wr_combine_results.csv` | one WR's traditional Combine results |
| `wr_combine_tracking.parquet` | one 0.1 s frame of a Combine drill |
| `wr_plays.csv` | one WR on one regular-season pass play |
| `wr_tracking_{2023,2024,2025}.parquet` | one 0.1 s frame of one WR on one play |
| `wr_career.csv` | one WR's career outcomes |

Load Parquet files with `pd.read_parquet(path)`.

## Key findings so far (details in notebook 01)

- 106 WRs (76 drafted, 30 undrafted); 82 have regular-season NFL plays.
- Short-burst acceleration from a single Combine rep is **not reliable** (r ≈ 0 between a player's own two 40s); Combine top speed is (r = 0.89).
- NFL tracking includes only the rookies in the dataset (no defenders, no ball).
- Second Burst routes in the NFL data: IN and OUT.
