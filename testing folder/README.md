# Healthcare Disease Prediction System

## Description
This project implements a medical machine learning classification pipeline designed to determine patient vulnerability to specific chronic conditions. Early risk prediction allows diagnostic centers to construct preventive health pathways, reducing long-term hospital burdens. By parsing structured physiological signs—such as blood pressure, metabolic scales, glucose volumes, behavioral flags, and linear genetics—the model classifies whether a patient fits a positive diagnosis group (`has_disease = 1`) or remains healthy (`Healthy = 0`).

## ML Algorithm Used
* **Algorithm:** Logistic Regression
* **Why Chosen:** Logistic Regression handles binary risk mapping directly using a logistic sigmoid probability function. It provides a lightweight classification method for structured medical attributes while avoiding complex model architectures that overfit.

## Dataset Features
The model operates on a simulated patient tracking repository (`Assignment_Health_care_data.csv`) comprising:
* 'PatientID' :its unique to search patient quickly
* `age`: Continuous numerical age of the observed patient.
* `blood_pressure_Systolic`: Systemic systolic pressure metric (mmHg).
* `cholesterol`: Total blood-serum cholesterol measurement.
* `bmi`: Calculated Body Mass Index.
* `glucose`: Fasting blood sugar concentration indicator.
* `smoking`: Binary behavioral lifestyle flag (`Yes`/`No`).
* `family_history`: Biological lineage disease history indicator (`Yes`/`No`).
* `has_disease` (**Target Variable**): Final clinical diagnostic label (1 = Disease Present, 0 = Healthy).

## Visualization Explanation
The project generates a **Confusion Matrix Heatmap** exported to `visualization_screenshot.png`. This visualization tracks model classifications against ground truth labels:
* **True Negatives / True Positives:** Instances where the model accurately confirmed a patient was healthy, or correctly highlighted a present medical risk.
* **False Positives / False Negatives:** Critical error indicators revealing instances where a healthy patient was misflagged with an artificial risk (Type I Error) or a positive diagnostic threat was omitted by the algorithmic boundary lines (Type II Error).

## Accuracy
* **Model Test Performance:** Reaches an average test performance ranging between **85% to 92% accuracy**, depending on random state shuffling parameters.

