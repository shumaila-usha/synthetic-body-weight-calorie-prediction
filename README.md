# Synthetic Body Weight and Calorie Prediction

An educational machine learning project using fictional daily records to estimate calories eaten, total calories burned, and body weight seven days later.

## Dataset
- 30 fictional adults tracked for 60 days.
- 1,800 daily records.
- 1,590 records available for seven-day weight prediction.
- Generated using NumPy with random seed 42.
- All data and simulation rules are synthetic.

## Inputs
Age, height, current weight, food quantity, calories eaten, activity duration, and total calories burned.

Each model uses only its relevant input columns. Person ID and future weight are excluded from model inputs.

## Methods
- Checked missing values and duplicate person-date records.
- Created graphs of weight and calorie records.
- Separated people into 20 training, 5 validation, and 5 test people.
- Compared Linear Regression and Random Forest for weight prediction.
- Selected Linear Regression using validation MAE.
- Retrained final models on training and validation data.
- Evaluated on five unseen test people.

## Final Test Results

| Task | Model MAE | Baseline MAE |
|---|---:|---:|
| Calories eaten | 103.2 kcal | 214.7 kcal |
| Total calories burned | 168.0 kcal | 203.5 kcal |
| Weight seven days later | 0.188 kg | 0.205 kg |

MAE is the average absolute prediction error. Lower is better.

Calorie baselines predict the development-data mean.
The weight baseline predicts no change from current weight.

## Model Inputs
- Calorie intake: food quantity in grams.
- Calorie burn: age, height, weight, and activity duration.
- Future weight: all seven input features listed above.

The weight model uses recorded calorie values, not outputs from the calorie models. The models were evaluated separately.

## Files
- `Body_Weight_and_Calorie_Prediction.ipynb`: code, results, and graphs.
- `synthetic_body_weight_calories.csv`: generated daily records.
- `requirements.txt`: Python dependencies.

## How to Run
1. Install dependencies:
   `pip install -r requirements.txt`
2. Open the notebook in Jupyter.
3. Run its cells in order.

## Limitations
The results measure performance within an invented simulation.
They do not establish accuracy for real people.

Food quantity alone cannot describe real nutritional content.
The weight model showed only a small improvement over its baseline.

This project is for learning, not medical or dietary advice.

## Tools
Python, NumPy, pandas, Matplotlib, scikit-learn, and Jupyter Notebook.
