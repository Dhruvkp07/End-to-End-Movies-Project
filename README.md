# Movie Ratings Analysis

Explore top-rated movie data from The Movie Database (TMDB), from collecting API results to cleaning records, visualizing ratings, and experimenting with a regression model.

**Tools:** Python · pandas · NumPy · Matplotlib · seaborn · scikit-learn · Jupyter

## What the project does

- Requests pages from TMDB's top-rated movies endpoint and exports the results to CSV.
- Cleans duplicates and missing values, parses release dates, and creates year, overview-length, and vote-based features.
- Explores ratings and vote counts over time, lists highly voted films, and experiments with a random forest regressor for `vote_average`.

## Repository contents

| File | Purpose |
| --- | --- |
| [Api_to_csv.ipynb](Api_to_csv.ipynb) | Collects movie records from the TMDB API. |
| [Movie_Top.csv](Movie_Top.csv) | Existing movie data for the analysis. |
| [best movie analysis.ipynb](best%20movie%20analysis.ipynb) | Cleaning, exploration, plots, and a modeling experiment. |

## Run the notebooks

1. Clone this repository, change into its root directory, and run:

   ```bash
   pip install jupyter pandas numpy matplotlib seaborn scikit-learn requests
   jupyter notebook
   ```

2. Open **best movie analysis.ipynb** in Jupyter, restart the kernel, and run all cells. The notebook reads the bundled `Movie_Top.csv` from the repository root.
3. To collect fresh data, obtain a TMDB API key from the [TMDB developer documentation](https://developer.themoviedb.org/docs/getting-started), open **Api_to_csv.ipynb**, and replace the API key placeholders locally. Keep your key out of committed files.

## Notes and limitations

- The collection notebook attempts pages beyond the API limit shown in its saved output; adjust the range if refreshing the data.
- The analysis uses an existing CSV; its source and collection date should be checked before treating it as current. The saved notebook output shows substantial duplicate removal.
- The model is exploratory, uses a random train/test split without a fixed seed, and should not be treated as a production rating predictor. Vote counts are only available after users have voted.
