# NBA player archetypes

**2025–26 regular season · 379 players · 9 statistics · 6 playing roles**  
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
5. Built an optional function to compare a 2026–27 player against the fixed reference sample using NBA Stats.

## How distinct are the roles?

The mean silhouette score was **0.155**. For **32 of 379 players (8.4%)**, the average distance to players in another group was smaller than the average distance to their own group. K-means assigns players by the closest centre, so these two measures can disagree. Treat the roles as overlapping descriptions of play style.

## Run locally

The [three raw tables](data/raw/) and [cleaned snapshot](data/cleaned_players.csv) are included. The notebook rebuilds the sample and checks every value against the snapshot before fitting. The positions table identifies the season. The original download URLs are unavailable.

From the repository root, run these commands in a Python 3.12 virtual environment.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab notebooks/archetypes.ipynb
```

Run all cells in order. The core analysis works offline after installation. To try a live comparison, uncomment the final call to `compare_player`. It requires access to NBA Stats and a player with 2026–27 shooting attempts and possessions. Interactive Plotly charts require a live notebook session. Check the cluster labels against the centroids after refitting, as cluster numbers can change.

An interactive 3D model is also available, where you may enter a player's name and visualise their current 2026-27 regular season stats to predict their archetypes.

## Limits

The minutes threshold excludes low-minute players. Box scores miss off-ball movement and defensive assignments, so the role names are interpretations. A useful next test would be to repeat the analysis across seasons and measure how often players switch roles.
