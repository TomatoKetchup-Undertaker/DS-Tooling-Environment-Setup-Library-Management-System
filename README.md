# Data Science Tooling Setup

Reproducible Python environment and regression smoke test for **Library Management System**. The project uses pandas, NumPy, SciPy, and scikit-learn.

## Setup and run

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python environment_demo.py
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1`.

## Test

```sh
python -m unittest discover -v
```

## Error handling and logs

`logging_runner.py` logs unexpected failures to the ignored `localforge.log` file and returns a clear nonzero exit code.

## Task configuration

The target scale and deterministic settings are recorded in [config.json](config.json).
