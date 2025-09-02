# Report

The following report outlines the findings gathered during my analysis and visualization, as well as during training my model.  
The report has been divided into two sections:  
1. **Analysis and Visualization**  
2. **ML Model Training**  

---

## Analysis and Visualization

Based on the findings in my analysis, the total number of emails is **18,634**, out of which:  
- **11,322 emails (60.8%)** are categorized as **Safe**  
- **7,312 emails (39.2%)** are categorized as **Phishing**  

The above results have been visualized and attached in the report.  

![Bar Chart](Bar_Chart.png)  
![Pie Chart](Pie_Chart.png)  

---

## Machine Learning Report

This section of the report outlines:  
- The ML algorithm category used in training  
- Types of ML algorithms used in training  
- Findings based on different algorithms  

This project is centered on the implementation of a **Supervised Learning algorithm**, which belongs to one of the fundamental categories of Machine Learning.  

Supervised Learning refers to the process where models are trained using **labeled datasets**.  

- **Features (X):** Represent the input variables  
- **Labels (y):** Represent the expected outputs  

Since the correct output for each input is already known, the model learns by identifying patterns that map the features to their corresponding labels.  

---

### Subcategories of Supervised Learning

Supervised Learning algorithms are generally divided into two subcategories:  

- **Classification**  
  - Designed to predict distinct classes or labels.  
  - Example: Determining whether an email is *spam* or *not spam*.  

- **Regression**  
  - Used to predict continuous numerical values.  
  - Example: Estimating the *price of a house* based on features such as size, number of rooms, and location.  

---

### Application in This Project

In this project, the focus is placed on the **Classification** approach.  
The task involves predicting categories, specifically determining whether an email is classified as **Safe** or **Phishing**.  

The following Classification algorithms were applied and implemented:  
- **K-Nearest Neighbors (KNN)**  
- **Logistic Regression**  

---

## K-Nearest Neighbors (KNN)

**K-Nearest Neighbors** is an algorithm that finds the closest similar objects and makes a decision based on the majority.  

For example, imagine a student has just moved into a new house and wants to know who his neighbors are.  
He decides to check the 5 nearest houses (k = 5). Out of those 5 houses, 3 are owned by students and 2 by working professionals.  
Since the majority are students, he concludes that his neighbors are likely to be students.  

### How K-Nearest Neighbors Works
1. **Store the data** – Keep the dataset as reference points.  
2. **Choose k** – The number of neighbors to consider.  
3. **Measure distance** – Calculate how close the new data point is to others using a distance formula (commonly Euclidean distance).  
4. **Vote by majority** – Assign the new data point to the class most common among the nearest neighbors.  

### How This Relates to My Implementation

In my project (`ml-workspace.ipynb`), within the data and preprocessing section, I used the `train_test_split()` function to divide the dataset.  
It takes five important parameters:  

- **X:** Represents all features (inputs)  
- **y:** Represents all labels (outputs)  
- **test_size=0.2:** Splits the dataset so 20% is used for testing, while 80% is used for training  
- **random_state=42:** Ensures the split is always the same each time the code runs (reproducibility)  
- **shuffle=True:** Shuffles the data before splitting to avoid bias or overlapping  

After splitting, each test data point has its distance measured against the training data.  
The algorithm then assigns it to the majority class among its closest neighbors.  

---

## Logistic Regression

**Logistic Regression** is an algorithm that uses probabilities to classify data into different classes.  
The predicted outcomes are usually **binary** — meaning only two possible results.  
For example, Class A can be represented as `1` and Class B as `0`.  

- The two classes are separated by a regression line, also known as a **decision boundary**.  

For instance, imagine sorting emails into two categories: **Spam** and **Not Spam**.  
Logistic Regression predicts these categories as either `0` or `1` (Class A or B).  
Based on these predictions, the classes are separated by a decision line.  

### How Logistic Regression Works
1. **Store the data in the model.**  
2. **Classify using a sigmoid function.**  
   - The sigmoid function is a mathematical formula that outputs a value between `0` and `1`.  
3. **Apply a threshold.**  
   - If the probability `p >= 0.5` → predict Class 1 (Class A)  
   - If the probability `p < 0.5` → predict Class 0 (Class B)  

> Note: The threshold value (commonly 0.5) can be adjusted depending on the use case.  

### Another Real-World Example
Besides spam detection, Logistic Regression can also be used in customer analytics.  
For example, predicting whether a customer will **churn (leave a service)** or **stay**.  
Here, `1` could represent “Yes, churn” and `0` could represent “No, stay.”  

---

## Findings

- Based on the algorithms implemented in this project, the **Logistic Regression Algorithm** was found to be the best performing on the dataset.  

### How We Determined the Best Algorithm
To measure performance, the **`accuracy_score()`** function was used.  
This function evaluates how well an algorithm makes correct predictions on the dataset.  

### Results
- **K-Nearest Neighbors (KNN):** Achieved an accuracy of **0.4809** (approximately **48%**)  
- **Logistic Regression:** Achieved an accuracy of **0.9670** (approximately **97%**)  

### Interpretation
- KNN performed poorly because it becomes **slow and inefficient** when working with large datasets.  
- In this case, the dataset contained **18,000 rows**, which is too large for KNN to handle effectively.  
- Logistic Regression, on the other hand, was much more efficient and accurate, making it the better choice for this project.  

The above results have been visualized and attached in the report.

![Predictions](Accuracy_score_predictions.png)
![Linear Graph](Linear_graph.png)


---

