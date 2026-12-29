# Mall Customer Segmentation

**Unsupervised Learning · Practical 1**

Which customers have similar shopping patterns? This project compares three ways to group 200 mall customers using annual income and spending score. The clearest business finding is that two groups with nearly identical average incomes have spending scores about 65 points apart.

[Open the notebook](UL_PR1.ipynb) · [View the screenshots](screenshots/) · [Download the HTML report](UL_PR1.html)

![Three views of customer segments](screenshots/15_comparison.png)

*Matching colours show similar profiles. Black crosses mark customers outside the DBSCAN groups. The cluster numbers are specific to each model.*

## Dataset

[Mall Customer Segmentation Data on Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial) is included as [Mall_Customers.csv](Mall_Customers.csv). The file has five columns, 200 complete rows and zero duplicate rows.

CustomerID is removed before modelling. Gender is encoded as Female = 0 and Male = 1. Age, annual income and spending score are standardised. The main models use income and spending score so the groups can be plotted directly. The extension tests K-Means with all four features.

## Methods and results

- **K-Means** assigns each point to its nearest centre and updates the centres. The elbow and silhouette methods both point to five groups.
- **Agglomerative clustering** starts with individual customers. Ward linkage merges the two groups with the smallest increase in within-group squared distances. A cut at 6.90 yields five groups.
- **DBSCAN** connects dense neighbourhoods and marks isolated points as noise. The notebook compares 20 settings. A radius of 0.4 with five points per core neighbourhood retains 185 customers.

| Model | Groups | Customers scored | Silhouette ↑ | Davies–Bouldin ↓ | Calinski–Harabasz ↑ |
|---|---:|---:|---:|---:|---:|
| K-Means | 5 | 200 | 0.5547 | 0.5722 | 248.6493 |
| Ward | 5 | 200 | 0.5538 | 0.5779 | 244.4103 |
| DBSCAN | 4 | 185 | 0.4781 | 0.5912 | 146.8880 |

The arrows show the preferred direction. DBSCAN excludes 15 noise points from its scores. K-Means and Ward agree on 196 of 200 customers after matching group labels.

## Marketing recommendations

| K-Means group | Customers | Mean annual income (USD thousands) | Mean score | Offer to test |
|---|---:|---:|---:|---|
| 0 · Middle income, medium spending | 81 | 55.30 | 49.52 | Second-visit reward |
| 1 · High income, high spending | 39 | 86.54 | 82.13 | Early access to premium launches |
| 2 · Low income, high spending | 22 | 25.73 | 79.36 | Discounts on frequent purchases |
| 3 · High income, low spending | 35 | 88.20 | 17.11 | Category trial voucher |
| 4 · Low income, low spending | 23 | 26.30 | 20.91 | Essentials bundle |

Start with K-Means because it assigns every customer and gives a straightforward way to classify new customers using the same scaling and centres. Test the offers against a control group before expanding them. The dataset contains spending scores, so it cannot establish the profit from any offer.

## Plot walkthrough

### Choosing k

![Elbow at five](screenshots/07_elbow.png)

*The reduction in inertia slows after five groups. The [silhouette plot](screenshots/08_silhouette.png) peaks at the same value.*

### Reading the hierarchy

![Ward dendrogram](screenshots/10_dendrogram.png)

*The dashed line crosses five branches. The [side-by-side plot](screenshots/12_kmeans_vs_ward.png) shows where four customers change groups.*

### Choosing a neighbourhood radius

![Sorted fourth neighbour distances](screenshots/13_k_distance.png)

*The curve rises sharply near the right edge. The grid search checks nearby radii. The [DBSCAN plot](screenshots/14_dbscan.png) marks the 15 isolated customers.*

Other outputs include the [pairplot](screenshots/05_pairplot.png), [heatmap](screenshots/06_heatmap.png), [K-Means centres](screenshots/09_kmeans.png), [Ward groups](screenshots/11_hierarchical.png) and [metrics](screenshots/16_metrics.png).

## Run locally

Open UL_PR1.html in a browser after extracting the ZIP to read the results without installing Python.

To run the notebook, use Python 3.12 and a fresh environment. Open a terminal in the folder containing the CSV and run

```bash
python -m pip install -r requirements.txt
python -m pip install jupyterlab
python -m jupyterlab UL_PR1.ipynb
```

Choose **Kernel → Restart Kernel and Run All Cells**. Task 7 should report 200 customers, zero missing labels and 15 noise points. Cluster IDs can vary across software versions. Compare profiles when matching groups.

To refresh the HTML after saving the notebook, run

```bash
jupyter nbconvert --to html UL_PR1.ipynb
```

## Tools and requirements

Python, Jupyter, pandas, NumPy, Matplotlib, seaborn, scikit-learn and SciPy. The [requirements file](requirements.txt) lists the tested package versions.

## Video

Walkthrough link pending. Add the shareable recording URL here after recording.
