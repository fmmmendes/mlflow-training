# MLflow Training Project

This project demonstrates how to use MLflow to manage and track machine learning experiments. It includes code for training a simple machine learning model, logging parameters, metrics, and artifacts using MLflow.

## Setup

## Run locally

```bash
mlflow server --port 5000
```

## Server a Model

```bash
mlflow models serve -m "models:/m-62378eb50bcf4ec7b28493d277215804" -p 5001 --env-manager local
```

execute a curl command to test the model serving

```bash
curl http://127.0.0.1:5001/invocations -H "Content-Type:application/json"  --data '{"inputs": [[4.6, 3.6, 1,0.2]]}'
```

```bash
curl http://127.0.0.1:5001/invocations -H "Content-Type:application/json"  --data '{"inputs": [[5.9, 3, 5.1, 1.8]]}'
```


# References

- https://mlflow.org/
- https://mlflow.org/docs/latest/genai/serving/