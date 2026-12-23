## An Empirical Investigation of Quantum Advantage in Hybrid Quantum-Classical Machine Learning

## Overview

This project investigates the potential of **Quantum Machine Learning (QML)** to provide predictive, computational, or resource advantages over classical machine learning approaches.

The research focuses on breast cancer classification using the Wisconsin Diagnostic Breast Cancer (WDBC) dataset. It implements a hybrid quantum-classical neural network and compares its performance against classical machine learning models under controlled experimental conditions.

Rather than assuming that quantum models are superior, this project aims to experimentally evaluate whether quantum circuits provide measurable benefits and identify the conditions under which such benefits may occur.

The project uses **PennyLane, PyTorch, and Scikit-learn** to implement and evaluate quantum and classical learning models.

---

## Research Objectives

The primary objectives are:

1. Investigate whether hybrid quantum-classical models can achieve competitive predictive performance against classical machine learning models.
2. Evaluate the contribution of quantum entanglement to model performance.
3. Study the effects of quantum circuit depth and qubit count.
4. Investigate different quantum feature encoding strategies.
5. Compare training time, inference time, and computational resource requirements.
6. Examine the effects of simulated quantum noise on model performance.
7. Determine whether any observed quantum advantage is statistically significant and reproducible.

---

## Research Questions

The research is guided by the following questions:

- Does a Hybrid Quantum Neural Network outperform classical machine learning models on the selected classification task?
- Does quantum entanglement contribute to improved classification performance?
- How does increasing the number of qubits and circuit layers affect predictive performance?
- How does quantum feature encoding influence model behavior?
- Can quantum models offer resource or computational advantages?
- How robust are quantum models under simulated hardware noise?

---

## Dataset

This project uses the **Wisconsin Diagnostic Breast Cancer (WDBC)** dataset available through Scikit-learn.

Dataset characteristics:

| Property            | Description                        |
| ------------------- | ---------------------------------- |
| Dataset             | Wisconsin Diagnostic Breast Cancer |
| Total samples       | 569                                |
| Original features   | 30                                 |
| Classification type | Binary classification              |
| Classes             | Benign and Malignant               |
| Data type           | Numerical                          |
| Source              | Scikit-learn                       |

The target labels are transformed so that:

- `0` = Benign
- `1` = Malignant

The dataset contains numerical measurements extracted from digitized images of fine needle aspirate samples.

### Preprocessing Pipeline

The quantum model uses the following preprocessing steps:

1. Standardization using `StandardScaler`.
2. Dimensionality reduction using Principal Component Analysis (PCA).
3. Feature rescaling to the interval `[0, π]`.
4. Quantum angle embedding.

The PCA output dimension is determined by the number of qubits used in the quantum circuit.

All preprocessing transformations must be fitted using training data only to avoid data leakage.

---



### Initial Quantum Circuit Configuration

The current research implementation uses:

| Parameter        | Initial Configuration            |
| ---------------- | -------------------------------- |
| Qubits           | 4                                |
| Quantum layers   | 3                                |
| Embedding        | AngleEmbedding                   |
| Rotation axis    | Y                                |
| Entanglement     | StronglyEntanglingLayers         |
| Measurements     | Pauli expectation values         |
| Classical output | Linear layer                     |
| Optimizer        | Adam                             |
| Loss function    | Binary Cross Entropy with Logits |

The initial implementation is based on a quantum circuit simulated using PennyLane's `default.qubit` device.

These parameters form the baseline configuration and will be varied during the experimental investigation.

---

## Models for Comparison

The research will compare quantum models against classical machine learning approaches.

### Quantum Models

- Hybrid Quantum Neural Network (HybridQNN)
- Quantum-kernel Support Vector Machine

### Classical Models

- Logistic Regression
- RBF Support Vector Machine
- Random Forest
- Gradient Boosting
- Classical Multi-Layer Perceptron

The classical baselines will be evaluated using comparable data partitions and appropriately tuned hyperparameters.

---

## Research Experiments

The project is organized into five main experimental investigations.

### Experiment 1: Classical Benchmarking

Establish baseline performance using classical machine learning algorithms.

### Experiment 2: Quantum Circuit Ablation

Investigate the contribution of individual quantum circuit components.

Planned comparisons include:

- Original circuit.
- Circuit without entanglement.
- Different circuit depths.
- Different feature encoding strategies.

### Experiment 3: Quantum Scalability

Study how the following parameters affect performance and computational cost:

- Number of qubits.
- Number of quantum layers.
- Number of trainable parameters.
- Circuit depth.

### Experiment 4: Computational Resource Analysis

Compare quantum and classical models using:

- Training time.
- Inference time.
- Memory consumption.
- Parameter count.
- Circuit resource requirements.
- Total execution cost where measurable.

### Experiment 5: Quantum Noise Analysis

Investigate the effect of simulated quantum noise on model performance.

