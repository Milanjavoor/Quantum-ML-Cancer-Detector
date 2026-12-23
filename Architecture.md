Proposed Model Architecture

Hybrid Quantum Neural Network

The primary model combines classical preprocessing, a parameterized quantum circuit, and a classical output layer.

Architecture:

Original Dataset
       |
       v
  30 Features
       |
       v
 StandardScaler
       |
       v
      PCA
       |
       v
  Angle Encoding
       |
       v
 Quantum Circuit
       |
       v
 Quantum Measurements
       |
       v
 Classical Linear Layer
       |
       v
 Binary Classification
