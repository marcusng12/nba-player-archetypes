# NBA regular season · 2025–26

Each input contains 582 unique player IDs. All three tables cover the same players. The season and competition are recorded in positions.csv. The original provider URLs are unavailable.

| File | Content |
|---|---|
| [per100.csv](per100.csv) | Minutes, possessions, box scores per 100 possessions and effective field goal percentage |
| [shooting.csv](shooting.csv) | Shot attempts, shot selection and shooting percentages |
| [positions.csv](positions.csv) | Season, player details, positions and totals |

The [notebook](../../notebooks/archetypes.ipynb) joins the tables on player_id and retains players with at least 500 minutes. It compares the result with [cleaned_players.csv](../cleaned_players.csv), the supplied snapshot before standardisation and clustering. The snapshot contains 379 players and 30 columns. Missing three-point percentages are outside the nine model inputs.
