# Material Property Prediction and Analysis

## Project Overview
This project uses Machine Learning to predict material properties based on their elemental composition and chemical features.

The main objective is to explore how machine learning models can help estimate material properties and analyse patterns in materials science datasets.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Matminer

## Machine Learning Model
**Random Forest Regressor**

The model was trained to predict material properties using extracted material features.

## Model Performance

| Metric | Result |
|---|---:|
| MAE | 0.4375 eV |
| RMSE | 0.809 eV |
| R² Score | 0.6346 |

## Project Workflow
1. Dataset collection and loading
2. Data preprocessing
3. Feature extraction
4. Exploratory data analysis
5. Model training
6. Model evaluation
7. Feature importance analysis

## Project Files
- `material_project.ipynb` – Complete notebook and implementation.
- `material_project.zip` – Archived project files, model and results.

## Future Improvements
- Experiment with additional machine learning algorithms.
- Improve model performance through hyperparameter tuning.
- Explore additional material properties.
- Build an interactive prediction interface.

## Results and Visualizations

### 1. Model Performance
![Model Performance](images/model_performance.png)

### 2. Feature Importance
![Feature Importance](images/feature_importance_graph.png)

### 3. Actual vs Predicted Values
![Actual vs Predicted](images/actual_vs_predicted.png)

These visualizations help evaluate the Random Forest model's performance, identify influential material features, and compare predicted band gap values against actual values.

## Author
Meenakshi Kumari
