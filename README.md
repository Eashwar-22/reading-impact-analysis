# Data Literacy Project - Book Analysis

This project analyzes book trends, ratings, and bestsellers using data scraped from Goodreads and Wikipedia. It explores relationships between book ratings, publication years, and reviews.

## Project Structure

- **Data Scraping**: `getting_the_datasets.py` contains the script to scrape book data using `selenium` and `requests`.
- **Analysis**: Jupyter notebooks (e.g., `EDA.ipynb`, `project_notebook.ipynb`) contain the exploratory data analysis and visualization logic.
- **Data**: 
  - `BookDataset.csv`: The main dataset.
  - `archive/`: Contains processed sub-datasets.
  - `bestsellers.csv`: Bestseller data.

## Installation

1. Clone the repository.
2. Install the required Python packages:
   ```bash
   pip install pandas numpy seaborn matplotlib selenium requests
   ```
3. Ensure you have the Chrome browser installed for Selenium. You may need to download the appropriate `chromedriver` binary for your system if it's not managed automatically or needs a specific version.  
   *Note: The project refers to a local `chromedriver` path which might need updating.*

## Usage

To run the data scraping script:

```bash
python getting_the_datasets.py
```

Open the Jupyter notebooks to view the analysis:

```bash
jupyter notebook project_notebook.ipynb
```

## Credits

This project was developed for the Data Literacy course at the University of Tübingen (WiSe22).
