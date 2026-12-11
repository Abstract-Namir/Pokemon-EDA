# Pokémon EDA

Exploratory data analysis of the 150 Gen 1 Pokémon (#1-150), done in JupyterLab with pandas, seaborn and matplotlib.

&nbsp;

---

## Dataset

**File:** `output_pokedex.csv` (150 rows, 14 columns)

| Columns | Source |
|---|---|
| `No`, `Name`, `Type1`, `Type2`, `Height`, `Weight`, `Legendary` | Original data |
| `HP`, `Attack`, `Defense`, `SpAtk`, `SpDef`, `Speed`, `Total` | Base stats merged in from [PokeAPI](https://github.com/PokeAPI/pokeapi) |

> The stats are modern values, so they differ from the original 1996 games.

---

## What I did

1. **Inspected** the data: shape, types and summary statistics
2. **Cleaned** it: checked for missing values and duplicates
3. **Counted** types and plotted the distribution of `Total`
4. **Ranked** Pokémon and compared types and legendaries with `groupby`
5. **Explored relationships** with a boxplot, correlation heatmap and scatter plot

---

## Key findings

| # | Finding |
|---|---|
| 1 | The only nulls are in `Type2` (83, single-type Pokémon). There are no duplicates. |
| 2 | Legendaries average **605** `Total` vs about **401** for the rest, but there are only 4 of them. |
| 3 | **Mewtwo** is the strongest (680 `Total`) and **Electrode** is the fastest (150 `Speed`). |
| 4 | `Height` and `Weight` are the most strongly correlated pair (0.57). `Attack` and `Speed` are only weakly correlated (0.20). |
| 5 | Ice has the highest average `Total`, but only 2 Pokémon have that type, so sample size matters. |

---

## Project files

```
pokemon-eda/
├── pokemon_eda.ipynb      # the analysis
├── output_pokedex.csv     # the dataset
└── README.md
```

---

## How to run

```bash
pip install pandas seaborn matplotlib jupyter
jupyter lab
```

1. Open `pokemon_eda.ipynb`
2. Choose **Kernel → Restart Kernel and Run All Cells**

Keep `output_pokedex.csv` in the same folder as the notebook.

---

## Next step

Use the stats to predict `Legendary` with scikit-learn.
