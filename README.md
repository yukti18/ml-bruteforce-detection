# Brute-Force & Credential Abuse Detection using Machine Learning

## Overview
This project detects brute-force and credential abuse attacks by applying Machine Learning to Linux SSH authentication logs.  
It simulates real SOC workflows: log ingestion, feature engineering, anomaly detection, and alert generation.

## Data Source
- Linux SSH authentication logs (systemd journal)
- Failed and successful login attempts generated on a Kali Linux VM

## Feature Engineering
Authentication events were aggregated into **1-minute windows**, generating:
- Failed login count
- Successful login count
- Unique source IPs
- Failure ratio

These features model attacker behaviour rather than raw logs.

## Machine Learning
- **Model:** Isolation Forest (unsupervised anomaly detection)
- **Why:** No labelled attack data, rare-event detection
- **Output:** Anomaly score per time window

## Results
- Suspicious login windows flagged automatically
- Alerts generated with human-readable reasons
- Visualisation of brute-force spikes over time

## Tools & Technologies
- Python, Pandas, Scikit-learn, Matplotlib
- Linux (Kali), SSH logs
- Jupyter Notebook

## Key Skills Demonstrated
- SOC-style log analysis
- Cybersecurity-focused feature engineering
- Unsupervised ML for security detection
- Reproducible experimentation using virtual environments

## Future Improvements
- Extend to multi-user environments
- Add KQL/SIEM rule equivalents
- Deploy as a real-time detection pipeline

