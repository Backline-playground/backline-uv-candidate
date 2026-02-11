# BKLN Candidate (uv)

Test repository for Python projects using **uv** package manager with private packages from JFrog Artifactory.

**JFrog Registry**: https://backlineai.jfrog.io/artifactory/api/pypi/backline-playground-pypi-virtual/simple

## Purpose

This repository is used to test Backline's ability to:
- Work with Python projects using the uv package manager
- Access private packages from JFrog Artifactory
- Detect and remediate vulnerabilities in dependencies

## Files

- `pyproject.toml` - Project dependencies (includes vulnerable `urllib3==1.26.5`)
- `main.py` - Sample application using `backline-simple-logger`
- `vulnerabilities.csv` - Sample vulnerability report for testing CSV imports
- `backline_dependabot_csv_mapping_config.yaml` - Mapping configuration for CSV field mapping

## Setup

Set your JFrog credentials:

```bash
export UV_INDEX_JFROG_USERNAME=your-jfrog-username
export UV_INDEX_JFROG_PASSWORD=your-jfrog-api-key
```

## Install dependencies

```bash
uv sync
```

## Run

```bash
uv run python main.py
```
