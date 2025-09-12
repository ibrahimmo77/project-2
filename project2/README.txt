# Diabetes Prediction Model  

This project aims to build an intelligent system that predicts whether a person is **Diabetic** or **Non-Diabetic** based on medical diagnostic measurements.  

The project follows the **Machine Learning workflow** end-to-end: data exploration → preparation → model training → prediction engine.  

---

## Project Phases  

### Phase 1: Data Exploration (EDA)  
- Analyzed the number of diabetic vs. non-diabetic patients.  
- Studied the relationship between **glucose levels** and the outcome.  
- Examined the role of **BMI** in diabetes.  
- Used summary statistics and visualizations (count plots, histograms, scatter plots) to identify patterns.  

### Phase 2: Data Preparation  
- **Standardized features** to ensure all variables are on the same scale.  
- Split the dataset into **Training** and **Testing** sets to evaluate generalization performance.  

### Phase 3: Model Building  
Tested multiple machine learning algorithms:  
- Logistic Regression (baseline).  
- Support Vector Machine (SVM).  
- Random Forest Classifier.  

Performed **Hyperparameter Tuning** using **GridSearchCV** to optimize model performance.  

### Phase 4: Prediction Engine  
- Built a function to take new patient data as input.  
- Returned an instant prediction: **Diabetic** or **Non-Diabetic**.  

---

## Results  
- The best-performing model: **[Insert best model here]**.  
- Evaluation metrics: Accuracy, Precision, Recall, F1-score.  
- Model performance was validated on the test set (unseen data).  

---

## Example Usage  

```python
# Example input data for a new patient
input_data = (4, 120, 70, 20, 80, 25.5, 0.2, 35)

# Convert input to numpy array
data_to_np_array = np.asarray(input_data).reshape(1, -1)

# Make prediction
prediction = grid_search.best_estimator_.predict(data_to_np_array)

if prediction[0] == 0:
    print("The person is NOT diabetic")
else:
    print("The person IS diabetic")
