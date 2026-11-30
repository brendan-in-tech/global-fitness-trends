# FitScope

**How searches for workouts moved from the gym to the living room and back, March 2018 to March 2023.**

Google Trends data in pandas and matplotlib. Each number is search interest from 0 to 100, not a count of searches.

## What the data shows

<p align="center"><img src="docs/searches.png" width="760" alt="Line chart of monthly search interest: home workout peaks at 82 in April 2020, and all three searches end between 12 and 19 in March 2023"></p>

Average interest by year:

| Search | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 |
|---|---|---|---|---|---|---|
| home workout | 11.7 | 12.3 | **27.2** | 17.2 | 13.3 | 14.7 |
| gym workout | 16.1 | 16.4 | 14.2 | 14.7 | 18.3 | **20.7** |
| home gym | 9.4 | 9.8 | **19.9** | 15.9 | 12.7 | 13.0 |

- **"Workout" and "home workout" both peaked in April 2020.** Home workout reached 82.
- **Home workout fell back** to 13.3 by 2022, a little above 2019.
- **Gym workout ended highest,** peaking at 22 in January 2023.
- **The United States searched "workout" most** over the five years, followed by Canada and Australia.

2018 starts in March and 2023 ends in March, so those two years are partial.

## Run it

```bash
git clone https://github.com/brendan-in-tech/global-fitness-trends.git
cd global-fitness-trends
python3 -m venv .venv
source .venv/bin/activate
pip install pandas matplotlib notebook
jupyter notebook notebook.ipynb
```

## Data

| File | What is in it |
|---|---|
| `data/workout.csv` | "workout", worldwide by month |
| `data/three_keywords.csv` | The three searches above, by month |
| `data/workout_geo.csv` | "workout" by country, 2018–2023 |
| `data/three_keywords_geo.csv` | The three searches by country, 2018–2023 |

## Limits

- Country files hold one figure for the whole period, so they cannot show growth over time.
- Many small countries have no value.
- The notebook adds up each year's months. The table above uses averages, so partial years can be compared.

## License

No license has been chosen yet.
