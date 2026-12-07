# Retail Customer Segmentation with K-Means

Group shoppers so each group can get a different offer.

## Results

| Result | Value |
|:--|:--|
| Segments chosen | **5** |
| Silhouette score | 0.695 |
| Customers | 240 |

## Approach

- Scaled the features, compared values of k with elbow and silhouette, then profiled each cluster.

## Outputs

**Elbow method**

![Elbow method](images/01-elbow-method.png)

**Silhouette scores**

![Silhouette scores](images/02-silhouette-scores.png)

**Customer segments**

![Customer segments](images/03-customer-segments.png)

## Run it

Data: `retail_customers_week3.csv`

```bash
pip install -r requirements.txt
jupyter notebook
```

Notebooks: [`customer_segmentation_kmeans.ipynb`](customer_segmentation_kmeans.ipynb)

---

Built by [Shubham Kanauji](https://github.com/BuildwShub) during the Executive PG Programme in Data Science & AI. [Portfolio](https://shubham-kanauji-pm.vercel.app)
