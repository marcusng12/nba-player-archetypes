# NBA player archetypes

**379 players · 9 statistics · 6 playing roles**  
[Explore the notebook](notebooks/archetypes.ipynb) · [View the 3D projection](visualisations/pca.png)

What distinguishes an offensive creator from a secondary playmaker? I used K-means to group NBA players by how they play, leaving listed position out of the model.

![Standardised statistics for six playing roles](visualisations/roles.svg)

Primary creators stand out for both **assists (+1.38)** and **turnovers (+1.57)**. Secondary playmakers also average more assists than the sample, but their scoring sits much closer to average. Interior specialists show the strongest single contrast, averaging **2.02 standard deviations above the mean in offensive rebounds**.

The chart shows group averages in standard deviations. Higher values mean more of a statistic, including turnovers. 3PAr measures the share of shots taken from three and eFG% accounts for the extra point on made threes.

## Which players best represent each role?

| Role | Players | Closest to the cluster centre |
|---|---:|---|
| Primary offensive creators | 53 | LeBron James |
| Secondary playmakers | 87 | Quenton Jackson |
| Interior specialists | 46 | Neemias Queta |
| Perimeter role players | 81 | Ben Sheppard |
| Disruptive wings | 50 | Jake LaRavia |
| Versatile frontcourt players | 62 | Santi Aldama |

Closeness measures how typical a player's statistical profile is for the role. It says nothing about overall player quality.

## How I built the model

1. Joined three tables by player ID and kept 379 of 582 players with at least 500 minutes.
2. Standardised seven per-100-possession statistics and two shooting rates so that scoring volume would not dominate the distance calculation.
3. Examined the elbow curve and compared three to six clusters. I chose six for interpretability and named each role from its average statistics.
4. Used silhouette scores to explore overlap and within-group distance percentiles to flag unusual profiles. The three PCA axes capture **71.9%** of the variance. Clustering uses all nine features.
5. Applied the fitted model to 2026–27 NBA Stats data and plotted individual players against the reference sample.

## Run locally

The notebook includes saved results. To refit the model, supply the original `per100.csv`, `shooting.csv` and `positions.csv` in [data/raw](data/raw/). The source files and their season are unconfirmed. The live API section alone cannot reproduce the training data.

From the repository root, run these commands in a Python virtual environment.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab notebooks/archetypes.ipynb
```

Run the cells in order. Interactive Plotly charts require a live notebook session. Check the cluster labels against the centroids after refitting, as cluster numbers can change.

## Limits

The minutes threshold excludes low-minute players. Box scores miss off-ball movement and defensive assignments, so the role names are interpretations. A useful next test would be to repeat the analysis across seasons and measure how often players switch roles.
