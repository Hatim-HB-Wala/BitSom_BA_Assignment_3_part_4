BITSOM\_BA\_25111076



Student Performance Analysis

Overview



This assignment focuses on analyzing student performance data and applying basic machine learning techniques to predict whether a student will pass or fail. It demonstrates the use of data analysis, visualization, and predictive modeling using Python.



Project Description



In this project, I performed a detailed analysis of a student dataset using the pandas library. The key steps included:



Loading and exploring the dataset (shape, data types, and summary statistics)

Analyzing the distribution of students based on pass/fail outcomes

Calculating average marks for each subject

Identifying the student with the highest overall performance

Data Visualization



To gain better insights, I created multiple visualizations using matplotlib and seaborn:



Bar chart representing average scores across subjects

Histogram showing the distribution of mathematics marks

Scatter plot illustrating the relationship between study hours and average score

Box plot analyzing attendance patterns

Line plot comparing performance in mathematics and science



Seaborn was also used to enhance visualization quality and simplify certain plots.



Machine Learning Implementation



A Logistic Regression model was used to predict whether a student will pass or fail. The workflow included:



Selecting relevant features and defining the target variable

Splitting the dataset into training and testing sets

Scaling the data using StandardScaler

Training the logistic regression model

Evaluating model accuracy

Generating predictions on test data to assess model performance

Dataset



The dataset consists of student-related attributes such as subject marks, attendance, and study hours.

It is relatively small (15 records), so the model's predictive performance is limited, which is expected in such scenarios.



How to Run



Install the required libraries:



pip install pandas matplotlib seaborn scikit-learn



Open the Jupyter Notebook:



part4\_visualization\_ml.ipynb

Run all cells sequentially to view the analysis and results

Key Learnings

Practical understanding of data preprocessing and exploration

Experience with different types of data visualizations

Hands-on implementation of a basic machine learning pipeline

Understanding the limitations of small datasets in predictive modeling

Author



Hatim

