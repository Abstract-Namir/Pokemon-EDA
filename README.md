Pokémon EDA

Exploratory data analysis of the 150 Gen 1 Pokémon (#1-150), done in JupyterLab with pandas, seaborn and matplotlib.

Dataset
output_pokedex.csv: 150 rows, 14 columns
No, Name, Type1, Type2, Height, Weight, Legendary: original data
HP, Attack, Defense, SpAtk, SpDef, Speed, Total: base stats merged in from the PokeAPI dataset (modern values, not the original 1996 games)
What I did
Inspected the data (shape, types, summary statistics)
Checked for missing values and duplicates
Counted types and plotted the distribution of Total
Ranked Pokémon and compared types and legendary vs non-legendary with groupby
Explored relationships with a boxplot, correlation heatmap and scatter plot
Key findings
The only nulls are in Type2 (83, single-type Pokémon); there are no duplicates.
Legendaries average 605 Total vs about 401 for the rest, but there are only 4 of them.
Mewtwo is the strongest Pokémon (680 Total) and Electrode is the fastest (150 Speed).
Height and Weight are the most strongly correlated pair of stats (0.57); Attack and Speed are only weakly correlated (0.20).
Ice has the highest average Total, but only 2 Pokémon have that primary type, so sample size matters.
Run it
bash
pip install pandas seaborn matplotlib jupyter
jupyter lab

Open pokemon_eda.ipynb and choose Kernel → Restart & Run All. Keep output_pokedex.csv in the same folder.

Next step

Use the stats to predict Legendary with scikit-learn.
