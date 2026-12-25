# Vehicle CO2 Prediction — First Deep Learning Project

My first hands-on project while learning **Deep Learning**.

This notebook explores a vehicle dataset and builds the initial structure of a neural network using **Keras**. The project is a learning exercise focused on the early stages of a tabular regression workflow.

> **Status: Work in progress.** The current notebook covers data inspection, feature/target separation, a train-test split, model definition, and the beginning of model compilation. It does not yet train or evaluate the model.

## Dataset

Place the supplied dataset file, `co2.csv`, in the same folder as the notebook.

The dataset contains 500 rows and 4 columns:

| Column | Role |
|---|---|
| `engine` | Input feature |
| `cylandr` | Input feature (original column spelling) |
| `fuelcomb` | Input feature |
| `out1` | Target column; its exact meaning and unit are not specified in the notebook |

The notebook checks the dataset dimensions, data types, and missing values. The inspected dataset contains no missing values.

## Workflow

1. Load the CSV file with Pandas.
2. Inspect the first rows, shape, data types, and missing values.
3. Separate the input features (`X`) and target (`y`).
4. Split the data into training and testing sets (80/20) with `random_state=88`.
5. Define a Keras Sequential model:
   - Dense hidden layer with 1,026 units and ReLU activation.
   - Dense output layer with 1 unit.
6. Start configuring the model with the Adam optimizer.

## Tools and Libraries

- Python
- Pandas
- Scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

## Run the project

Install the dependencies:

```bash
pip install pandas scikit-learn tensorflow jupyter
```

Make sure `co2.csv` is next to the notebook, then launch Jupyter:

```bash
jupyter notebook
```

Open `vehicle-co2-prediction.ipynb` and run the cells in order.

## Current Limitations and Next Steps

This is an early learning-stage implementation, not a completed or validated prediction model. The `model.compile()` call is unfinished, and there is no model training or evaluation yet.

Planned improvements:
- Confirm the meaning and unit of the `out1` target.
- Complete model compilation with a suitable regression loss function.
- Train the network using `model.fit()`.
- Evaluate it on the test set with regression metrics.
- Compare predictions with actual values and improve the model where needed.

## Learning Goal

This repository documents my first steps in building neural networks for tabular regression. I will continue updating the project as I learn more about training, evaluation, and model improvement.
