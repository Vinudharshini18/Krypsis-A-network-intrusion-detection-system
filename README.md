# Krypsis-A-network-intrusion-detection-system
It is a federated learning based network intrusion detection system using custom communication protocols.

TEAM MEMBERS:
1.K.RITHIKA
2.S.PRADHANIYA
3.SATHYA.K
4.VINU DHARSHINI

# KRYPSIS

Krypsis is a federated network intrusion detection system that detects malicious network traffic across 10 routers without sharing raw traffic data.

The project uses **Federated Learning (FedAvg)** with a multilayer perceptron (MLP) model. Each router trains locally and shares only its model updates with the central server.

To secure these updates, Krypsis introduces a custom communication protocol featuring:
- **HMAC-SHA256** for message integrity and tamper detection.
- **Update fingerprinting** using random projections and layer norms.
- **Anomaly scoring** using norm, consensus, and historical scores.
- **Conformal thresholding** with global and Mondrian calibration.
- **Capped FedAvg and a second-check mechanism** to filter suspicious updates while rescuing legitimate ones.

### Results

- 99.93% federated accuracy across 10 routers.
- 105/105 tampered messages successfully rejected.
- 71.4% poisoned updates detected on FLNET2023.
- 99.3% poisoned updates detected on NSL-KDD.
- Only 0.67% additional communication overhead.
- Global thresholding performed comparably to Mondrian thresholding.

### Technologies

Python, TensorFlow, NumPy, Pandas, Scikit-learn, Matplotlib.

### Project Structure

- `src/` – Data preprocessing, client simulation, model training, federated learning, Krypsis protocol and experiments.
- `results/` – Experimental results in JSON format and generated figures.

