# Introduction to Data Science

A collection of exploratory data analysis and numerical machine learning notebooks developed for Rutgers University's CS 439 course (Fall 2023). The work focuses on Python-based data manipulation, visualization, regression, and clustering.

## Notebook portfolio

| Notebook | Focus |
| --- | --- |
| [Lab 1](nv274_lab1.ipynb) | NumPy arrays, pandas DataFrames, data exploration, memory usage, and 2D/3D visualization |
| [Lab 2](nv274_Lab2.ipynb) | Ingestion, filtering, grouping, and aggregation of large tabular datasets using U.S. baby-name records |
| [Midsemester project](MidSemester_Project_F23_V1.ipynb) | Exploratory analysis of historical social-media data; partially completed notebook |
| [Lab 4](3_nv274_Lab4.ipynb) | Linear regression for housing prices, loss functions, gradient descent exercises, and comparison with library estimators |
| [Lab 5](Lab%205%20-%20V2%20Image%20Clustering%20F23.ipynb) | Image clustering with K-means, initialization experiments, cluster evaluation, and runtime analysis |

## Technical highlights

### Large-scale data processing

Work with an archived Social Security Administration baby-name dataset containing approximately 6.4 million historical records in the version used for the lab. Practice boolean indexing, DataFrame aggregation, grouped summaries, and state-specific comparisons.

### Regression and optimization

Explore univariate and bivariate regression using housing-price data. Implement squared, absolute, and pseudo-Huber loss functions, inspect the effect of model parameters, and compare against scikit-learn's linear regression estimator.

### Unsupervised image clustering

Work with scikit-learn's handwritten digits dataset (1,797 images, each represented by 64 pixel features). Experiment with K-means and distance-weighted centroid initialization, compare cluster assignments against known digit labels, and investigate how the number of clusters and the sample size affect loss and runtime.

## Tools

Python · Jupyter Notebook · NumPy · pandas · Matplotlib · Seaborn · scikit-learn · ipywidgets

## Running the notebooks

A local Jupyter environment can be configured with:

```bash
python -m venv .venv
# Activate the virtual environment for your operating system.
python -m pip install jupyter numpy pandas matplotlib seaborn scikit-learn ipywidgets nltk tweepy gender-guesser
jupyter notebook
```

Open a notebook and inspect its prerequisites before executing cells. Several notebooks depend on instructor-provided datasets or university-specific file paths that are not included in this repository. Some cells are incomplete, particularly in the midsemester project; the collection is an educational archive rather than a fully reproducible application.

## Academic context and sharing

These notebooks contain course-provided materials and student work. The original course materials remain subject to their instructor's sharing restrictions. Keep this repository private unless the instructor has authorized publication; a public portfolio should instead use independently written demos and summaries that do not include restricted course materials.

## Author

Nandish Verma
