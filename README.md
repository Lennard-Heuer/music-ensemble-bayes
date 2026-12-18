# Music perception and self-ratings

I used Bayesian regression to study how well self-rated listening ability predicted Mini-PROMS scores for 1,438 musicians and nonmusicians. I also compared the nine Gold-MSI questions individually and then dropped them one at a time from the joint model.

## Data

Download `analysis.zip` from **Data and analyses scripts** in the [Music Ensemble archive](https://osf.io/y97t3/). Create a `data` folder beside the notebook and copy these four files into it.

| Folder in the extracted archive | Files |
| --- | --- |
| `data/clean/` | `dat-clean-full.csv` |
| `data/raw-after-selection/` | `proms.csv`, `questionnaires.csv` |
| `files/` | `dictionary.xlsx` |

Keep the source files local. The two response files contain identifying metadata.

## Run

```sh
conda env create -f environment.yml
conda activate music-ensemble
jupyter lab Music_Ensemble.ipynb
```

Run the cells in order. The notebook scores the questionnaire, creates five folds and fits the Stan models. It writes new posterior draws to `results/stan_draws.npz`. Sampling estimates can vary slightly across systems.

Data source — [Talamini et al. (2026), Music Ensemble, *Scientific Data*](https://doi.org/10.1038/s41597-026-06654-0).
