# Student Pass Predictions

Small demo notebook showing how to predict whether a student will pass an exam based on hours studied using logistic regression (scikit-learn + pandas).

## Files
- `student-pass-predictions.ipynb` — Jupyter notebook.
- `students.csv` — input data.

## Prediction usage notes
- The model is trained on a pandas DataFrame with a named column.
- The notebook prints both class and probability. Example output:
  `A student who studies 4.5 hours is predicted to: FAIL (p=0.54)`