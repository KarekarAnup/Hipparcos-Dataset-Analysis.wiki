Welcome to the Hipparcos-Dataset-Analysis wiki!

# Hipparcos Dataset: Stellar Data Analysis Using Machine Learning

### Project Description:- 
#### Hipparcos Dataset: Stellar Data Analysis Using Machine Learning

This project involves comprehensive exploration and analysis of a dataset containing astronomical parameters for stars, with a focus on deriving meaningful insights and classifications using various machine learning techniques. The dataset includes key parameters such as visual magnitude (Vmag), parallax (Plx), right ascension (RAdeg), declination (DEdeg), proper motion in right ascension (pmRA), proper motion in declination (pmDE), B-V color index (B-V), and spectral type (SpType). The following key analyses and machine learning applications were performed:

### 1. Exploratory Data Analysis (EDA)
- **Distance Calculation**: The distance to each star was computed using the parallax angle with the formula \(d = \frac{1}{\text{Plx}}\), after converting Plx from milliarcseconds to arcseconds.
- **Absolute Magnitude**: Calculated using the formula \(M = Vmag + 5 \log_{10}(\text{Plx}) + 5\), providing a measure of the star's intrinsic brightness.
- **Proper Motion**: Combined proper motion in RA and DEC to calculate the total proper motion \(\mu = \sqrt{(\text{pmRA} \cdot \cos(\text{DEdeg}))^2 + (\text{pmDE})^2}\).
- **Tangential Velocity**: Computed using the formula \(v_t = 4.74 \times \frac{\mu}{\text{Plx}}\), where \(v_t\) is in km/s.
- **Hertzsprung-Russell Diagram**: Plotted using calculated absolute magnitudes and B-V color indices to visualize stellar properties.
- **Color Index and Temperature**: Analyzed the B-V color index to estimate the surface temperature of stars.
- **Spectral Classification**: Examined spectral types to categorize stars into main sequence, giants, dwarfs, etc.

### 2. Machine Learning Applications
#### Clustering Algorithms
- **K-Means Clustering**:
  - **Application**: Grouped stars with similar properties such as distance, proper motion, and color index to identify potential star clusters.
  - **Implementation**: Used `sklearn.cluster.KMeans` to perform clustering and visualized clusters in a 3D space of RA, DEC, and distance.
- **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**:
  - **Application**: Identified star associations or clusters in regions with high stellar density, especially effective in noisy datasets.
  - **Implementation**: Applied `sklearn.cluster.DBSCAN` to detect non-linear star clusters.

#### Classification Algorithms
- **Random Forest Classifier**:
  - **Application**: Classified stars into spectral classes using features like B-V color index, visual magnitude, and proper motion.
  - **Implementation**: Utilized `sklearn.ensemble.RandomForestClassifier` to build and train the classifier, evaluating performance with metrics such as accuracy, precision, and recall.
- **Support Vector Machines (SVM)**:
  - **Application**: Predicted the spectral type of stars, effective for both binary and multiclass classification tasks.
  - **Implementation**: Employed `sklearn.svm.SVC` to classify stars, optimizing with different kernels like linear, RBF, and polynomial.

#### Regression Algorithms
- **Linear Regression**:
  - **Application**: Predicted continuous variables such as distance based on visual magnitude and parallax.
  - **Implementation**: Trained a linear regression model using `sklearn.linear_model.LinearRegression`, evaluated with RMSE and R² metrics.

### Conclusion
The project successfully utilized a combination of exploratory data analysis and machine learning techniques to analyze stellar data. By calculating key astronomical parameters, clustering stars based on their properties, and classifying them into spectral types, the project provided deep insights into the characteristics and distributions of stars. These methods can be further extended to more complex datasets and refined with advanced machine learning techniques to enhance astronomical research and discoveries.