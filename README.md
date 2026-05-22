# Netflix 1990s Movies — Exploratory Data Analysis

Exploratory data analysis of Netflix movies from the 1990s decade.

## Questions Answered

### 1. Most Frequent Movie Duration in the 1990s
> What was the most frequent movie duration for 1990s Netflix movies?

**Answer:** 94 minutes (`duration = 94`)

### 2. Short Action Movies in the 1990s
> How many short action movies (< 90 minutes) were released between 1990–1999?

**Answer:** 7 (`short_movie_count = 7`)

## Dataset

`netflix_data.csv` — Netflix titles data (sourced from [DataCamp](https://www.datacamp.com)).

| Column | Description |
|--------|-------------|
| `show_id` | ID of the show |
| `type` | Type of show (Movie / TV Show) |
| `title` | Title of the show |
| `director` | Director |
| `cast` | Cast |
| `country` | Country of origin |
| `date_added` | Date added to Netflix |
| `release_year` | Year of release |
| `duration` | Duration in minutes |
| `description` | Description |
| `genre` | Genre |

## Tools & Libraries

- Python 3
- pandas
- matplotlib
- NumPy
- Jupyter Notebook
