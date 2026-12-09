# Data access and preparation

Jeff Sackmann and the volunteer contributors to the [Tennis Abstract Match Charting Project](https://github.com/JeffSackmann/tennis_MatchChartingProject) provide the original match metadata and shot-by-shot point files. The team obtained the [pinned snapshot](https://github.com/JeffSackmann/tennis_MatchChartingProject/tree/1813a1309b7ed7ebf1c7e884b32bf675d00e4edf) on October 26, 2026. The source and transformations of its data are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Input files

For an offline run, download the three CSVs below into `data/raw/`. The [notebook](../notebook.ipynb) also accepts files in `data/` or the current directory, including CSVs uploaded to a Colab session. If a file is missing locally, pandas reads its pinned URL directly. The SHA-256 values below identify the original files.

| File | Contents | SHA-256 |
| --- | --- | --- |
| [charting-m-matches.csv](https://raw.githubusercontent.com/JeffSackmann/tennis_MatchChartingProject/1813a1309b7ed7ebf1c7e884b32bf675d00e4edf/charting-m-matches.csv) | Dates, surfaces, players and handedness | `d8dce1ad8d12c04efa01da587441b54ece8e8100530660528312244f632efe80` |
| [charting-m-points-2010s.csv](https://raw.githubusercontent.com/JeffSackmann/tennis_MatchChartingProject/1813a1309b7ed7ebf1c7e884b32bf675d00e4edf/charting-m-points-2010s.csv) | Men's point charts for the 2010s | `2719cdc136b64698f24b360cf4f60302e11add24971c2fdd585e1b729178db8c` |
| [charting-m-points-2020s.csv](https://raw.githubusercontent.com/JeffSackmann/tennis_MatchChartingProject/1813a1309b7ed7ebf1c7e884b32bf675d00e4edf/charting-m-points-2020s.csv) | Men's point charts for the 2020s | `2cd43f73e0530a47ea4c02b99dae40177ca6d58a8ccf9189358eb05dffb4be9a` |

The [data dictionary](https://github.com/JeffSackmann/tennis_MatchChartingProject/blob/1813a1309b7ed7ebf1c7e884b32bf675d00e4edf/data_dictionary.txt) describes the columns. The Instructions tab of the [charting workbook](https://github.com/JeffSackmann/tennis_MatchChartingProject/blob/1813a1309b7ed7ebf1c7e884b32bf675d00e4edf/MatchChart%200.3.2.xlsm) explains the shot notation.

## Recreate the analytic sample

Run the notebook from the repository root. It selects 2015–2024 men's singles hard-court records, joins the two point files to unambiguous match metadata, collapses exact duplicates and excludes conflicting point keys. Serve direction comes from the first valid direction code after any lets. The code checks the serve string for a recognizable completion and excludes second-serve points. Server win equals one when the point winner and server identifiers agree.

The notebook reconstructs service side and verifies it against point order. It excludes 66 legal first serves on no-ad deciding points with undetermined side. The resulting 262,693 eligible points come from 2,648 matches. Models use only identities, handedness, score, side and, in the expanded model, serve direction.
