# Data-Driven-Smart-Irrigation
## Project Overview
This machine learning project predicts whether a water pump should be ON or OFF using soil moisture resistance, ambient temperature and atmospheric humidity.

## Problem Statement
Traditional irrigation methods can lead to unnecessary water usage. This project explores how machine learning can support automated irrigation decisions.

## Objectives
- Analyse soil and environmental sensor data.
- Predict water pump status.
- Implement Decision Tree and Random Forest classifiers.
- Compare model performance.
- Select a suitable model for the dataset.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Joblib

## Input Features
|Features|                    |Unit|
Soil Moisture Resistance       Ohm 
Ambient Temperature            °C 
Atmospheric Humidity            % 

## Target Variable
0 - Pump OFF
1 - Pump ON

## Project Workflow
1. Data preprocessing
2. Exploring datasets
3. Exploratory data analysis
4. Model training
5. Model evaluation
6. Pump status prediction
7. Model comparison
8. Model Testing

## Model Performance
| Metric | Decision Tree | Random Forest |
| Accuracy | 100% | 100% |
| Precision | 100% | 100% |
| Recall | 100% | 100% |
| F1-score | 100% | 100% |
| ROC-AUC | 1.00 | 1.00 |

## Feature Importance

| Feature |                    | Importance |

| Soil Moisture Resistance |     |98.91% |
| Ambient Temperature |          | 0.52% |
| Atmospheric Humidity |         | 0.56% |

## Final Model Selection
Decision Tree was selected because it achieved the same test accuracy as Random Forest while requiring only one split.

## Key Findings
- Soil moisture resistance was the most important feature.
- A resistance threshold of 500 Ohm separated the two pump statuses in the dataset.
- Both models achieved perfect test accuracy.
- A simple threshold rule also achieved 100% accuracy on the dataset.

## Sample Prediction
Input:
- Soil Resistance: 350 Ohm
- Temperature: 28°C
- Humidity: 60%

Output:
Water Pump is OFF

## Limitations
The dataset follows a clear resistance threshold. Perfect test accuracy does not guarantee real-world performance.

## Future Enhancements
- Real-time sensor integration
- Weather forecast integration
- Automatic pump control
- Testing with different soil types

## Dataset Source
https://data.mendeley.com/datasets/krsjvfvbsk/1

## Google Colab notebook
https://colab.research.google.com/drive/1a_5udmUJQyywmFEKVq6vHcYOzyvzjzUZ?authuser=1

## How to Run
1. Open the notebook in Google Colab.
2. Download and upload the dataset.
3. Run the cells in order.
4. Enter sensor values for prediction.
