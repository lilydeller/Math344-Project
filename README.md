# Predicting Movie Ratings with Low-Rank Matrices

![Test error of every model we built](figures/hero.png)

**[Our best model predicts hidden ratings to within 0.928 stars (RMSE), about 2.72% better than the best baseline of 0.955. Additionally, without being told any genres, it discovered a "Sci-fi vs. Adventure" taste factor.]**

## The question

Can you predict what someone will like from what everyone else likes? Using the MovieLens dataset, we set out to determine whether filling in a person's hidden movie rating with the average of everyone else's rating would make a good prediction for the person. Then, we compare the predictions with the person's actual rating to measure the error.

## The idea

Put the ratings in a matrix: one row per user, one column per movie. 94% of it is empty. If tastes depend on a few hidden factors, the full matrix should be close to low rank. We predict the baseline (average + user effect + movie effect), then let the SVD fill in the personal part with its best rank-k approximation. We hid 10% of the ratings as a test set and never used them to build any model.

## Results

1. **[Low rank beats averages, but only with the baseline subtracted.]**
   From the figure below, the low-rank approximation achieves 0.973 stars, above the baseline; however, it ranks better than the best average of 1.028.
  ![Test error against k](figures/validation_rmse_vs_k.png)
2. **[What it learned.**] "Without being told any genres, the SVD discovered a tendency towards *sci-fi and adventure* movies, but there is no clear shared genre in what was pushed down; from 15 of my ratings, it moved movies such as Star Trek and Terminator up with movies like Pulp Fiction, and Trainspotting moved down the most, and 9 of the 10 top picks were the same crowd favorites the simple average recommends" (by Kameron Morris).

## Limitations

- As the statement above concludes, given only 10 ratings, a new user mostly gets the same crowd favorites as everyone else.

## How to run it

Open any notebook in `notebooks/`, click "Open in Colab", then Runtime -> Run all. Each notebook downloads the data itself. Our functions are in `src/evaluate.py` and `src/models.py`.

## Data and references

- MovieLens 100K, GroupLens Research (<https://grouplens.org/datasets/movielens/100k/>). Not included here, as required by its license.
- F. M. Harper and J. A. Konstan (2015), The MovieLens Datasets: History and Context, ACM TiiS 5(4).
- C. Eckart and G. Young (1936), The approximation of one matrix by another of lower rank, Psychometrika 1, 211-218.

## About

- **Group Members**: [Treasure Uzondu, Samuel Wu, Lily Deller, Kameron Morris, Zoe Melton, and Paul Cervellero.]
- **Worked on for a MATH 344L project at the University of South Carolina, Fall 2026.**

## Use of AI tools

- I, Treasure, prompted Gemini to understand how SVD works, including how the low-rank model and iterative SVD interact with the baselines, which helped me write comments for some code in the Milestones.
