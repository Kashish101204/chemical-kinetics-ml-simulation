# Chemical Kinetics Simulation using Modelling & Machine Learning

## Overview
This project demonstrates **data generation using scientific modelling and simulation** combined with **Machine Learning regression models** to predict chemical reaction behavior.

The objective is to simulate a **First-Order Chemical Reaction**, generate synthetic datasets, and compare multiple ML algorithms to determine the most accurate predictive model.

This project integrates:
- Chemical Kinetics
- Numerical Simulation
- Data Generation
- Machine Learning
- Model Evaluation

---

## Problem Statement
Real-world chemical datasets are often expensive and difficult to collect.  
This project solves that challenge by using **simulation-based data generation**, allowing:

- Unlimited dataset creation
- Controlled parameter variation
- Safe experimentation
- Cost-effective research workflow

---

## Simulation Model

### Reaction
**First-Order Reaction**

A → B

### Governing Equation
d[A]/dt = −k[A]

Where:
- **k** = Reaction Rate Constant  
- **[A]** = Concentration of Reactant A  
- **t** = Time  

---

## Parameters and Bounds

| Parameter | Description | Lower Bound | Upper Bound |
|---------|------------|------------|------------|
| k | Reaction Rate Constant | 0.1 | 2.0 |
| A₀ | Initial Concentration | 1 | 10 |
| t | Time | 0 | 10 |

---

## Workflow

1. Tool Selection – Python + SciPy ODE Solver  
2. Simulation – Solve differential equation numerically  
3. Random Parameter Generation  
4. Data Collection from 1000 Simulations  
5. Visualization of Reaction Curves  
6. Machine Learning Training  
7. Model Comparison and Evaluation  

---

## Technologies Used

- Python  
- NumPy  
- Pandas  
- SciPy  
- Scikit-Learn  
- Matplotlib  
- Google Colab  

---

## Simulation Output

Below is a sample concentration vs time curve generated from the simulator:

<img width="624" height="510" alt="image" src="https://github.com/user-attachments/assets/1d71f10a-c7bd-4c85-b6e1-5c32350e96fa" />


---

## Machine Learning Models Evaluated

- Linear Regression  
- Decision Tree Regressor  
- Random Forest Regressor  
- Gradient Boosting Regressor  
- Support Vector Regressor (SVR)  
- K-Nearest Neighbors (KNN)  

---

## Model Comparison Results

<img width="340" height="239" alt="image" src="https://github.com/user-attachments/assets/f03c0b4c-a4b7-4894-9aeb-2ea0ea4733df" />



---

## Best Performing Model
**Random Forest Regressor**

### Why Random Forest?
- Captures non-linear relationships effectively  
- Very high accuracy  
- Extremely low prediction error  
- Robust against overfitting  

---

## Key Insights

- Simulation enables **scalable and safe data generation**
- Ensemble ML models perform best on deterministic physical systems
- Combining modelling + ML resembles real scientific research pipelines

---

## How to Run the Project

1. Open the notebook in **Google Colab**
2. Install dependencies: pip install numpy pandas scikit-learn scipy matplotlib seaborn

3. Run all cells sequentially

---

## Future Improvements

- Multi-step reaction modelling  
- Temperature dependence using Arrhenius Equation  
- Noise injection for realistic datasets  
- Deep Learning approaches  
- Hyperparameter tuning  

---

## Author
**Kashish Gupta**

---

## License
This project is created for **Academic and Educational Purposes**.

---

## Conclusion
This project highlights the effectiveness of combining **Simulation + Data Science + Machine Learning** to solve scientific prediction problems and demonstrates how synthetic data generation can replace costly real-world experimentation.


