# Data Science Tool Mastery Project

**Author:** Manaswi Deshmukh
**Internship:** Yuva Intern - Data Science (Task 4)

## Objective
Demonstrate hands-on proficiency with the industry-standard data science tools through practical exercises, and present the work as a portfolio piece.

## Tools Covered
| Tool | What was practised |
|------|--------------------|
| NumPy | Arrays, statistics, matrix operations, boolean filtering |
| Pandas | Loading, inspecting, cleaning, filtering, sorting, grouping data |
| Matplotlib | Histogram and bar chart |
| Seaborn | Box plot, scatter plot, correlation heatmap |
| Scikit-learn | Train/test split, scaling, Logistic Regression, Random Forest, evaluation |

## Dataset
Wine dataset (178 samples, 13 chemical features, 3 wine classes), saved as `data/wine.csv`.

## Project Structure
```
data-science-tool-mastery/
|-- README.md
|-- requirements.txt
|-- tool_mastery.ipynb      # main notebook with all exercises and outputs
|-- data/
|   |-- wine.csv
|-- screenshots/            # saved chart outputs
```

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook tool_mastery.ipynb
```

## Key Results
- No missing values or duplicates in the dataset.
- Logistic Regression accuracy: **97.2%**
- Random Forest accuracy: **100%** on the test set (36 samples)
- Most useful features for predicting wine class include color intensity, flavanoids and proline.

## Conclusion
NumPy, Pandas, Matplotlib, Seaborn and Scikit-learn together cover the complete workflow: computing, cleaning, visualising and modelling data.
