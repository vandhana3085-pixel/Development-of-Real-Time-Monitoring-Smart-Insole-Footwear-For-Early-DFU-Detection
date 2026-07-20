# Development-of-Real-Time-Monitoring-Smart-Insole-Footwear-For-Early-DFU-Detection
Diabetic Foot Ulcer (DFU) is one of the most serious complications of diabetes and can lead to severe infections, hospitalization, and even lower-limb amputation if not detected early. This project presents a **Smart Insole Footwear System** that continuously monitors plantar pressure and foot temperature in real time to identify early signs of DFU.

The system integrates wearable sensors, embedded systems, IoT, Machine Learning, and Explainable Artificial Intelligence (XAI) to provide an intelligent, portable, and low-cost healthcare solution for diabetic patients.

---

##  Objectives

- Develop a wearable smart insole for continuous foot monitoring.
- Monitor plantar pressure and foot temperature in real time.
- Detect abnormal pressure and temperature variations before ulcer formation.
- Predict DFU risk using Machine Learning.
- Improve prediction transparency using Explainable AI (SHAP).
- Enable wireless monitoring through Bluetooth/Wi-Fi.
- Provide a low-cost preventive healthcare solution.

---

##  Key Features

-  Real-time plantar pressure monitoring
-  Continuous foot temperature monitoring
-  ESP32-based embedded data acquisition
-  Bluetooth/Wi-Fi communication
-  Random Forest Machine Learning model
-  Explainable AI using SHAP
-  Real-time visualization of sensor data
-  Early DFU risk prediction and alerts
-  IoT-based remote healthcare monitoring
-  Portable, wearable, and energy-efficient design

---

##  Hardware Components

- ESP32 Microcontroller
- Force Sensitive Resistor (FSR) Sensors
- Temperature Sensors
- Analog-to-Digital Converter (ADC)
- Bluetooth/Wi-Fi Module
- Rechargeable Battery
- Charging Module
- Voltage Regulator
- Breadboard
- Smart Insole
- Connecting Wires

---

##  Software & Tools

- Arduino IDE
- Embedded C
- Python
- Scikit-learn
- SHAP
- NumPy
- Pandas
- Matplotlib
- Serial Plotter
- IoT Cloud Platform

---

##  System Architecture

```
Pressure Sensors
        │
Temperature Sensors
        │
        ▼
Signal Conditioning
        │
        ▼
ESP32 Microcontroller
        │
        ▼
Data Preprocessing
        │
        ▼
Feature Extraction
        │
        ▼
Random Forest Classifier
        │
        ▼
SHAP Explainable AI
        │
        ▼
Bluetooth / Wi-Fi
        │
        ▼
Mobile Application / Cloud Dashboard
```

---

##  Workflow

1. Pressure and temperature sensors collect foot data.
2. ESP32 acquires sensor values.
3. Analog signals are converted into digital values.
4. Data preprocessing removes noise.
5. Features are extracted.
6. Random Forest predicts DFU risk.
7. SHAP explains the prediction.
8. Results are transmitted wirelessly.
9. Users receive real-time monitoring and alerts.

---

##  Machine Learning

### Algorithm Used

Random Forest Classifier

### Why Random Forest?

- High prediction accuracy
- Handles nonlinear data efficiently
- Less prone to overfitting
- Suitable for embedded healthcare applications
- Fast prediction

---

## Explainable AI

SHAP (SHapley Additive exPlanations) is used to explain the Machine Learning predictions by identifying which pressure or temperature sensor contributed the most toward the predicted DFU risk.

This increases clinical trust and improves model transparency.

---

##  Sensor Placement

Pressure Sensors

- Heel
- Medial Arch
- Mid Foot
- Forefoot

Temperature Sensors

- Heel
- Arch
- Forefoot

---

##  Expected Outputs

- Plantar Pressure Distribution
- Foot Temperature Analysis
- DFU Risk Prediction
- Pressure Hotspots
- Temperature Hotspots
- Real-Time Monitoring Dashboard
- Alert Notifications

---

##  Applications

- Diabetic Foot Monitoring
- Remote Healthcare
- Smart Wearable Devices
- Preventive Healthcare
- Hospitals
- Clinics
- Home Healthcare
- IoT Healthcare Systems

---

##  Advantages

- Early detection of DFU
- Continuous real-time monitoring
- Portable and wearable
- Low-cost implementation
- Wireless communication
- Machine Learning-based prediction
- Explainable AI support
- User-friendly design
- Improved patient safety

---

##  Future Scope

- Mobile Application Development
- Cloud Database Integration
- Doctor Dashboard
- SMS/E-mail Alerts
- AI-Based Personalized Footwear Recommendation
- Mobile Health Monitoring
- Integration with Smart Hospitals
- Large-scale Clinical Validation
- Deep Learning Enhancement

---

##  Technologies Used

- Embedded Systems
- Internet of Things (IoT)
- Machine Learning
- Explainable Artificial Intelligence
- ESP32
- Arduino
- Python
- Bluetooth
- Wi-Fi

---

##  Project Team

**Department of Electronics and Communication Engineering**

**SJB Institute of Technology**


Team Members

- Vandhana B. S.
- Monisha S.
- Poorvika D.

---

## License

This project is developed for academic and research purposes. Feel free to use it for learning and educational purposes.

---

 If you found this project useful, don't forget to Star this repository!
