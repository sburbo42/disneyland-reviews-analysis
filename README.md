# Disneyland Guest Reviews Analysis

Exploring guest ratings and reviews from Disneyland California, Paris, and Hong Kong with Python, pandas, and matplotlib.

**[View the full analysis](analysis.ipynb)**

## Questions

1. How do guest ratings compare across the three parks?
2. Do ratings change by time of year?
3. What do unhappy guests talk about most, and how is that different from happy guests?

## Key Findings

- Disneyland California rates highest (4.41 stars), followed by Hong Kong (4.20) and Paris (3.96).
- Hong Kong and Paris both see their lowest ratings in August.
- Low-rated reviews were about 8 times more likely than high-rated ones to mention "rude" and about 3 times more likely to mention "closed," suggesting service and closures drive bad experiences more than wait times.

![Average guest rating by park](ratings-by-park.png)
![Average guest rating by month](ratings-by-month.png)
![Topics mentioned in low vs. high rated reviews](topics-comparison.png)

## Built With

Python, pandas, matplotlib, Jupyter

## Run It Yourself

1. Download `DisneylandReviews.csv` from [Kaggle](https://www.kaggle.com/datasets/arushchillar/disneyland-reviews) and place it in this folder.
2. Install the libraries: `pip install pandas matplotlib jupyter`
3. Open `analysis.ipynb` and run all cells.