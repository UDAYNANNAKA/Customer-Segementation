# Customer Segmentation

An unsupervised machine learning project that segments customers into distinct behavioral groups using **K-Means clustering** on age, annual income, and spending score.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/UDAYNANNAKA/Customer-Segementation/blob/main/Untitled20.ipynb)

## Workflow & Key Features

- **Dataset**: In-memory dataset of 60 customer records with three numerical features (`age`, `annual_income`, `spending_score`).
- **Exploratory Data Analysis**: Summary statistics (`df.describe()`) and a scatter plot of Annual Income vs. Spending Score.
- **Preprocessing**: Feature standardization using `StandardScaler` prior to clustering.
- **Clustering**: `KMeans` (`n_clusters=3`, `n_init=10`, `random_state=42`) with cluster centroids inverse-transformed back to original units.
- **Cluster Selection & Evaluation**:
  - **Elbow Curve**: Inertia plotted across $K = 2\text{--}6$.
  - **Silhouette Analysis**: Silhouette scores computed across $K = 2\text{--}6$, peaking at $K = 3$ (`0.495`).
- **Segment Profiling**: Mean feature values per cluster and 2D cluster visualization with centroids.

## Tech Stack

- Python 3
- `numpy`
- `pandas`
- `matplotlib`
- `scikit-learn` (`StandardScaler`, `KMeans`, `silhouette_score`)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/UDAYNANNAKA/Customer-Segementation.git
   cd Customer-Segementation
   ```
2. Install the required packages:
   ```bash
   pip install numpy pandas matplotlib scikit-learn jupyter
   ```
3. Open and run `Untitled20.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.

## Project Structure

```text
Customer-Segementation/
├── README.md
└── Untitled20.ipynb
```
