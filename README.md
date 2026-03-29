🧠 HACCP Early Warning & CCP Violation Detection System
📌 Overview

This project presents an AI-powered food safety monitoring system designed to enhance HACCP (Hazard Analysis and Critical Control Points) compliance in industrial pasteurization processes.

The system combines:

🔍 Anomaly Detection (Early Warning)
⚠️ Critical Control Point (CCP) Violation Detection
📊 Explainability using SHAP

to proactively identify risks before they become critical failures.

🎯 Objectives
Detect abnormal system behavior before CCP violations occur
Monitor critical parameters in real-time
Improve food safety and reduce operational risks
Provide explainable insights into anomalies


The model is trained on historical pasteurization process data, including:

Temperature readings
Pasteurization time
Flow rate
Pump speed
Pressure
Valve position
Derived deviation metrics
⚙️ Feature Engineering
🔴 CCP Features (Critical Control Points)

These directly affect food safety:

Holding_Tube_Temp
Pasteurization_Time_Sec
Temp_Deviation
Time_Deviation
🔵 Stability Features

Used to understand system behavior:

Flow_Rate_LPH
Valve_Position_Pct
Pump_Speed_RPM
Differential_Pressure
🤖 Model Architecture
1. Early Warning Model
Algorithm: Isolation Forest
Purpose: Detect abnormal patterns before CCP violations
Training Strategy:
Trained only on normal data
Excludes all CCP violations to learn baseline behavior
IsolationForest(
    contamination=0.005,
    n_estimators=300,
    random_state=42
)
2. HACCP Rule-Based Engine

Defines critical thresholds for:

Temperature
Time

Used to:

Detect true CCP violations
Classify events into:
⚠️ WARNING (early anomaly)
🚨 CRITICAL (CCP violation)
3. Explainability (SHAP)
Provides root cause analysis
Explains why a data point was flagged
Helps operators understand:
Which variable caused the issue
How severe the deviation is
🔄 System Workflow
Load and preprocess historical data
Define HACCP critical limits
Engineer deviation features
Train Isolation Forest on normal behavior
Monitor incoming data
Detect:
Early anomalies (WARNING)
CCP violations (CRITICAL)
Generate explainability insights
Export reports
📊 Outputs & Reports

The system generates three main reports:

📁 1. Full Event Log
Contains all detected events
File: HACCP_Full_Event_Log.csv
🚨 2. CCP Violations Report
Only critical safety breaches
File: HACCP_CCP_Deviation_Log.csv
⚠️ 3. Early Warning Report
Pre-failure anomalies
File: HACCP_Early_Warnings.csv
📈 Results & Performance
✅ Key Achievements
Successfully detects early anomalies before CCP violations
Reduces false alarms using:
Clean training data (normal-only)
Low contamination rate (0.5%)
Provides actionable insights, not just alerts
📊 System Behavior
WARNING alerts appear before failures occur
CRITICAL alerts triggered when:
Temperature or time exceeds HACCP limits
💡 Impact
Improves preventive decision-making
Enhances food safety compliance
Reduces downtime and product loss
🧪 Example Use Case
Scenario	System Response
Slight temperature drift	⚠️ WARNING
Significant deviation in pasteurization time	🚨 CRITICAL
Abnormal pressure pattern	⚠️ Early anomaly detected
🚀 Future Improvements
Real-time deployment (IoT integration)
Dashboard visualization (Streamlit / Power BI)
Deep learning models (LSTM for time-series)
Automated corrective action recommendations
🛠️ Tech Stack
Python 
Pandas & NumPy
Scikit-learn
SHAP
Matplotlib / Seaborn
👤 Author : Yusha Alhussein

Developed as part of an advanced AI project in:

Food Safety
Industrial Process Monitoring
Predictive Analytics
⭐ Final Note

This project goes beyond traditional monitoring systems by combining:

AI + HACCP + Explainability

to deliver a smart, proactive food safety solution.
