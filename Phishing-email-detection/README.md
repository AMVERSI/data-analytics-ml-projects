## About the Project

Phishing emails are a major risk for both individuals and organizations.  
They are designed to trick people into sharing sensitive details or taking unsafe actions.  
Stopping these emails is essential for protecting personal and financial information.  

In recent years, **machine learning** has shown strong potential in helping identify and block such threats.  

The dataset used in this project contains the text of emails along with their type.  
This makes it possible to analyze the content and classify emails as either **phishing** or **safe** using machine learning techniques.  

The project is divided into two main sections:

- **Analytics and Visualization**  
  - Analysis of the phishing dataset.  
  - Visualization of the analyzed data.  

- **Machine Learning**  
  - Implementation of **Supervised Learning Classification Algorithms** on the dataset.  
  - Prediction of outcomes for each algorithm.  
  - Evaluation of accuracy scores to compare algorithm performance.  

The datasets used in these projects are sourced from [Kaggle](https://www.kaggle.com/datasets/subhajournal/phishingemails)
---

## Project Structure

```bash
data-analytics-ml-projects/
├── data-sets/
├── Phishing-email-detection/
│   ├── analytics-and-visualization/
│   │   └── analytics-and-visualization.ipynb
│   ├── main/
│   │   └── ML_workspace.ipynb
│   ├── ml_models/
│   │   ├── __pycache__/
│   │   ├── __init__.py
│   │   ├── knn_algorithm.py
│   │   └── logistic_regression_algorithm.py
│   ├── results/
│   │   ├── Bar_Chart.png
│   │   ├── Linear_graph.png
│   │   ├── Model_Accuracy_Score.png
│   │   ├── Pie_Chart.png
│   │   └── report.md
│   └── README.md
├── README.md
└── .gitignore
```
> In the above structure, each folder within the Phishing-email-detection/ directory contains a file with the corresponding code.

## Dependencies
This project requires the following Python modules:

- pandas: data analysis and manipulation

- matplotlib: data visualization

- scikit-learn (sklearn): machine learning algorithms and evaluation metrics

- SciPy: operations on sparse matrices (e.g., combining feature sets efficiently)


## How to run the project
1. Clone the repository

```
git clone https://github.com/your-username/data-analytics-ml-projects.git
cd data-analytics-ml-projects/Phishing-email-detection
```

2. Create and activate a virtual environment (recommended)

```
python -m venv venv
source venv/bin/activate      # On Linux/Mac
venv\Scripts\activate         # On Windows
```

3. Install dependencies

```
pip install -r requirements.txt


(If requirements.txt is not yet created, install the dependencies manually: pip install pandas matplotlib scikit-learn scipy.)

```

4. Run Jupyter Notebook

```
jupyter notebook
```

5. Open and run:
```
analytics-and-visualization/analytics-and-visualization.ipynb

main/ML_workspace.ipynb
```

6. Check results
```
Charts and accuracy metrics will be saved in the results/ folder.
```

## Results

The outputs of this project are saved in the results/ folder:

- Bar_Chart.png: shows the distribution of phishing and safe emails

- Pie_Chart.png: shows the percentage split between phishing and safe emails

- Linear_graph.png: compares the performance of the algorithms

- Model_Accuracy_Score.png: displays the accuracy scores for the models

- report.md: contains a written summary of the analysis and findings