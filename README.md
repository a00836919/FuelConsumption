## ⛽ Fuel Consumption Anomaly Detection Using Topological Data Analysis

This project was developed in collaboration with **SLB México** to identify anomalies in fuel consumption across oil wells using **Topological Data Analysis (TDA)** techniques.

We analyzed **48 months of operational fuel data** using a combination of **UMAP**, **t-SNE**, and the **Mapper algorithm**, and built a **Markov Chain model** to assess the probability of future outliers. The project was part of the course “Geometry and Topology for Data Science” at Tecnológico de Monterrey.

---

### 🎯 Objective

To identify **outlier wells** based on fuel consumption deviation (requested vs. dispatched liters), enabling SLB to prioritize site inspections, improve fuel logistics, and reduce waste.

---

### 🧠 Techniques Used

- **Dimensionality Reduction**:  
  - **UMAP** for preserving both global and local structure.  
  - **t-SNE** for fine-grained clustering.
  
- **TDA (Topological Data Analysis)**:  
  - Applied the **Mapper algorithm** to cluster wells and detect outliers.

- **Anomaly Detection**:  
  - Defined outliers as wells with deviation beyond the 90th percentile in both projections.

- **Markov Chain Modeling**:  
  - Built transition matrices for each well to predict future outlier probabilities.

---

### 📊 Data

- Operational fuel data from **over 700 wells**.
- Time span: **January 2020 to December 2023**.
- Features: Monthly deviation matrices (dispatched - requested fuel), normalized per well.
- Data preprocessing included **MinMax scaling** and standardization.

---

### 🔍 Results

- Identified **clusters with positive, neutral, and negative deviations**.
- Detected **over 150 unclustered wells** considered operational outliers.
- t-SNE generated **177 micro-clusters**; UMAP created **42 macro-clusters**.
- Detected seasonal overconsumption patterns, especially in **June 2022** and **early 2023**.
- Markov model showed **low precision** due to class imbalance, but helped estimate **risk trajectories** per well.

---

### 📈 Impact

- Provided SLB with **a graphical tool** to understand well behavior.
- Helped prioritize wells for **manual inspection** and **fuel audit**.
- Showcased **TDA's potential** in operational analytics and anomaly detection.

---

### 📂 Repo Structure

- `src/`: Scripts for dimensionality reduction and Mapper graph generation.
- `notebooks/`: Analysis and visualization notebooks.
- `report/`: Final report and figures used in the project.
- `data/`: (Not included) Contains sensitive SLB data — replaced with synthetic examples.

---

### 🔗 GitHub Repository

[🔍 Uso de Análisis Topológico para Optimizar el Consumo de Combustible](https://github.com/BraulioMtz/Uso-de-Analisis-Topologico-de-Datos-para-la-Optimizacion-de-Consumo-de-Combustibles)

---

### 👥 Team

- José Ignacio Polanco García  
- Ana Camila Saavedra Casillas  
- Braulio Miguel Martínez Jiménez  
- Iván Alejandro López Valenzuela  
- Santiago Juárez Roaro

---

### 📍 Course

**MA2007B: Geometry and Topology for Data Science**  
Tecnológico de Monterrey · Spring 2025

