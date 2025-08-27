# Longitudinal ANTs Microservice

## Overview
This microservice wraps ANTs to compute within-subject templates, transforms, and Jacobian determinants. It supports asynchronous API requests and QC reports.

## Setup
Install dependencies using:

```bash
pip install -r requirements.txt
```

Run the development server with:

```bash
uvicorn app.main:app --reload
```

## Test Data
A sample dataset is provided in the `data` folder to help you get started with input formats. You can replace it with your own data.