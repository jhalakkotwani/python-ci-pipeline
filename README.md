# Python CI Pipeline

A hands-on Python project demonstrating **Continuous Integration (CI)** using GitHub Actions and automated unit testing with `pytest`.

Whenever code is pushed to `main` or a pull request targets `main`, GitHub Actions starts a workflow on an Ubuntu runner, installs Python dependencies, and runs the automated tests.

## What this project demonstrates

- GitHub Actions workflow files and YAML configuration
- `push` and `pull_request` event triggers
- GitHub-hosted runners (`ubuntu-latest`)
- Jobs, steps, and reusable actions
- Checking out repository code
- Setting up a specific Python version
- Installing dependencies with `pip`
- Running automated tests with `pytest`
- Read-only workflow permissions

## Project structure

```text
python-ci-pipeline/
├── .github/
│   └── workflows/
│       └── python-ci.yml
├── src/
│   ├── __init__.py
│   └── math_operations.py
├── tests/
│   ├── __init__.py
│   └── test_operations.py
├── .gitignore
├── README.md
└── requirements.txt
```

## CI workflow

```mermaid
flowchart TD
    A[Push to main or PR targeting main] --> B[GitHub Actions trigger]
    B --> C[Start Ubuntu runner]
    C --> D[Checkout repository]
    D --> E[Set up Python 3.10]
    E --> F[Install dependencies]
    F --> G[Run pytest -v]
    G --> H{Tests pass?}
    H -->|Yes| I[Workflow succeeds]
    H -->|No| J[Workflow fails and displays test logs]
```

## Understanding the workflow file

The workflow is stored in `.github/workflows/python-ci.yml`. GitHub automatically discovers workflow YAML files inside `.github/workflows/`.

### 1. Workflow name

`name: Python CI` sets the workflow name displayed in the GitHub Actions tab.

### 2. Events that trigger the workflow

```yaml
on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
```

- `push` runs the workflow when commits are pushed to `main`.
- `pull_request` runs it for pull requests whose target branch is `main`.

### 3. Permissions

```yaml
permissions:
  contents: read
```

The workflow only needs to read repository contents to check out the code and run tests. It does not need write access.

### 4. Job and runner

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
```

`test` is the job identifier. `runs-on` selects the GitHub-hosted Ubuntu environment where the job runs.

### 5. Steps

The steps run in order:

1. `actions/checkout@v4` checks out the repository so the runner can access its files.
2. `actions/setup-python@v5` installs and selects Python 3.10.
3. The install step upgrades `pip` and installs packages from `requirements.txt`.
4. `pytest -v` discovers and runs the tests, displaying individual results.

### `uses` versus `run`

- `uses` calls a reusable GitHub Action, such as `actions/checkout`.
- `run` executes shell commands directly on the runner.

## Python code and tests

`src/math_operations.py` contains two functions:

- `add(a, b)` returns the sum of two values.
- `sub(a, b)` returns the first value minus the second.

`tests/test_operations.py` checks these functions using assertions. Pytest discovers test functions whose names start with `test_`.

## Run locally

Use Python 3.10 or a compatible newer version.

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\\Scripts\\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install dependencies and run tests:

```bash
python -m pip install -r requirements.txt
pytest -v
```

## View the workflow on GitHub

1. Open the repository's **Actions** tab.
2. Select the **Python CI** workflow.
3. Open a run to inspect its job, steps, logs, and test output.
4. Push another commit to `main`, or create a pull request targeting `main`, to trigger another run.

A successful run means all workflow steps completed. If a test fails, open the run and inspect the logs for the `Run tests` step.

## Scope and future improvements

This project currently demonstrates **Continuous Integration** through automated testing. It does not currently deploy an application or publish a package.

Possible extensions include:

- Add linting with Ruff or Flake8.
- Test multiple Python versions using a matrix strategy.
- Add code coverage reporting.
- Add a build-and-release workflow.
- Explore deployment as a separate Continuous Deployment (CD) exercise.

## Key takeaway

GitHub Actions can automatically test code on pushes and pull requests. This provides quick feedback and helps catch problems before changes are merged.
