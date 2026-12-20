# movie-success-eda_Project
# Movie Success Exploratory Data Analysis (CAD401)

Exploratory data analysis on `merged_movie_data.csv` (2,738 rows, 22 columns) combining IMDb ratings with budget, revenue, cast, and director attributes to examine patterns behind commercial and critical performance.

## Contributors
- Kanish Saini
- Mohd Anas
- Chandeliya Kuldeep Dilip

## What’s Inside
- `notebooks/movie_success_eda.ipynb` — Data loading, merging checks, and EDA visualizations.
- `presentations/Eda_ca4.pdf` — Course presentation deck (`CAD401`).
- `data/.gitkeep` — Placeholder directory (raw dataset not committed).

## Known Data Caveats & Cleanup Needed
- **Slide placeholders:** The deck still contains template text such as `Number of Rows: X` and `Source: Specify...`.
- **Join/metadata mismatches:** Early inspection of `final.head()` showed mismatched fields (for example, *The Avengers* appearing with `year` `1998.0` and `genre` `Thriller`), so downstream modeling should verify title/year normalization and deduplication before training.

## How to Run
1. Place `merged_movie_data.csv` inside `data/` (ignored by Git).
2. Install dependencies: `pip install -r requirements.txt`
3. Run `notebooks/movie_success_eda.ipynb`.
