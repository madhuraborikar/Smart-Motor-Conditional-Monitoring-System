# Machine Learning Model Objectives

## Objective

The objective of the Machine Learning (ML) module is to develop an intelligent system capable of monitoring motor health using sensor telemetry data. The model will analyze operational parameters and identify the current condition of the motor, enabling early fault detection, predictive maintenance, and improved operational reliability.

---

## Multi-Class Fault Classification

The primary objective of the model is to perform **multi-class classification**, where each motor instance is classified into one of the predefined operating conditions.

The target classes are:

- **Healthy** – The motor is operating under normal conditions without any detectable faults.
- **Bearing Fault** – Detects faults caused by damaged or worn bearings.
- **Imbalance** – Identifies uneven mass distribution or rotor imbalance affecting motor performance.
- **Misalignment** – Detects shaft or coupling misalignment that may lead to excessive vibration and reduced efficiency.

The model should accurately distinguish between these operating conditions using the available sensor telemetry.

---

## Anomaly Detection

In addition to fault classification, the system should perform **anomaly detection** to identify abnormal operating conditions that do not belong to any predefined fault category.

An anomaly may represent:

- Previously unseen fault patterns.
- Unexpected sensor behavior.
- Abnormal motor operating conditions.
- Sensor malfunction or corrupted data.

Whenever an anomaly is detected, the system should generate an alert for further inspection instead of assigning an incorrect fault label.

---

## Expected Inputs

The model will use sensor telemetry collected from the IoT module, including:

- Temperature
- Humidity
- Voltage
- Current
- Power
- Vibration

Additional engineered features may also be generated during the preprocessing stage to improve model performance.

---

## Expected Outputs

The machine learning model should generate the following outputs:

- Predicted motor condition
- Fault classification label
- Anomaly detection flag
- Confidence score *(if supported by the selected model)*
- Maintenance recommendation

---

## Performance Targets

The model will be evaluated using the following performance metrics:

| Metric | Target |
|----------|--------|
| F1-Score | ≥ 0.90 |
| Precision | ≥ 0.90 |
| Recall | ≥ 0.90 |
| Overall Accuracy | ≥ 90% |

The **F1-score** is selected as the primary evaluation metric because it provides a balanced measure of Precision and Recall, making it more appropriate than accuracy alone for datasets that may contain class imbalance.

---

## Success Criteria

The Machine Learning module will be considered successful if it:

- Correctly classifies motor operating conditions into the predefined fault categories.
- Detects unknown or abnormal operating conditions through anomaly detection.
- Achieves the target performance metrics on the validation and test datasets.
- Produces reliable predictions suitable for integration with the backend dashboard.
- Supports predictive maintenance by providing timely and accurate fault identification.

---

## Future Scope

As the project evolves, the Machine Learning module can be enhanced by:

- Incorporating additional fault categories.
- Supporting real-time inference on streaming sensor data.
- Exploring advanced machine learning and deep learning models.
- Improving anomaly detection using unsupervised or hybrid learning techniques.
- Continuously retraining models with newly collected operational data to improve prediction accuracy.

---

## Summary

The Machine Learning module aims to build a reliable and scalable fault diagnosis system capable of classifying known motor faults, detecting unknown anomalies, and supporting predictive maintenance through accurate, data-driven insights.