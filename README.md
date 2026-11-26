# Mall Customer Segmentation Using Clustering

## Project Overview

This project focuses on segmenting mall customers based on their annual income and spending score using unsupervised machine learning algorithms.

The objective is to identify different customer groups so that businesses can better understand customer behaviour and develop targeted marketing strategies.

Two clustering algorithms are implemented:
- K-Means Clustering
- DBSCAN Clustering

## Dataset

**Dataset:** Mall Customers Dataset (`Mall_Customers.csv`)

The dataset contains 200 customer records and the following 5 columns:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

There are no missing values in the dataset.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Exploration
- Loaded the Mall Customers dataset using Pandas.
- Examined the dataset shape and first few records.
- Checked for missing values.

### 2. Feature Selection and Scaling
Selected two features for clustering:
- Annual Income (k$)
- Spending Score (1-100)

Applied StandardScaler to normalize the selected features.

### 3. K-Means Clustering
- Used the Elbow Method to examine the optimal number of clusters.
- Applied K-Means with 5 clusters.
- Used cluster centroids to visualize customer segments.
- Evaluated clustering using the Silhouette Score.
- Predicted the cluster for a new customer using their income and spending score.

**K-Means Results:**
- Number of clusters: 5
- Silhouette Score: 0.5547

**Cluster distribution:**

| Cluster | Customers |
|---|---:|
| 0 | 81 |
| 1 | 39 |
| 2 | 22 |
| 3 | 35 |
| 4 | 23 |

### 4. DBSCAN Clustering
- Used a K-Distance Graph to examine suitable neighbourhood distances.
- Applied DBSCAN with `eps=0.5` and `min_samples=5`.
- Identified customer clusters and noise points.
- Visualized the resulting clusters.
- Evaluated clustering using the Silhouette Score, excluding noise points.

**DBSCAN Results:**
- Number of clusters: 2
- Number of noise points: 8
- Silhouette Score (excluding noise): 0.3876

## Customer Segmentation Insights

The K-Means algorithm identified five customer groups:

| Cluster | Average Annual Income (k$) | Average Spending Score |
|---|---:|---:|
| 0 | 55.30 | 49.52 |
| 1 | 86.54 | 82.13 |
| 2 | 25.73 | 79.36 |
| 3 | 88.20 | 17.11 |
| 4 | 26.30 | 20.91 |

These groups represent different combinations of customer income and spending behaviour.

## Project Structure

```text
Mall-Customer-Segmentation/
│
├── mall.ipynb
├── Mall_Customers.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run the Project

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project folder:

```bash
cd Mall-Customer-Segmentation
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `mall.ipynb` and run the cells.

## Conclusion

This project demonstrates how unsupervised learning can be used to group customers based on income and spending behaviour.

K-Means produced five customer segments with a Silhouette Score of 0.5547, while DBSCAN identified two clusters and eight noise points. These results demonstrate two different approaches to customer segmentation.