The experiments will compare ideal and noisy circuit execution under different noise levels.

---

## Evaluation Metrics

The following metrics will be used:

| Metric               | Purpose                              |
| -------------------- | ------------------------------------ |
| Accuracy             | Overall classification performance   |
| Precision            | Reliability of positive predictions  |
| Recall / Sensitivity | Identification of malignant cases    |
| Specificity          | Identification of benign cases       |
| F1-score             | Balance between precision and recall |
| ROC-AUC              | Classification discrimination        |
| PR-AUC               | Precision-recall performance         |
| Training time        | Computational cost                   |
| Inference time       | Prediction cost                      |

Statistical analysis will include repeated experiments, confidence intervals, and paired comparisons between models.

---

## Technologies Used

| Technology       | Purpose                                  |
| ---------------- | ---------------------------------------- |
| Python           | Main programming language                |
| PennyLane        | Quantum circuit implementation           |
| PyTorch          | Hybrid neural network and optimization   |
| Scikit-learn     | Dataset, preprocessing, and classical ML |
| NumPy            | Numerical computations                   |
| Matplotlib       | Data visualization                       |
| Jupyter Notebook | Experiment development                   |

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/quantum-advantage-research.git
```

### 2. Navigate to the project directory

```bash
cd quantum-advantage-research
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch the research notebook

```bash
jupyter notebook
```

Open the research notebook and execute the cells in order.

---



---

## Reproducibility

Reproducibility is an important part of this research.

The experiments aim to:

- Use fixed random seeds where appropriate.
- Maintain consistent dataset partitions.
- Fit preprocessing transformations only on training data.
- Record model configurations and hyperparameters.
- Save experimental metrics and visualizations.
- Repeat experiments across multiple random seeds.
- Keep the quantum and classical benchmarking procedures consistent.

Experimental results will be added to the repository as they become available.

---

## Current Research Status

**Initial implementation and research design**

- [x] Initial hybrid quantum-classical model implemented.
- [x] Quantum circuit implemented using PennyLane.
- [x] Classical preprocessing pipeline established.
- [x] Initial quantum-kernel SVM implemented.
- [x] Initial classical baseline comparisons implemented.
- [ ] Reproducible benchmarking framework.
- [ ] Expanded classical model comparisons.
- [ ] Quantum entanglement ablation study.
- [ ] Circuit scalability experiments.
- [ ] Quantum noise experiments.
- [ ] Statistical significance analysis.
- [ ] Final research evaluation.

This repository is an ongoing research project. The experimental results and conclusions will be updated as the investigation progresses.

---

## Important Research Considerations

A high-performing quantum model does not automatically demonstrate quantum advantage.

The use of a classical quantum simulator does not establish a computational speedup over classical hardware.

A convincing quantum advantage claim requires fair classical comparisons, reproducible experiments, resource accounting, and statistically supported evidence.

This project therefore treats quantum advantage as an open research question rather than an established result.

---

## Limitations and Disclaimer

This project is intended for academic research and educational experimentation.

The WDBC dataset is a research dataset and does not represent a complete clinical diagnostic environment.

The models developed here are not medical devices and must not be used for clinical diagnosis or treatment decisions.

The initial experiments use simulated quantum circuits. Results from simulation should not be interpreted as proof of practical quantum hardware advantage.

---

## Future Work

Potential future research directions include:

- Running selected circuits on real quantum hardware.
- Investigating hardware noise and measurement limitations.
- Exploring alternative quantum feature maps.
- Studying larger and more diverse datasets.
- Investigating quantum learning problems with theoretically motivated opportunities for quantum advantage.
- Evaluating resource scaling against optimized classical implementations.

---

## References and Further Reading

1. Research on the power of data in quantum machine learning.
2. Research on assessing claims of advantage in quantum machine learning.
3. Literature on quantum kernels and variational quantum circuits.
4. Research on quantum machine learning under NISQ hardware constraints.

Specific papers, DOI links, and citations will be added as the literature review is completed.

---

## Author

Milan  Javoor

Quantum Machine Learning | Hybrid Quantum-Classical Models | Cybersecurity | Deep learning 

---

## License

Milanjavoor/Quantum-ML-Cancer-Detector is licensed under the
MIT License
A short and simple permissive license with conditions only requiring preservation of copyright and license notices. Licensed works, modifications, and larger works may be distributed under different terms and without source code.

Number of qubits.

Number of quantum layers.

Number of trainable parameters.

Circuit depth.

Experiment 4: Computational Resource Analysis

Compare quantum and classical models using:

Training time.

Inference time.

Memory consumption.

Parameter count.

Circuit resource requirements.

Total execution cost where measurable.

Experiment 5: Quantum Noise Analysis

Investigate the effect of simulated quantum noise on model performance.

The experiments will compare ideal and noisy circuit execution under different noise levels.
