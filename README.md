## **Geospatial Clustering: Comparing DBSCAN and HDBSCAN**

### **Project Overview**

This project is a deep dive into **density-based clustering**—a set of unsupervised machine learning algorithms designed to find clusters of varying shapes and sizes in noisy, real-world data.  
The goal was to analyze the geographical locations of museums across Canada to identify naturally occurring 'hotspots' or clusters, without forcing the data into perfectly round groups (which K-Means would do).  
This notebook specifically compares **DBSCAN** (Density-Based Spatial Clustering of Applications with Noise) and its advanced successor, **HDBSCAN** (Hierarchical DBSCAN).

### 

### **Key Skills & Technical Depth**

This project is designed to show that I understand complex clustering techniques crucial for tasks like logistics, anomaly detection, and geospatial analysis:

* **Advanced Clustering:** Implemented and compared the results of DBSCAN and HDBSCAN.  
* **Geospatial Application:** Used real-world longitude and latitude data, a common use case for density models.  
* **Handling Noise:** Explicitly modeled 'noise' (outliers or isolated museums) rather than forcing every data point into a cluster.  
* **Hierarchical Clustering:** Showcased the power of HDBSCAN to detect clusters with **varying density**—a major improvement over fixed-density algorithms.  
* **Model Interpretation:** Demonstrated how the results (the final clustered map) differ between the two density models and interpreted the meaning of the clusters found.

### 

### **Tools Used**

* **Language:** Python  
* **Core Libraries:**  
  * pandas & numpy  
  * scikit-learn (for DBSCAN)  
  * HDBSCAN (a specialized library for the advanced hierarchical model)  
  * matplotlib (for visualization)

### 

### **Results & Key Takeaways**

The most important result is the difference between the two models:

* **DBSCAN:** Requires careful manual tuning of parameters (eps and min\_samples) and often struggles to find all clusters if densities vary across the map.  
* **HDBSCAN:** Automatically determines the appropriate density threshold, resulting in much more robust and accurate clusters. On this museum data, HDBSCAN proved superior at capturing both dense urban clusters (like Toronto or Montreal) and sparser regional groups.

### 

### **How to Run This Notebook**

1. **Clone the Repository:**  
   ```
   git clone https://github.com/zaidmaroof/MuseumCluster.git  
   cd https://github.com/zaidmaroof/MuseumCluster.git
   ```
2. **Install the necessary libraries:** The HDBSCAN library requires a separate install.  
   ```
   pip install-r requirements.txt
   ```
3. **Launch Jupyter:** Open the Museum\_Cluster\_DBSCAN\_HDBSCAN.ipynb file and run the cells.