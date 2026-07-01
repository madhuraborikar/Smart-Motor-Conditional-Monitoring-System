# Project Charter – Data Science (DS) Section

## Project Title

**Smart Motor Condition Monitoring System**

## Purpose

The Data Science (DS) module is responsible for transforming raw motor telemetry into actionable insights that enable real-time motor health monitoring, fault detection, and maintenance planning.

---

## Objectives

* Process sensor telemetry collected by the IoT module.
* Generate derived telemetry such as load percentage, efficiency, and motor health score.
* Detect abnormal operating conditions using rule-based logic.
* Support predictive maintenance through health assessment and alerts.
* Deliver processed data and predictions to the backend dashboard.

---

## Scope

### In Scope

The Data Science team will:

* Validate incoming sensor data.
* Clean and preprocess telemetry.
* Compute derived telemetry:
  * Load Percentage
  * Efficiency
  * Energy Consumption
  * Motor Health Score
  * Motor Status
  * Fault Detection
  * Temperature Zone
  * Alert Level
  * Maintenance Required
* Perform Exploratory Data Analysis (EDA).
* Engineer features for future machine learning models.
* Develop rule-based fault detection logic.
* Generate maintenance recommendations.
* Document datasets, features, and processing workflows.
* Maintain an ML Model Registry for model versioning and lifecycle management.
* Log and track machine learning experiments, configurations, and performance metrics.
* Implement Data Version Control (DVC) to manage dataset versions and ensure reproducible workflows.

### Out of Scope

The Data Science team is **not responsible** for:

* Sensor installation
* ESP32/Arduino programming
* Backend API development
* Frontend dashboard development
* Cloud deployment
* User authentication

---

## Inputs

Primary telemetry received from the IoT team:

* Temperature
* Humidity
* Current
* Voltage
* Power
* Vibration

---

## Outputs

The DS module will produce:

* Cleaned dataset
* Derived telemetry
* Motor Health Score
* Fault Detection Flag
* Alert Level
* Maintenance Recommendation
* EDA Report
* Feature Catalogue

---

## Success Criteria

* Correct processing of all telemetry data.
* Accurate generation of derived telemetry.
* Reliable fault detection.
* Complete documentation of the DS pipeline.
* Successful integration with backend services.

---

## Risks

* Missing sensor values
* Incorrect telemetry format
* Sensor calibration errors
* Delayed data delivery from IoT
* Insufficient data for future ML models
