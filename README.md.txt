# Netflix Movies and TV Shows - EDA

## About the Project

I have always been interested in movies and TV shows, so I chose the Netflix dataset for my first data analysis project.

In this project, I explored the dataset to understand the types of content available on Netflix and find some patterns related to genres, countries, release years, movie durations, and content ratings.

## Dataset

The dataset was obtained from Kaggle.

It contains 8,807 records and 12 original columns with information about Netflix titles, such as their names, directors, cast, countries, release years, ratings, durations, and genres.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## What I Did

- Explored the dataset and checked its structure.
- Checked for missing values and duplicate records.
- Corrected some movie durations that were mistakenly stored in the rating column.
- Converted the date_added column into datetime format.
- Analyzed the distribution of Movies and TV Shows.
- Explored genres and production countries.
- Compared content additions over the years.
- Analyzed movie durations and content ratings.
- Created visualizations to understand the results.

## Key Findings

- Movies make up around 69.62% of the dataset, while TV Shows account for 30.38%.
- The United States has the highest number of titles in the dataset.
- International Movies and Dramas are among the most common genres.
- Movie additions reached their highest point in 2019, while TV Show additions peaked in 2020.
- Most movies fall within the 90–120 minute runtime category.
- TV-MA and TV-14 are the most common content ratings.

## Project Structure

Netflix-EDA/
- data/ - Contains the dataset.
- notebooks/ - Contains the Jupyter Notebook.
- README.md - Project information.
- requirements.txt - Required Python libraries.

## How to Run

1. Clone or download this repository.
2. Install the required libraries using:

   pip install -r requirements.txt

3. Open the notebook inside the notebooks folder using Jupyter Notebook.
4. Run the cells from beginning to end.

## What I Learned

This project gave me practical experience with Pandas, NumPy, and Matplotlib. I learned how to clean a dataset, handle missing values, group and analyze data, and create visualizations to understand patterns.