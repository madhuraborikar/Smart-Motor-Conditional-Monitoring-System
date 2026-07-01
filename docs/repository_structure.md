# Repository Structure Guide

## Why do we use different folders?

As projects grow, placing everything in one folder becomes difficult to manage. Different folders separate responsibilities, making the project easier to develop, debug, test, and maintain.

Benefits include:

* Better organization
* Easier collaboration among team members
* Reusable code
* Easier testing and debugging
* Scalable project structure
* Industry-standard development practice

---

# Repository Structure

## configs/

### Purpose

Stores configuration settings used throughout the project instead of hardcoding them in Python files.

### What it contains

* Dataset paths
* Model parameters
* Training configuration
* Threshold values
* API URLs
* Feature settings

### Why is it needed?

If a dataset path or model parameter changes, only the configuration file needs updating instead of modifying multiple Python files.

---

## docs/

### Purpose

Contains all project documentation.

### What it contains

* Architecture
* Workflow
* Dataset description
* Methodology
* Reports
* Meeting notes
* Project Charter
* RACI Matrix

### Why is it needed?

Documentation helps new team members understand the project without reading the source code.

---

## data/

### Purpose

Stores all datasets used by the project.

### What it contains

* Raw sensor data
* Processed datasets
* Sample datasets

### Why is it needed?

Separating datasets from source code keeps the repository clean and ensures the original data is preserved.

---

## notebooks/

### Purpose

Used for experimentation and research.

### What it contains

* Exploratory Data Analysis (EDA)
* Data cleaning experiments
* Feature engineering experiments
* Model comparison
* Visualizations

### Why is it needed?

Data scientists often test many different approaches before deciding on the final implementation.

A notebook allows interactive development where code, outputs, charts, and explanations appear together.

**Important:**
Notebook code is experimental and is not intended for production use.

---

## src/

### Purpose

Contains the final, reusable implementation of the project.

### What it contains

* Data preprocessing
* Feature engineering
* Model training
* Prediction logic
* Evaluation
* Visualization
* Utility functions

### Why is it needed?

After experimentation in notebooks, the finalized code is moved into `src`.

Unlike notebooks, code inside `src` is:

* Modular
* Reusable
* Easier to test
* Easier to maintain
* Used by APIs, automation scripts, and deployment

This folder represents the actual application.

---

## Why do both `notebooks` and `src` exist?

At first glance, they may appear to contain similar work, but they serve different purposes.

### notebooks

Think of notebooks as a **research laboratory**.

Developers and data scientists use notebooks to:

* Explore datasets
* Try different preprocessing techniques
* Compare machine learning algorithms
* Generate visualizations
* Experiment with ideas

The code changes frequently.

---

### src

Think of `src` as the **final product**.

Once an experiment succeeds, the useful code is rewritten as clean Python modules inside `src`.

This code is then reused by:

* Automation scripts
* Backend APIs
* Deployment services
* Other developers

---

## scripts/

### Purpose

Contains executable programs that automate project workflows.

### What it contains

Examples include:

* Data ingestion
* Data preprocessing
* Model training
* Prediction
* Real-time inference
* Sensor simulation
* Scheduled retraining

### Why is it needed?

Unlike `src`, scripts are designed to **run complete tasks**.

For example, instead of manually opening a notebook every minute to process incoming sensor data, a script can automatically:

1. Receive sensor data.
2. Clean it.
3. Generate features.
4. Load the trained model.
5. Predict motor health.
6. Save the results.

This enables real-time processing and automation.

---

## Why do both `src` and `scripts` exist?

Although both contain Python code, they have different responsibilities.

### src

Contains reusable building blocks.

Example:

* Clean data
* Train model
* Predict

These functions can be imported by any other Python file.

---

### scripts

Contains executable workflows.

A script imports functions from `src` and performs an end-to-end task.

For example:

```text
Receive Sensor Data
        ↓
Clean Data
        ↓
Generate Features
        ↓
Load Model
        ↓
Predict
        ↓
Save Prediction
```

The script coordinates the workflow, while `src` provides the reusable logic.

---

## models/

### Purpose

Stores trained machine learning models.

### What it contains

* Saved models
* Model checkpoints

### Why is it needed?

Training a model can take significant time. Saving the trained model allows it to be reused for prediction without retraining.

---

## tests/

### Purpose

Stores automated tests.

### What it contains

* Unit tests
* Integration tests
* Validation tests

### Why is it needed?

Testing ensures that changes do not accidentally break existing functionality.

---

## outputs/

### Purpose

Stores files generated after running the project.

### What it contains

* Reports
* Figures
* Predictions
* Evaluation results

### Why is it needed?

Generated outputs are kept separate from source code and datasets.

---

# Complete Development Workflow

```text
IoT Sensors
      │
      ▼
data/raw/
      │
      ▼
notebooks/
(Research & Experimentation)
      │
      ▼
src/
(Final Reusable Code)
      │
      ▼
models/
(Save Trained Model)
      │
      ▼
scripts/
(Automation & Real-Time Processing)
      │
      ▼
outputs/
(Predictions, Reports & Visualizations)
```

---

# Summary

| Folder    | Main Responsibility           |
| --------- | ----------------------------- |
| configs   | Project configuration         |
| docs      | Documentation                 |
| data      | Datasets                      |
| notebooks | Research and experimentation  |
| src       | Final reusable project code   |
| scripts   | Automation and execution      |
| models    | Saved machine learning models |
| tests     | Testing and validation        |
| outputs   | Generated results             |
