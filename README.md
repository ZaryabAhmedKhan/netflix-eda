# 🎬 Netflix Movies & TV Shows — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=flat&logo=pandas)
![Plotly](https://img.shields.io/badge/Plotly-Interactive-3F4F75?style=flat&logo=plotly)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat&logo=jupyter)
![Dataset](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=flat&logo=kaggle)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)

> A complete Exploratory Data Analysis on Netflix's catalogue of 8,800+ titles — uncovering trends in content type, genre, geography, ratings, and growth over time using Python.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Key Findings](#-key-findings)
- [Visualisations](#-visualisations)
- [Analysis Sections](#-analysis-sections)
- [Tools Used](#-tools-used)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Author](#-author)

---

## 📖 Project Overview

This project performs a thorough Exploratory Data Analysis (EDA) on the Netflix Movies and TV Shows dataset sourced from Kaggle. The goal is to understand Netflix's content strategy — what types of content it prioritises, which countries dominate production, how ratings are distributed, and how the platform has grown year on year.

This project is part of my **data analysis portfolio**, demonstrating real-world skills in data cleaning, univariate and bivariate analysis, outlier detection, and both static and interactive visualisation.

---

## 📦 Dataset

| Property | Details |
|----------|---------|
| **Source** | [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) |
| **Rows** | 8,807 |
| **Columns** | 12 |
| **Key Columns** | `title`, `type`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in` |

---

## 🔍 Key Findings

| # | Finding |
|---|---------|
| 1 | 🎬 Netflix has **6,128 Movies** vs **2,676 TV Shows** — a 69.6% / 30.4% split |
| 2 | 🇺🇸 **United States** dominates with 2,815 titles; India is a distant second with 972 |
| 3 | 📅 Content additions **peaked in 2019** with 2,016 titles added in a single year |
| 4 | 🎭 **International Movies** is the most common genre with 2,752 titles |
| 5 | 🔞 **TV-MA** is the most frequent rating (3,207 titles), indicating an adult-skewing audience |
| 6 | ⏱️ Average movie duration is around **100 minutes**, with a right-skewed distribution |
| 7 | 📺 Most TV shows on Netflix have just **1 season** (1,793 out of 2,676) |
| 8 | 🎌 **Japan** is unique — it produces more TV Shows than Movies among top countries |
| 9 | 🎥 **Rajiv Chilaka** is the most prolific director on Netflix with 19 titles |
| 10 | 📆 The oldest content in the dataset dates back to **1925**, flagged as an outlier |

---

## 📊 Visualisations

### Content Type Split
![Movies vs TV Shows](movies_vs_tvshows.png)
![Pie Chart](pie_movies_tvshows.png)

### Content Growth Over Time
![Content Added Per Year](content_added_per_year.png)

### Release Year Distribution
![Release Year Distribution](release_year_distribution.png)
![Release Year by Type](release_year_by_type.png)
![Release Year Outliers](release_year_outliers.png)

### Geography
![Top Countries](top_countries.png)
![Country Type Breakdown](country_type.png)

### Genres & Directors
![Top Genres](top_genres.png)
![Top Directors](top_directors.png)

### Ratings
![Ratings Distribution](ratings_distribution.png)
![Rating by Type](rating_by_type.png)

### Movie Duration
![Movie Duration](movie_duration.png)
![Movie Duration Outliers](movie_duration_outliers.png)

### TV Show Seasons
![TV Show Seasons](tvshow_seasons.png)

> 💡 Interactive versions of key charts are available as `.html` files in this repository.

---

## 🗂️ Analysis Sections

1. **Data Overview & Cleaning** — shape, dtypes, null values, duplicates, column formatting
2. **Univariate Analysis** — distribution of type, rating, duration, release year, seasons
3. **Bivariate Analysis** — movies vs TV shows by country, rating by type, release year by type
4. **Outlier Detection** — boxplots for movie duration and release year
5. **Interactive Visualisations** — Plotly HTML charts for content per year, genres, countries, type
6. **Key Findings Summary** — consolidated insights from the full analysis

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **Pandas** | Data loading, cleaning, and manipulation |
| **NumPy** | Numerical operations |
| **Seaborn** | Static visualisations |
| **Matplotlib** | Chart styling and saving |
| **Plotly** | Interactive HTML charts |

---

## 📁 Project Structure

```
netflix-eda/
│
├── Ntflx-EDA.ipynb                       # Main Jupyter Notebook
├── netflix_titles_cleaned.csv            # Cleaned dataset
├── README.md                             # Project documentation
│
├── movies_vs_tvshows.png
├── pie_movies_tvshows.png
├── content_added_per_year.png
├── release_year_distribution.png
├── release_year_by_type.png
├── release_year_outliers.png
├── top_countries.png
├── country_type.png
├── top_genres.png
├── top_directors.png
├── ratings_distribution.png
├── rating_by_type.png
├── movie_duration.png
├── movie_duration_outliers.png
├── tvshow_seasons.png
│
├── interactive_content_per_year.html
├── interactive_top_countries.html
├── interactive_top_genres.html
└── interactive_type.html
```

---

## ▶️ How to Run

**1. Clone the repository**
```bash
git clone https://github.com/ZaryabAhmedKhan/netflix-eda.git
cd netflix-eda
```

**2. Install required libraries**
```bash
pip install pandas numpy matplotlib seaborn plotly
```

**3. Launch the notebook**
```bash
jupyter notebook Ntflx-EDA.ipynb
```

**4. Run all cells** — `Kernel → Restart & Run All`

> The dataset `netflix_titles_cleaned.csv` is included in the repo so no download is needed.

---

## 👤 Author

**Zaryab Ahmed Khan**
BS Computer Science — BUITEMS, Quetta
Data Analyst | Python | EDA | Machine Learning

[![GitHub](https://img.shields.io/badge/GitHub-ZaryabAhmedKhan-181717?style=flat&logo=github)](https://github.com/ZaryabAhmedKhan)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/your-profile)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
