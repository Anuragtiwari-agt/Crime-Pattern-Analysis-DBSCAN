<div align="center">

<!-- Animated Custom SVG Hero Banner -->
<img src="assets/hero-banner.svg" alt="Crime Analysis Using DBSCAN Animated Banner" width="100%"/>

<br/><br/>

<!-- Animated Typing Tagline -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3200&pause=1000&color=38BDF8&center=true&vCenter=true&multiline=false&width=780&lines=Detecting+Irregularly+Shaped+Crime+Hotspots+with+DBSCAN;Identifying+Spatial+Outliers+%26+Anomalies+Without+Predefined+K;City+of+London+Police+Crime+Records+(2021-07+to+2024-06)" alt="Typing SVG" />
</a>

<br/>

<!-- Badges -->
![Course](https://img.shields.io/badge/Course-Data%20Mining%20Techniques-6366f1?style=for-the-badge)
![Algorithm](https://img.shields.io/badge/Algorithm-DBSCAN-f43f5e?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-DBSCAN-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Matplotlib%20%26%20Seaborn-Visualization-0ea5e9?style=for-the-badge)

<br/>

**Presented by:** [Anurag Tiwari](https://github.com/Anuragtiwari-agt) & **Wagish Vatsa** &nbsp;|&nbsp; **Presented to:** Prof. Vandana Bhattacharjee

[Overview](#-introduction--problem-statement) • [Methodology](#-methodology) • [Explainer Video](#-sample-project-explainer-video) • [Hotspot GIF](#-live-hotspot-evolution) • [Visualizations](#-results--visualizations) • [Quick Start](#-quick-start)

</div>

---

## 🎯 Introduction & Problem Statement

Crime analysis is vital for **law enforcement and public safety**, helping agencies allocate patrol resources and plan preventive strategies effectively.

| Aspect | Summary |
| :--- | :--- |
| **📌 Introduction** | Crime mapping and spatial data mining uncover concealed patterns in urban incident records to support data-driven policing. |
| **⚠️ Problem** | Traditional crime mapping and centroid-based clustering (like K-Means) lack efficiency in detecting irregularly shaped hotspots and struggle with noisy, isolated outliers. |
| **💡 Solution** | **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** detects high-density crime zones of arbitrary shape while automatically flagging isolated incidents as noise/outliers. |

---

## 🔍 Literature Review & Why DBSCAN?

Data mining techniques are widely applied in crime pattern detection. **DBSCAN** is particularly effective for real-world geospatial crime datasets because:

- 🗺️ **Detects Irregularly Shaped Clusters** — Captures street-corridor, transit-hub, and commercial-zone crime patterns rather than forcing spherical clusters.
- 🚨 **Automatically Identifies Noise (Outliers)** — Separates isolated or anomalous incidents (`label = -1`) that may indicate emerging crime trends or reporting anomalies.
- 🔢 **No Predefined Cluster Count (`k`)** — Discovers the natural number of hotspots directly from spatial density (`ε` and `MinPts`).

<details>
<summary><b>📊 Comparison: DBSCAN vs. K-Means for Crime Analysis</b> (Click to expand)</summary>

| Criteria | DBSCAN | K-Means |
| :--- | :--- | :--- |
| **Cluster Shape** | Arbitrary / irregular shapes | Spherical / convex clusters |
| **Number of Clusters** | Automatically discovered from density | Must be predefined (`k`) |
| **Noise & Outlier Handling** | Explicitly labels sparse points as noise (`-1`) | Assigns every point to a cluster (distorts centroids) |
| **Suitability for Crime Hotspots** | High — matches dense street networks & hubs | Limited — sensitive to urban boundary shapes |

</details>

---

## ⚙️ Methodology

Following the project pipeline from the presentation:

```mermaid
flowchart LR
    A["📂 Data Collection<br/>45,822 Police Records<br/>(2021-07 → 2024-06)"] --> B["🧹 Data Preprocessing<br/>Clean Nulls & Scale<br/>(40,636 Clean Rows)"]
    B --> C["✂️ Stratified Split<br/>70% Train (28,445)<br/>30% Test (12,191)"]
    C --> D["🧭 DBSCAN Clustering<br/>ε = 0.010 | MinPts = 5<br/>Standardized Coords"]
    D --> E["📈 Evaluation & Visuals<br/>Silhouette: 0.95 / 0.90<br/>Hotspot & Outlier Maps"]

    style A fill:#0f172a,stroke:#38bdf8,color:#f8fafc
    style B fill:#0f172a,stroke:#818cf8,color:#f8fafc
    style C fill:#0f172a,stroke:#a78bfa,color:#f8fafc
    style D fill:#0f172a,stroke:#f43f5e,color:#f8fafc
    style E fill:#0f172a,stroke:#34d399,color:#f8fafc
```

### 1. Data Collection & Preprocessing
- **Source & Scope:** Public **City of London Police** records ([`merged_data.csv`](merged_data.csv)) containing **45,822 rows** across **13 columns** from `2021-07` to `2024-06` (36 months).
- **Key Features Used:** `Latitude`, `Longitude`, `Crime type`, `Outcome type`, `LSOA name`, and `Month`.
- **Cleaning Steps:**
  - Dropped records missing `Longitude` / `Latitude` (`3,277` rows) and removed the empty `Context` column.
  - Imputed missing `Crime type`, `Outcome type`, and `Last outcome category` values with `'Unknown'` and removed remaining null rows, leaving **40,636 cleaned records**.
  - Applied `train_test_split` (`70%` train = `28,445`, `30%` test = `12,191`, stratified by `Crime type`) and standardized spatial coordinates via `StandardScaler`.

### 2. DBSCAN Algorithm & Parameters
DBSCAN groups closely packed crime locations into dense clusters and marks points in sparse regions as outliers:

- **Epsilon (`ε = 0.010`):** Maximum neighborhood radius (in standardized coordinate space) around a point.
- **MinPts (`min_samples = 5`):** Minimum number of incidents required within `ε` to form a dense core region.
- **Tech Stack:** `pandas`, `NumPy`, `scikit-learn` (`DBSCAN`, `StandardScaler`, `silhouette_score`), `matplotlib`, `seaborn`, and `joblib`.

---

## 🎬 Sample Project Explainer Video

> A **61-second narrated walkthrough** covering the problem statement, live DBSCAN `ε`-neighborhood clustering simulation, dataset preprocessing (`45,822` → `40,636` rows), Silhouette evaluation (`0.95` / `0.90`), and future roadmap:

<div align="center">
  <a href="assets/project-explainer.mp4" title="Click to open the full 720p narrated MP4 explainer video">
    <img src="assets/project-explainer.gif" alt="Crime Pattern Analysis Using DBSCAN — Project Explainer Video Preview" width="88%"/>
  </a>
  <br/><br/>
  <a href="assets/project-explainer.mp4">
    <img src="https://img.shields.io/badge/▶%20Watch%20Full%20Narrated%20Video%20(720p%20MP4)-f43f5e?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch Full Narrated Video"/>
  </a>
</div>

---

## 🎞️ Live Hotspot Evolution

> Animated spatial progression generated directly from [`merged_data.csv`](merged_data.csv), illustrating how dense City of London crime hotspots (concentrated around **51.51° N, -0.10° W**) emerge alongside sparse outlier events (`-1`) across 2021–2024:

<div align="center">
  <img src="assets/dbscan-hotspots.gif" alt="DBSCAN Spatial Hotspot Evolution Animation" width="88%"/>
</div>

---

## 📊 Results & Visualizations

### Key Quantitative Highlights
- **Training Silhouette Score:** `0.9536` (`28,445` samples)
- **Test Silhouette Score:** `0.9002` (`12,191` samples, `5.10%` points flagged as noise `-1`)
- **Primary Hotspot Core:** Centered around coordinates **51.51° N, -0.10° W**, with **City of London 001F** recording the highest LSOA volume.
- **Dominant Crime & Outcome Categories:** *Other theft*, *Violence and sexual offences*, and *Theft from the person* lead reported crime categories; *Investigation complete; no suspect identified* is the most frequent outcome.

### Exploratory Data Analysis & Clustering Charts

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/crime_type_distribution.png" alt="Crime Type Distribution" width="100%"/>
      <br/><sub><b>Crime Type Distribution</b> — Theft & violent offences dominate</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/outcome_type_distribution.png" alt="Outcome Type Distribution" width="100%"/>
      <br/><sub><b>Outcome Type Distribution</b> — Unsolved cases form the largest share</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/top10_lsoa_crimes.png" alt="Top 10 LSOA Crimes" width="100%"/>
      <br/><sub><b>Top 10 LSOA Regions</b> — Concentration in City of London 001F</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/geospatial_crime_distribution.png" alt="Geospatial Distribution by Crime Type" width="100%"/>
      <br/><sub><b>Geospatial Spread by Crime Type</b> — Latitude vs. Longitude</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/dbscan_train_clusters.png" alt="DBSCAN Clustering on Training Data" width="100%"/>
      <br/><sub><b>DBSCAN Training Clusters</b> (Silhouette: <code>0.9536</code>)</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/dbscan_test_clusters.png" alt="DBSCAN Clustering on Test Data" width="100%"/>
      <br/><sub><b>DBSCAN Test Clusters</b> (Silhouette: <code>0.9002</code>)</sub>
    </td>
  </tr>
</table>

---

## ⚠️ Challenges & Limitations

From Slide 8 of the project presentation:

- **Data Quality Issues:** Missing and incomplete fields across police street and outcome records (`Crime ID`, `Outcome type`, `Crime type`, `Context`).
- **Parameter Sensitivity:** Selecting optimal `ε` and `MinPts` strongly affects cluster granularity and noise ratios.
- **Computational Complexity:** Neighborhood distance queries scale poorly on very large geospatial datasets without spatial indexing.
- **Spatial-Only Scope:** Focuses purely on spatial density without modeling temporal/seasonal trends.
- **Batch Processing:** Lacks live/real-time crime stream integration.

---

## 🚀 Future Enhancements

From Slide 9 of the project presentation:

- **🤖 Predictive Analysis:** Integrate supervised ML / time-series models to forecast crime surges from historical clusters.
- **⚡ Real-Time Data Integration:** Enable dynamic clustering over live incident feeds.
- **🖥️ Interactive Law Enforcement Dashboard:** Build interactive geospatial heatmaps (Folium / Kepler.gl / Streamlit) for patrol planning.
- **🔀 Hybrid Clustering Approach:** Combine DBSCAN (or HDBSCAN) with temporal clustering and Haversine metric tuning for multi-scale hotspot detection.

---

## 🏁 Conclusion

1. **Effective Hotspot & Outlier Detection:** DBSCAN successfully isolates dense urban crime hotspots and flags anomalous isolated incidents without requiring a predefined number of clusters.
2. **Actionable Crime Visualization:** Geospatial scatter plots and density maps translate raw police coordinates into intuitive intelligence for law enforcement resource allocation.
3. **Foundation for Smarter Policing:** Extending this spatial pipeline with temporal modeling and real-time dashboards can further strengthen proactive crime prevention strategies.

---

## 📁 Repository Structure

```text
Crime-Pattern-Analysis-DBSCAN/
├── assets/
│   ├── hero-banner.svg                     # Animated SVG hero banner
│   ├── footer-wave.svg                     # Animated SVG wave footer
│   ├── project-explainer.mp4               # 720p narrated project explainer video
│   ├── project-explainer.gif               # Animated inline walkthrough preview
│   ├── dbscan-hotspots.gif                 # Animated spatial hotspot evolution
│   ├── crime_type_distribution.png         # EDA: Crime type frequencies
│   ├── outcome_type_distribution.png       # EDA: Investigation outcomes
│   ├── top10_lsoa_crimes.png               # EDA: Top 10 LSOA hotspots
│   ├── geospatial_crime_distribution.png   # EDA: Lat/Lon scatter by crime type
│   ├── dbscan_train_clusters.png           # DBSCAN clusters on train split
│   └── dbscan_test_clusters.png            # DBSCAN clusters on test split
├── crime_pattern_detection_dbscan_model.ipynb  # Main Jupyter Notebook
├── merged_data.csv                         # City of London Police dataset (45,822 rows)
├── dbscan_model.pkl                        # Serialized scikit-learn DBSCAN artifact
├── Crime-Analysis-Using-DBSCAN.pptx        # Project presentation (11 slides)
├── Crime-Analysis-Using-DBSCAN.pdf         # Presentation PDF export
├── doc.docx                                # Detailed project report
├── doc.pdf                                 # Project report PDF export
├── vertopal.com_crime_pattern_detection_dbscan_model.pdf  # Notebook PDF export
├── .gitignore
└── README.md
```

---

## 🛠️ Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/Anuragtiwari-agt/Crime-Pattern-Analysis-DBSCAN.git
cd Crime-Pattern-Analysis-DBSCAN

# 2. Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn joblib jupyter

# 3. Launch the notebook
jupyter notebook crime_pattern_detection_dbscan_model.ipynb
```

> **Note:** Update the local file paths in Cells 3 and 31 of `crime_pattern_detection_dbscan_model.ipynb` to relative paths (`"merged_data.csv"` and `"dbscan_model.pkl"`) before re-running locally.

---

<div align="center">

[![Back to Top](https://img.shields.io/badge/⬆%20Back%20to%20Top-0f172a?style=for-the-badge)](#)
[![View Notebook](https://img.shields.io/badge/📓%20Open%20Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](crime_pattern_detection_dbscan_model.ipynb)
[![View Presentation](https://img.shields.io/badge/📊%20Presentation%20PPTX-D24726?style=for-the-badge&logo=microsoftpowerpoint&logoColor=white)](Crime-Analysis-Using-DBSCAN.pptx)
[![Watch Video](https://img.shields.io/badge/🎬%20Explainer%20MP4-38bdf8?style=for-the-badge)](assets/project-explainer.mp4)

<br/><br/>

<img src="assets/footer-wave.svg" alt="Crime Pattern Analysis Using DBSCAN Animated Footer" width="100%"/>

</div>
