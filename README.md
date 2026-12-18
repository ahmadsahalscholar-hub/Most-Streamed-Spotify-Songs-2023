# Most Streamed Spotify Songs 2023 — Clustering Analysis

This project explores and segments the most streamed songs on Spotify in 2023 using unsupervised Machine Learning (clustering) algorithms. By grouping tracks based on their audio features, popularity, and playlist/chart presence, this analysis uncovers distinct musical profiles and streaming patterns across four clustering approaches: **K-Means**, **Gaussian Mixture Models (GMM)**, **Agglomerative Clustering**, and **DBSCAN**.

---

## 📂 Repository Structure

* `Most_Streamed_Spotify_Songs_2023.ipynb` — Main Jupyter Notebook containing data cleaning, exploratory data analysis (EDA), feature scaling, clustering implementation, and cluster distribution comparison.
* `spotify-2023.csv` — Dataset containing the top streamed songs on Spotify in 2023 along with their audio attributes and chart metrics.
* `README.md` — Project documentation.

---

## 📊 About the Dataset

The dataset (`spotify-2023.csv`) comprises **953 songs** with attributes spanning streaming statistics, cross-platform presence, and musical characteristics:

* **Track Metadata:** `track_name`, `artist(s)_name`, `artist_count`, `released_year`, `released_month`, `released_day`.
* **Streaming & Chart Metrics:** `streams`, `in_spotify_playlists`, `in_spotify_charts`, `in_apple_playlists`, `in_apple_charts`, `in_deezer_playlists`, `in_deezer_charts`, `in_shazam_charts`.
* **Audio Features:** `bpm`, `key`, `mode`, `danceability_%`, `valence_%`, `energy_%`, `acousticness_%`, `instrumentalness_%`, `liveness_%`, `speechiness_%`.

---

## ⚙️ Workflow Pipeline

1. **Data Cleaning & Preprocessing**
   * Handling data type formatting (e.g., converting string-formatted numeric columns like `streams` and chart counts) and missing values.
   * Selecting relevant numerical audio and popularity features for clustering.
   * Feature scaling/standardization to ensure equal weight across variables with different scales.
2. **Clustering Modeling**
   * Implementing and comparing four distinct clustering algorithms:
     * **K-Means Clustering** (centroid-based partitioning, $k=5$)
     * **Gaussian Mixture Models (GMM)** (probabilistic soft clustering, 5 components)
     * **Agglomerative Clustering** (hierarchical bottom-up clustering, 5 clusters)
     * **DBSCAN** (density-based spatial clustering with noise detection)
3. **Cluster Distribution & Comparative Evaluation**
   * Analyzing sample allocation across clusters and evaluating density/noise behavior.

---

## 📈 Clustering Results & Distribution Summary

The table below summarizes the number of tracks assigned to each cluster (`0` to `4`) and noise points (`-1`) across all **953 songs**:

| Cluster Label | K-Means | GMM | Agglomerative | DBSCAN |
| :---: | :---: | :---: | :---: | :---: |
| **-1 (Noise)** | 0 | 0 | 0 | **691** |
| **0** | **358** | 262 | 255 | 127 |
| **1** | 170 | 183 | 239 | 19 |
| **2** | 236 | 40 | 15 | 106 |
| **3** | 18 | **281** | **339** | 10 |
| **4** | 171 | 187 | 105 | 0 |
| **Total Tracks** | **953** | **953** | **953** | **953** |

### Key Observations from Cluster Distributions

* **Partitioning vs. Density-Based Behavior:**
  * **K-Means**, **GMM**, and **Agglomerative Clustering** partition all 953 tracks into 5 distinct clusters (`0`–`4`) with zero noise points (`-1`).
  * **DBSCAN** classifies **691 tracks (~72.5%)** as noise (`-1`) and groups the remaining **262 tracks** into 4 dense clusters (`0`–`3`), highlighting that audio and streaming features in hit songs vary widely without strict high-density boundaries.
* **Cluster Balance Across Algorithms:**
  * **K-Means** distributes tracks relatively evenly across four major groups (`Cluster 0`: 358, `Cluster 2`: 236, `Cluster 4`: 171, `Cluster 1`: 170) alongside one small niche group (`Cluster 3`: 18).
  * **GMM** and **Agglomerative Clustering** exhibit similar structural patterns, forming three primary clusters (`0`, `1`, and `3`), one medium-sized cluster (`4`), and one compact niche cluster (`Cluster 2` with 40 and 15 tracks, respectively).

---

## 🚀 How to Run the Project

1. Clone this repository:
   ```bash
   git clone https://github.com/ahmadsahalscholar-hub/Most-Streamed-Spotify-Songs-2023
   ```
2. Install the required Python libraries:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```
3. Open and run all cells in `Most_Streamed_Spotify_Songs_2023.ipynb` using Jupyter Notebook or Google Colab.
