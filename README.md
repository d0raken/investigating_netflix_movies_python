# Investigating Netflix Movies (1990s)

Exploratory Data Analysis (EDA) of Netflix movies released in the 1990s using Python (`pandas` and `matplotlib`). This project was developed as part of the **DataCamp** *Python Data Scientist* track to practice data filtering, aggregation, and visualization.

## Project Overview

The goal of this project is to explore the `netflix_data.csv` dataset and answer two core questions about movies released during the 1990s (1990–1999):
1. **What was the most frequent movie duration in the 1990s?**
2. **How many short action movies (duration < 90 minutes) were released in the 1990s?**

## Tools & Libraries

- **Python 3**
- **pandas** - Data manipulation and filtering
- **matplotlib** - Data visualization (histograms and duration distributions)
- **Jupyter Notebook** - Interactive analysis environment

## Repository Structure

- `notebook.ipynb` - Main Jupyter Notebook containing the full code, visualizations, and findings.
- `netflix_data.csv` - The dataset used in this project.
- `README.md` - Project documentation and overview.

*(Note: The raw dataset `netflix_data.csv` is provided by DataCamp and is not redistributed in this repository.)*

## Methodology & Key Steps

1. **Data Loading & Inspection**: Loaded the dataset into a pandas DataFrame and checked its structure, columns, and types.
2. **Subsetting for the 1990s**: Filtered the dataset to include only `Movie` entries released between `1990` and `1999`.
3. **Duration Analysis**: Visualized the distribution of movie durations with a histogram to identify the most frequent runtime.
4. **Short Action Movies Count**: Filtered the 1990s movie subset for the `Action` genre and counted titles with a duration strictly less than 90 minutes.

## How to Run Locally

1. Clone this repository:
   ```bash
   git clone [https://github.com/d0raken/investigating_netflix_movies_python.git](https://github.com/d0raken/investigating_netflix_movies_python.git)
