Music Data Classification

Project Overview

This project explores and compares three different learning approaches for binary classification using a music-related dataset.

The main objective is to investigate how feature selection, data standardization, and different learning algorithms affect classification performance.

Dataset

The dataset contains 79 observations and 55 input features, together with a binary target variable (Y).

The target variable was transformed into two classes:

* -1
* +1

The dataset was divided into training and testing sets to evaluate model performance on unseen observations.

Methodology

The project follows these main steps:

1. Data preparation and train-test splitting.
2. Feature selection using Pearson correlation.
3. Examination of feature correlations to reduce redundancy.
4. Feature standardization using StandardScaler.
5. Implementation and evaluation of three classification approaches.

Models Implemented

1. Linear Regression

Used as a baseline approach. Continuous predictions were converted into binary class labels using a threshold of zero.

2. Rosenblatt Perceptron

Implemented from scratch using a step activation function and an error-based weight update rule. Training was performed over 50 epochs, with classification errors recorded at each epoch.

3. Hebbian Learning

Implemented using a supervised Hebbian update rule based on the input features and their corresponding target labels.

Experimental Results

Model	Training Accuracy	Testing Accuracy
Linear Regression	84.13%	62.50%
Rosenblatt Perceptron	82.54%	62.50%
Hebbian Learning	80.95%	68.75%

Hebbian Learning achieved the highest testing accuracy in this experiment, correctly classifying 11 out of 16 test observations.

The results should be interpreted cautiously because of the small dataset and limited test sample size.

Visualizations and Evaluation

The notebook includes:

* Feature correlation analysis and heatmaps.
* Feature distribution histograms.
* Feature-target scatter plots.
* Training error progression across Perceptron epochs.
* Perceptron decision boundary visualization.
* Confusion matrices.
* Classification reports and accuracy comparisons.

Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open Music-data-classification.ipynb in Jupyter Notebook.
4. Run the notebook cells sequentially.

Conclusion

This project demonstrates the practical implementation and comparison of three learning approaches for binary classification. It highlights the importance of feature selection, model evaluation, and interpreting performance on unseen data.

The experiments also illustrate the limitations of different learning methods when working with a small dataset.
