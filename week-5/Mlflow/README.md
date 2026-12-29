# MLflow

Work within this repo is for education purposes around an MLflow–MLOps project.

**Project:** Wine Classification using Random Forest  
**Author:** Osama  
**Tools:** Python, scikit-learn, MLflow 3.19.0, DagsHub

---

## Setup

```bash
pip install mlflow dagshub scikit-learn matplotlib seaborn
```

Start the local MLflow server:

```bash
mlflow ui
```

Open http://127.0.0.1:5000 in the browser.

## Tracking code (example)

```python
import mlflow

mlflow.set_tracking_uri("http://127.0.0.1:5000")
mlflow.set_experiment("custom-exp-code")

with mlflow.start_run():
    # train the model here and compute accuracy
    mlflow.log_params({"max_depth": max_depth, "n_estimators": n_estimators})
    mlflow.log_metric("accuracy", accuracy)
    mlflow.log_artifact("Confusion-matrix.png")
    mlflow.log_artifact(__file__)
    mlflow.set_tags({"Author": "Osama", "Project": "Wine Classification"})
    mlflow.sklearn.log_model(rf, name="Random-Forest-Model")
```

To log to DagsHub instead of the local server, replace the `set_tracking_uri` line with:

```python
import dagshub

dagshub.init(
    repo_owner="osamashabih6960",
    repo_name="Individual-Technical-Learning-Plan-Osama-Shabih-",
    mlflow=True,
)
```

---

## Step 1: View training runs

The `custom-exp-code` experiment shows three finished runs. Two of them logged a `Random-Forest-Model`.

![MLflow training runs](images/01-mlflow-runs.png)

## Step 2: Check run overview

Run `kindly-wasp-490` records the metrics, parameters and tags.

| Item | Value |
|---|---|
| accuracy | 0.8889 |
| max_depth | 10 |
| n_estimators | 5 |

![Run overview](images/02-run-overview.png)

## Step 3: Check run details

The run also stores its source file (`mlflow-file1.py`), Git commit (`93d84e6`), run ID and duration.

![Run details](images/03-run-details.png)

## Step 4: Inspect artifacts

The **Artifacts** tab holds the confusion matrix and the source code. The model classified 24 of 27 test samples correctly.

![Confusion matrix](images/04-confusion-matrix.png)

## Step 5: Track experiments on DagsHub

Run `mysterious-mule-80` was logged remotely with `max_depth = 8` and reached an accuracy of **0.9444**.

![DagsHub run](images/05-dagshub-run.png)

## Step 6: Compare multiple runs

DagsHub lists 15 experiments. Among the visible runs, the highest accuracy is about **0.958**.

![DagsHub experiments](images/06-dagshub-experiments.png)

## Step 7: Repository structure

```text
week-5/Mlflow/
├── mlartifacts/
├── mlruns/
├── src/
├── Confusion-matrix.png
├── mlflow-autolog.txt
├── mlflow-basics.txt
├── mlflow.db
└── rough.py
```

![Repository structure](images/07-repo-structure.png)
