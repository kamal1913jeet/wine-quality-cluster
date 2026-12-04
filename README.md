# 🍷 VinoCluster: K-Means Wine Profiling & Interactive Predictor

An interactive **unsupervised machine learning** project that groups wine samples by chemical composition using **K-Means clustering** and lets users test custom chemical profiles through a **Streamlit web app**.

Instead of predicting a supervised target label, the model discovers natural chemical groupings across **178 wine records and 13 numeric features** (`Alcohol`, `Malic_Acid`, `Flavanoids`, `Color_Intensity`, `Proline`, and more) and assigns any new input to its closest cluster centroid.

---

## ✨ Key Features

* **Feature Standardization (`StandardScaler`):** Normalizes all 13 chemical attributes so high-magnitude features like `Proline` do not overpower smaller-scale measurements.
* **Optimal Cluster Evaluation (`K = 2` to `8`):** Computes inertia (Elbow Method) and Silhouette Scores to evaluate cluster separation (highlighting **K = 3** on the Wine dataset).
* **Live User-Input Cluster Assignment:** Enter custom chemical values—or load quick presets—to predict the closest cluster, inspect distances to every cluster center, and see where the sample lands on a **2D PCA map**.
* **Cluster Profiles & Custom Scatter Explorer:** Compare average chemical traits across clusters and plot any pair of features side by side with PCA projections.

---

## 🗂️ Project Structure

```text
vino-cluster/
├── app.py                # Single-file Streamlit GUI, K-Means model & live predictor
├── wine-clustering.csv   # Wine chemical dataset (178 rows, 13 features)
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation
