# Hub Finder: Optimizing Last-Mile Logistics with ML

## 🚀 Project Overview
Hub Finder is a machine learning system designed to optimize urban logistics by identifying ideal locations for distribution hubs. Using **CLARANS clustering** for spatial optimization and **Decision Trees** for zone profiling, the system reduces delivery costs and urban congestion.

## 🧠 Methodology (The 8-Phase Lifecycle)
This project follows the complete ML lifecycle:
1. **Data Acquisition:** Integrated spatial data from OpenStreetMap via `osmnx`.
2. **Clustering:** Applied the **CLARANS** algorithm to partition delivery zones based on spatial density.
3. **Classification:** Utilized a **Decision Tree Classifier** to profile zones (e.g., High-Demand vs. Low-Efficiency).
4. **Evaluation:** Validated clusters using Silhouette scores and model accuracy metrics.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Scikit-learn (ML), OSMnx (Geospatial), Pandas (Data), Streamlit (Dashboard)
* **Algorithms:** CLARANS, Decision Tree (CART)

## 📈 Key Results
* Successfully mapped optimal "hubs" across city-specific delivery data.
* Provided a scalable framework applicable to any city with OpenStreetMap coverage.
