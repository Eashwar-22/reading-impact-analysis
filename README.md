# Analysing the Impact of Controversy on Average Review Rating and Book Sales


## Abstract
We aim to examine the relationship between controversy and critical and commercial success in literature by analyzing a dataset of best-selling books and their reviews from the past 20 years. We designed metrics for estimating book sales and detecting how controversial the books are. We use Regression analysis and R2 score along with Correlation testing with the Pearson Correlation Coefficient to determine if there is a significant correlation between the controversy of the books and their average review rating and the number of people reading them.

## Introduction
Controversy has always been a part of literature. While some argue that controversy can generate buzz and increase sales, others argue that it can lead to backlash. This project explores this relationship by analyzing a dataset of 410 books (10 best-selling books per year from 1980 to 2020) scraped from Goodreads.

## Methodology

### Data Collection
*   **Source:** Goodreads.com and Wikipedia (Best Seller lists).
*   **Tools:** Python Selenium (scraping) and Open Library API (ISBN mapping).
*   **Dataset:** 410 books with features like genre, publish year, average rating, rating count, and rating distribution (1-5 stars).

### Metrics for Controversy
1.  **Standard Deviation of Ratings:** Higher deviation suggests wider disagreement.
2.  **Absolute Difference between Mean and Median:** Indicator of rating distribution skew.
3.  **Ratio of 5-star to 1-star ratings:** Ratios closer to 1 suggest equal disagreement.

## Key Findings
*   **Controversy vs. Rating:** There is a **strong negative linear correlation** (Pearson coeff: -0.75) between controversy (measured by standard deviation) and average rating. More controversial books tend to be rated lower.
*   **Controversy vs. Sales (Review Count):** We observed **no significant linear correlation** between controversy and the number of reviews (proxy for sales).
*   **Genre Analysis:** The trends held consistent across individual genres.

## Project Structure

- **`src/`**: Contains `getting_the_datasets.py` (Selenium scraper).
- **`notebooks/`**: Jupyter notebooks (`EDA.ipynb`, `project_notebook.ipynb`) containing the statistical analysis coverage.
- **`data/`**: Data files (ignored in git to save space).
- **`output/`**: Generated plots (Linear regression fits, etc.).
- **`docs/`**: Project report and templates.

## Installation & Usage

1.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
2.  **Run Analysis:**
    Open `notebooks/project_notebook.ipynb` to reproduce the regression analysis and correlation testing.

## Credits
Project Report for Data Literacy 2022/23, University of Tübingen.
