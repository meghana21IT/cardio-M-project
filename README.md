# cardio-M-project

this are the outputs
❤️ Cardiovascular Disease Prediction using Machine Learning

🧠 Overview

Cardiovascular disease (CVD) is one of the leading causes of death globally, accounting for millions of fatalities each year. Early detection of individuals at risk can help in effective prevention and timely medical intervention.

This project applies machine learning algorithms to predict whether a person is likely to have a cardiovascular disease based on health indicators such as age, blood pressure, cholesterol, glucose, and lifestyle habits.


---

🚀 Project Workflow

Step 1: Importing Libraries

The project uses Python libraries like:

pandas, numpy → Data manipulation

matplotlib, seaborn → Visualization

scikit-learn → Machine learning algorithms and preprocessing

joblib → Saving the trained model


Step 2: Loading the Dataset

Dataset: cardio_train.csv (semicolon-separated)

Loaded and verified from the local directory (C:\Users\Meghana\Downloads)


Step 3: Data Preprocessing

Cleaned column names and converted age from days to years

Calculated BMI using weight / (height/100)^2

Removed outliers in blood pressure (ap_hi, ap_lo)

Checked for missing values


Step 4: Exploratory Data Analysis (EDA)

Visualized key relationships:

Distribution of target variable (cardio)

Age, BMI, Cholesterol, and Glucose impact on heart disease

Correlation heatmap to understand feature relationships


Step 5: Data Splitting & Scaling

Split data into 80% training and 20% testing sets

Standardized features using StandardScaler


Step 6: Model Training

Trained and compared multiple algorithms:

Model	Description

Logistic Regression	Linear baseline classifier
Decision Tree	Tree-based interpretable model
Random Forest	Ensemble of decision trees
K-Nearest Neighbors (KNN)	Instance-based learning
Support Vector Machine (SVM)	Non-linear classifier


Step 7: Model Evaluation

Evaluated each model on accuracy

Compared performance in a summary table

Identified Random Forest as the best performer


Step 8: Final Model Analysis

Generated classification report and confusion matrix for Random Forest

Achieved around 75% accuracy (typical performance on dataset)


Step 9: Model Saving

Saved the final trained model as:

cardio_rf_model.pkl



---

📊 Results Summary

Model	Accuracy

Random Forest	⭐ ~0.75
Logistic Regression	~0.72
Decision Tree	~0.70
SVM	~0.69
KNN	~0.67


✅ Best Model: Random Forest Classifier


---

🔍 Insights

Higher age, BMI, cholesterol, and glucose levels increase the risk of CVD.

Lifestyle factors such as smoking and low physical activity also correlate with heart disease.

Random Forest provided the best balance of accuracy and interpretability.



---

🧩 Technologies Used

Language: Python

Libraries:
numpy, pandas, matplotlib, seaborn,
scikit-learn, joblib

Environment: Jupyter Notebook / VS Code

Dataset: cardio_train.csv



---

💾 How to Run the Project

1. Clone or download this repository

git clone https://github.com/meghana21IT/cardiovascular-disease-prediction.git


2. Install required dependencies

pip install -r requirements.txt


3. Place the dataset (cardio_train.csv) in the working directory.


4. Run the script

python cardio_prediction.py


5. The trained model will be saved as cardio_rf_model.pkl.




---

📈 Future Improvements

Include deep learning models (ANN) for higher accuracy.

Deploy as a web application (Flask/Streamlit) for real-time prediction.

Add feature importance visualization for better interpretability.

Collect more diverse health data to improve generalization.



---

🏁 Conclusion

This project demonstrates the use of machine learning in healthcare analytics for early detection of cardiovascular diseases.
By leveraging patient health parameters, the system can assist doctors and individuals in identifying high-risk patients, promoting preventive care and timely intervention.


---

👨‍💻 Author

Meghana.A
🎓 B.Tech (INFORMATION TECHNOLOGY)
📘 Focus: Machine Learning, Data Science, and AI Applications

OUTPUTS=



![1M](https://github.com/user-attachments/assets/11228582-6b95-4432-abee-88b97f9d02b2)





![2M](https://github.com/user-attachments/assets/eaff746e-b970-4caa-b0e6-d65699b02964)





![3M](https://github.com/user-attachments/assets/4cac9848-0919-4e5a-ae71-5c151caa711d)





![4M](https://github.com/user-attachments/assets/9d1d388b-9329-4354-ae46-d5d243966b05)






![5M](https://github.com/user-attachments/assets/83769faa-cd84-4364-afa9-9ab43834425f)






![6M](https://github.com/user-attachments/assets/fc5bac51-e5a6-45f1-a92e-3baefa8a463f)






![7M](https://github.com/user-attachments/assets/7a3d4594-5d64-4f3e-927d-0e823225a6de)







![8M](https://github.com/user-attachments/assets/9ccbcd3d-9b20-4359-aead-c8176c3174ef)







![9M](https://github.com/user-attachments/assets/637ebb94-0433-4eb3-a948-82c22f4501ce)
















