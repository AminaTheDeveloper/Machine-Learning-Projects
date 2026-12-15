# Advertising Sales Prediction with Linear Regression

## Project overview

This project uses the Advertising dataset to explore how TV, Radio, and Newspaper advertising budgets relate to Sales. It applies multiple linear regression and evaluates the model on a held-out test set. A second experiment adds degree-2 polynomial and interaction features to see whether they improve the results.

## Project contents

```text
advertising-sales-prediction/
├── data/
│   └── .gitkeep
├── advertising_sales_prediction.ipynb
├── DATA_LICENSE.md
├── requirements.txt
├── .gitignore
└── README.md
```

## License

The dataset used in this project, **Advertising Dataset**, was obtained from Kaggle and is shared by **tawfikelmetwally** under the **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** license.

**Dataset source:** [Advertising Dataset – Kaggle](https://www.kaggle.com/datasets/tawfikelmetwally/advertising-dataset)
**Dataset license:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Please refer to the `DATA_LICENSE.md` file for the dataset's licensing information.
The dataset is used for educational and learning purposes. The original dataset creator is credited accordingly.

**Note:** The CC BY-SA 4.0 license applies to the dataset and applicable adaptations, not automatically to the Python code written for this project.

## Dataset

This project uses the [Advertising Dataset from Kaggle](https://www.kaggle.com/datasets/tawfikelmetwally/advertising-dataset).

The dataset contains advertising budgets for TV, Radio, and Newspaper, along with Sales.

**Dataset setup:**

1. Download and extract the dataset from Kaggle.
2. Place `Advertising.csv` inside the `data/` folder.
3. Run the notebook.

The dataset is not included in this repository. Users must download it separately.

The notebook also checks for `Advertising.csv` in the project root. It removes the exported `Unnamed: 0` index column if present.

## Setup

Python 3.10 or later is recommended.

1. Clone or download this repository.
2. Create and activate a virtual environment (recommended).
3. Install the required packages:

```bash
pip install -r requirements.txt
```

4. Download the dataset from Kaggle and place `Advertising.csv` in the `data/` folder.
5. Open the notebook in Jupyter Notebook or VS Code and run the cells from top to bottom.

## Analysis workflow

1. Import libraries and load the dataset.
2. Inspect the data and check for missing values and duplicates.
3. Remove the exported index column.
4. Explore distributions, scatter plots, and correlations.
5. Select the input features and target.
6. Split the data into training and testing sets (80:20).
7. Check multicollinearity using Variance Inflation Factor (VIF).
8. Train a baseline multiple linear regression model.
9. Predict Sales for the test set.
10. Compare actual and predicted values.
11. Evaluate with MAE, MSE, RMSE, and R-squared.
12. Plot predictions and residuals.
13. Create degree-2 polynomial and interaction features.
14. Train and evaluate a second model.
15. Compare both models on the same test set.

## Evaluation metrics

- **MAE:** Average absolute difference between actual and predicted values.
- **MSE:** Average squared prediction error.
- **RMSE:** Square root of MSE, expressed on the target's scale.
- **R-squared:** Proportion of variation in the target explained by the model on the evaluated data.

Accuracy, precision, recall, and F1-score are classification metrics, so they are not used for this continuous Sales prediction task.

## Notes

- The split uses `random_state=42` so the results can be reproduced.
- The polynomial transformer is fitted on the training features only, then applied to the test features.
- The polynomial-feature model is an experiment. It should only be preferred if its test-set metrics and residual analysis support that choice.
- The dataset is not included in this repository. Download it from the Kaggle source above and follow its usage terms.
