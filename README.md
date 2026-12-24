# SPOTIFY-WRAP


An interactive Excel dashboard built on a Spotify songs dataset. It uses PivotTables, slicers, and DAX measures to explore song counts, listening hours, artist popularity, and audio features by genre and month.

## Key Results

| Metric | Value |
|---|---|
| Songs in dataset (rows) | 32,833 |
| Unique track IDs | 28,356 |
| Unique artists | 10,692 |
| Total listening time | ~2,059 hours |
| Average track popularity | 42.5 |

**Top 5 artists by number of songs in the dataset:** Martin Garrix (161), Queen (136), The Chainsmokers (123), David Guetta (110), Don Omar (102).

## Dataset

Source: Spotify songs dataset. The file in `data/` contains one row per song entry, with:

- **Track info:** `track_id`, `track_name`, `track_artist`, `track_popularity`
- **Album info:** `track_album_id`, `track_album_name`, `track_album_release_date`
- **Playlist info:** `playlist_name`, `playlist_id`, `playlist_genre`, `playlist_subgenre`
- **Audio features:** `danceability`, `energy`, `key`, `loudness`, `mode`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `tempo`, `duration_ms`
- **Added for analysis:** `Month`, `Month no.`

Genres covered: EDM, rap, pop, R&B, Latin, and rock.

## Files

```
spotify-dashboard/
├── README.md
├── .gitignore
└── data/
    ├── spotify_songs_dashboard.xlsx   # Full dashboard (PivotTables, slicers, DAX)
    └── spotify_songs_clean.csv        # Cleaned data for use outside Excel
```

- **`spotify_songs_dashboard.xlsx`**: the dashboard workbook. Sheets are `spotify_songs` (raw data), `PIVOT` (summary tables), and `Dashboard`. Slicers are set up for `Month` and `playlist_genre`.
- **`spotify_songs_clean.csv`**: the same data with text encoding fixed (e.g., "DifÃ­cil" now reads "Difícil") and release dates in `YYYY-MM-DD` format.

## How to Use

1. Open `data/spotify_songs_dashboard.xlsx` in Excel (Excel 2016 or later recommended for the DAX and slicer features).
2. Go to the **Dashboard** sheet and use the **Month** and **playlist_genre** slicers to filter the view.
3. To refresh after changing the data, go to **Data > Refresh All**.

To work with the data in Python or another tool, load `data/spotify_songs_clean.csv`:

```python
import pandas as pd

df = pd.read_csv("data/spotify_songs_clean.csv")
print(df["track_artist"].value_counts().head(5))
```

## Notes and Limitations

- **Duplicate tracks:** the same song can appear more than once when it is in multiple playlists or genres (about 4,477 rows share a `track_id` with another row). Count unique `track_id` values when you need unique songs.

## Tools

Microsoft Excel, PivotTables, slicers, DAX measures.
