🎵 Music Recommendation Model

A Machine Learning project that predicts a user’s preferred music genre based on demographic features such as age and gender using a Decision Tree Classification algorithm.

Project Overview

This project demonstrates how Machine Learning can be used to identify music preferences based on user characteristics.

The model is trained using a music dataset containing user information and their corresponding preferred music genres. After training, it can predict the likely music genre for new user profiles.

Features

* Data loading and preprocessing using Pandas.
* Feature selection and target separation.
* Training and testing using an 80:20 split.
* Decision Tree Classification using Scikit-learn.
* Model evaluation using accuracy score.
* Predictions for new user profiles.
* Saving the trained model using Joblib.

Technologies Used

* Python – Programming language
* Pandas – Data manipulation
* Scikit-learn – Machine Learning
* Joblib – Model serialization
* Jupyter Notebook – Development environment

Machine Learning Workflow

1. Dataset Loading: Load the music dataset using Pandas.
2. Data Preparation: Separate input features (X) and target variable (y).
3. Train-Test Split: Divide the dataset into 80% training and 20% testing data.
4. Model Training: Train a Decision Tree Classifier.
5. Prediction: Predict music genres using new user profiles.
6. Evaluation: Measure model performance using accuracy score.
7. Model Saving: Export the trained model using Joblib.

Project Structure

Music-Recommendation-Model/
│
├── Music_Recommendation_Model.ipynb
├── music.csv
├── music-recommender.joblib
└── README.md

Installation and Setup

1. Clone the repository

git clone https://github.com/Anandakrishnna/Music-Recommendation-Model.git

2. Navigate to the project directory

cd Music-Recommendation-Model

3. Install the required libraries

pip install pandas scikit-learn joblib jupyter

4. Prepare the dataset

Place the music.csv dataset in the project directory.

The dataset should contain the following columns:

* age
* gender
* genre

5. Run the Jupyter Notebook

jupyter notebook

Open Music_Recommendation_Model.ipynb and execute the cells.

Model Evaluation

The model’s performance is evaluated using the accuracy score:

from sklearn.metrics import accuracy_score
score = accuracy_score(y_test, predictions)
print(f"Model Accuracy: {score * 100:.1f}%")

Sample Predictions

The model can predict music genres for new user profiles:

sample_predictions = model.predict(
    pd.DataFrame(
        [[21, 1], [22, 0]],
        columns=X.columns
    )
)
print("Predictions:", sample_predictions)

Saving the Model

The trained Decision Tree model is saved using Joblib:

import joblib
joblib.dump(model, 'music-recommender.joblib')

Learning Outcomes

Through this project, I explored:

* Fundamentals of supervised Machine Learning.
* Decision Tree Classification.
* Feature selection and target variables.
* Training and testing datasets.
* Model evaluation and accuracy.
* Making predictions using trained models.
* Saving and reusing Machine Learning models.


