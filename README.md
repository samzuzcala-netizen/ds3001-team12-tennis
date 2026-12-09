# Does first-serve direction help predict who wins the point?

DS 3001 Foundations of Machine Learning, Fall 2026

Team 12 — Sam Edwards, Kamal Sangameswaran, and Jiaxian Wang

[Team repository](https://github.com/samzuzcala-netizen/ds3001-team12-tennis)

We compared forecasts for the same points before and after adding first-serve direction to a model of the score, service side and players. On 86,116 held-out points from 2023–2024, direction reduced the Brier score from 0.19396 to 0.19300. At a 50% cutoff it changed the predicted winner on 63 points.

## Project files

- [Final report](final_report.docx) uses the course Word template.
- [Analysis notebook](notebook.ipynb) covers data cleaning, exploration, model tuning, held-out evaluation and the paired match bootstrap. Its saved outputs include the report figures and scores.
- [Data access and attribution](data/README.md) identifies the source files, snapshot and license.

## Reproduce the results

1. Clone or download this repository and open its root directory.
2. In a Python 3.13 environment, run `python -m pip install -r requirements.txt`. Open `notebook.ipynb` in Jupyter or VS Code and select that environment as the kernel.
3. Restart the kernel and run all cells in order. The notebook reads each CSV with pandas. It looks in `data/raw/`, `data/`, and the current directory, in that order. For any file missing locally, it reads the pinned GitHub URL. Reading all three files online transfers about 94 MB per run.
4. The results and interval appear in the notebook. It also writes the two report figures to `figures/`. Model fitting and the bootstrap use fixed random seeds.

The constant benchmark and both fitted models use the 2015–2021 training period. Only 2022 sets the shared penalty strength. Whole matches from 2023–2024 supply the final evaluation. The analysis concerns observed legal first serves in volunteer-charted men's singles hard-court matches.
