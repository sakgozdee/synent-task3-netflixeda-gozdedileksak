# Task 3: Exploratory Data Analysis (Netflix Dataset)

Synent Technologies Data Science Internship, Basic Level, Task 3
Author: Gözde Dilek Sak

## Problem Statement

Netflix offers thousands of movies and TV shows. Which types of titles does it offer, where do they come from, and how has the catalog changed over time? The goal of this project is to **identify trends and patterns in the Netflix titles dataset** with:

1. Summary statistics
2. Correlation analysis
3. Trend identification

**Output:** insights supported with graphs.

## Dataset Details

- **Name:** Netflix Movies and TV Shows (`netflix_titles.csv`)
- **Source:** Kaggle, "Netflix Movies and TV Shows" dataset (https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Size:** 8,807 titles (6,131 movies and 2,676 TV shows) and 12 columns
- **Time range:** the titles were added to Netflix between 2008 and September 2021 (the data for 2021 is incomplete)
- **Files in this repository:**
  - `netflix_titles.csv`: the original data
  - `netflix_clean.csv`: the cleaned data with the new features (8,807 rows and 21 columns)

| Column | Description |
|---|---|
| show_id | Unique ID of the title |
| type | Movie or TV Show |
| title | Name of the title |
| director | Director(s) |
| cast | Main actors |
| country | Country or countries of production |
| date_added | Date the title was added to Netflix |
| release_year | Year the title was originally released |
| rating | Age rating (for example TV-MA, PG-13) |
| duration | Minutes for movies, number of seasons for TV shows |
| listed_in | Genres |
| description | Short description |

Almost all columns are text; `release_year` is the only numeric column. Missing values: `director` 2,634, `country` 831, `cast` 825, `date_added` 10, `rating` 4 and `duration` 3. There are no duplicate rows.

## Approach

The work was done in Google Colab with Python (pandas, numpy, matplotlib and seaborn).

**1. Cleaning**
- In 3 rows (three Louis C.K. specials) the duration had been written into the `rating` column. The values were moved to `duration`.
- `director`, `cast`, `country` and `rating` were filled with the label "Unknown" instead of inventing values. The 10 rows with a missing `date_added` were kept but left out of time-based analysis.

**2. New features**
- `year_added` and `month_added` from `date_added`
- `duration_min` (movies) and `seasons` (TV shows), split from `duration`
- `n_genres`, `n_countries`, `n_cast`: number of genres, production countries and listed actors
- `years_to_netflix`: years between the release year and the year the title was added to Netflix

**3. Analysis**
Summary statistics, trend charts and correlation analysis (calculated separately for movies and TV shows, because movie length is in minutes and TV show length is in seasons).

## Results

### 1. Summary statistics

![Summary overview](images/01_summary_overview.png)

- About 70% of the titles are movies and 30% are TV shows.
- The United States produces by far the most titles (about 3,700), followed by India and the United Kingdom.
- The most common genres are International Movies, Dramas and Comedies.
- TV-MA and TV-14 are the most common age ratings, so the catalog is aimed mostly at mature and teenage audiences.

![Numeric distributions](images/02_numeric_distributions.png)

- The median release year is 2017 and the number of titles rises sharply after 2010, so the catalog is mostly recent.
- Movies last about 100 minutes on average (median 98), and half of them last between 87 and 114 minutes.
- About two thirds of the TV shows have only 1 season.

### 2. Trends

![Titles added per year](images/03_titles_added_per_year.png)

Almost nothing was added before 2015. The number of titles then grew very fast, from 82 titles in 2015 to **2,016 in 2019 (the peak)**. After that movies declined (1,284 in 2020 and 993 in 2021), while TV shows stayed around 590 per year in 2019 and 2020. The data for 2021 ends in September, so that year is incomplete.

![Share of movies and TV shows](images/04_type_share_by_year.png)

Movies are the majority of the new titles every year since 2014 (about 59% to 79%). The TV show share fell from 41% in 2016 to 25% in 2018 and has risen every year since, reaching 33.7% in 2021. The shares before 2014 are not reliable because very few titles were added in those years.

![Release year trend](images/05_release_year_trend.png)

The number of titles by release year rises from 2010, sharply after 2014, and peaks in 2018 with about 1,150 titles. Titles released before 2000 are only a small part of the catalog.

![Titles added by month](images/06_titles_added_by_month.png)

Titles are added throughout the year. July and December are the busiest months, February is the quietest. The differences between months are small compared with the growth between years.

### 3. Correlation analysis

![Correlation heatmaps](images/07_correlation_heatmaps.png)

- `years_to_netflix` has a correlation of -0.99 (movies) and -0.96 (TV shows) with `release_year`. This is expected because the feature is calculated from the release year, so it is not a real finding.
- **Movies:** longer movies tend to have more listed genres (0.41) and more listed actors (0.34), and newer movies tend to be shorter (-0.21). All other correlations are weak.
- **TV shows:** newer shows were added in later years (0.39 between `release_year` and `year_added`). The number of seasons is almost uncorrelated with every other feature (at most 0.17).
- Correlation does not mean causation: these are patterns in the data, not explanations.

![Movie duration trend](images/08_movie_duration_trend.png)

The trend line falls from about 130 minutes for movies released in 1980 to about 93 minutes for movies released in 2021: **movies are getting shorter**. The spread around the line is large, so the pattern is real but not strong.

![Years to Netflix](images/09_years_to_netflix.png)

Since 2012 the median time between release and arrival on Netflix has been only 0 to 1 year, so new titles are added quickly. The spike in 2010 and 2011 is based on a handful of very old titles added in those years and should not be over-interpreted.

## Key Insights

- Netflix's catalog is mostly recent content, and new titles arrive on the platform soon after their release.
- The catalog grew explosively between 2015 and 2019. Since then fewer movies are added each year, while the share of TV shows has been rising since 2018.
- Content comes mainly from the United States, India and the United Kingdom, and most titles are rated for mature or teenage audiences.
- Movies have become shorter over the years (about 130 minutes in 1980 to about 93 minutes in 2021).
- Most numeric features are only weakly correlated. The clearest relationships are between movie length and the number of genres and actors listed.

**Limitations:** the 2021 data is incomplete, some columns have many missing values (`director`, `country`, `cast`) which were labeled "Unknown", and `years_to_netflix` is a calculated feature, so its correlations with its own inputs are not findings.

## Repository Structure

```
.
├── README.md
├── synent_task3_netflix_eda.ipynb   # full step-by-step notebook
├── netflix_titles.csv               # original data
├── netflix_clean.csv                # cleaned data with new features
└── images/                          # all saved charts (01 to 09)
```

## How to Run

1. Open `synent_task3_netflix_eda.ipynb` in Google Colab (or Jupyter Notebook).
2. Run all cells in order. When the notebook asks for a file, upload `netflix_titles.csv` from this repository.

## Tools

Python, pandas, numpy, matplotlib, seaborn, Google Colab
