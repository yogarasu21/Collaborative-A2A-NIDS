# Collaborative A2A Agent-Based Framework for Secure and Adaptive Network Intrusion Detection

## Overview

This repository presents the experimental implementation of a **Collaborative Agent-to-Agent (A2A) Framework for Secure and Adaptive Network Intrusion Detection**.

The project investigates how collaborative and machine learning-based approaches can be applied to network intrusion detection. The experimental framework evaluates multiple data-processing, oversampling, and classification strategies to improve the identification of malicious network traffic.

The repository includes experimental Jupyter notebooks, the dataset used for evaluation, a trained machine learning model, and a Django-based web deployment.

---

## Research Objective

Traditional Network Intrusion Detection Systems (NIDS) often face challenges such as:

* Highly imbalanced network traffic data
* Difficulty detecting minority attack classes
* High false-positive rates
* Limited adaptability to changing network behaviour

This project explores a collaborative agent-based approach to address these challenges. Multiple experimental configurations are evaluated to investigate the impact of different preprocessing, data-balancing, and machine learning techniques on intrusion detection performance.

---

## Key Features

* Machine learning-based network intrusion detection
* Collaborative Agent-to-Agent (A2A) framework
* Multiple experimental configurations
* ADASYN-based data balancing
* Extra Trees and Random Forest classification approaches
* Jupyter Notebook-based experimental workflow
* Trained intrusion detection model
* Django-based web deployment
* Included dataset for reproducibility

---

## Repository Structure

```text
Collaborative-A2A-NIDS/
│
├── CODE/
│   │
│   ├── M1.ipynb                 # Experiment 1
│   ├── M2.ipynb                 # Experiment 2
│   ├── M3 - ADA.ipynb           # ADASYN-based experiment
│   ├── M4 - ETC.ipynb           # Extra Trees Classifier experiment
│   ├── M5 - RFC.ipynb           # Random Forest Classifier experiment
│   │
│   ├── INTRUSION.csv            # Dataset
│   ├── INTRUSION.pkl            # Trained machine learning model
│   │
│   └── Deploy/
│       └── PROJECT/
│           ├── manage.py
│           ├── APP/
│           ├── PROJECT/
│           ├── templates/
│           └── static/
│
├── DOC/
│   ├── DOC.docx                  # Project documentation
│   └── PPT.pptx                  # Project presentation
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Experimental Workflow

The experimental work is organised into five primary notebooks.

### M1 – Initial Experiment

`M1.ipynb` contains the initial experimental workflow and serves as the foundation for the subsequent experiments.

### M2 – Experimental Development

`M2.ipynb` extends the experimental workflow and evaluates additional machine learning and data-processing approaches.

### M3 – ADASYN-Based Experiment

`M3 - ADA.ipynb` investigates the use of **ADASYN (Adaptive Synthetic Sampling)** to address class imbalance within the intrusion detection dataset.

### M4 – Extra Trees Classifier

`M4 - ETC.ipynb` evaluates the performance of an **Extra Trees Classifier** for network intrusion detection.

### M5 – Random Forest Classifier

`M5 - RFC.ipynb` evaluates a **Random Forest Classifier** and is used as part of the project's machine learning-based intrusion detection workflow.

---

## Dataset

The experimental dataset is included in this repository:

```text
CODE/INTRUSION.csv
```

Including the dataset allows users to reproduce the experimental workflow without requiring a separate download.

The dataset is used for preprocessing, model training, and experimental evaluation.

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yogarasu21/Collaborative-A2A-NIDS.git
```

Move into the project directory:

```bash
cd Collaborative-A2A-NIDS
```

### 2. Create a Virtual Environment

Python 3.11 is recommended.

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

#### Windows PowerShell

```powershell
.venv\Scripts\Activate.ps1
```

#### Windows Command Prompt

```cmd
.venv\Scripts\activate
```

#### macOS/Linux

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## Running the Experiments

Start Jupyter Notebook from the project directory:

```bash
jupyter notebook
```

Navigate to the `CODE` directory and open the experimental notebooks.

Recommended workflow:

```text
M1.ipynb
   ↓
M2.ipynb
   ↓
M3 - ADA.ipynb
   ↓
M4 - ETC.ipynb
   ↓
M5 - RFC.ipynb
```

Run the cells in each notebook sequentially according to the experimental configuration.

---

## Machine Learning Model

The trained intrusion detection model is located at:

```text
CODE/INTRUSION.pkl
```

The model is loaded using `joblib`.

### Important Compatibility Information

The model was serialized using a specific version of scikit-learn. Machine learning models serialized with `pickle` or `joblib` may not be compatible with different versions of scikit-learn.

To avoid compatibility issues, install the dependency versions specified in:

```text
requirements.txt
```

---

## Django Web Deployment

The repository includes a Django-based application for deploying the intrusion detection system.

Navigate to the Django project directory:

```bash
cd CODE/Deploy/PROJECT
```

Run the development server:

```bash
python manage.py runserver
```

The application will be available locally at:

```text
http://127.0.0.1:8000/
```

---

## Technologies Used

* **Python**
* **Jupyter Notebook**
* **scikit-learn**
* **imbalanced-learn**
* **NumPy**
* **Pandas**
* **SciPy**
* **Matplotlib**
* **Joblib**
* **Django**

---

## Reproducibility

To reproduce the experimental workflow:

1. Clone the repository.
2. Create a Python virtual environment.
3. Install the required dependencies.
4. Verify that `CODE/INTRUSION.csv` is available.
5. Start Jupyter Notebook.
6. Execute the experimental notebooks.
7. Review the generated experimental results.
8. Run the Django application to test the deployment.

---

## Documentation

Additional project materials are available in the `DOC` directory:

* `DOC.docx` – Detailed project documentation
* `PPT.pptx` – Project presentation

---

## Future Work

Potential future improvements include:

* Improving detection performance for minority attack classes
* Investigating additional class-balancing strategies
* Implementing adaptive reward mechanisms
* Extending the collaborative multi-agent framework
* Evaluating deep learning-based intrusion detection models
* Testing the framework using additional cybersecurity datasets
* Improving real-time intrusion detection capabilities

---

## Author

**Yogarasu Kumar**

Master's Student in Computer Science
University of Aizu, Japan

---

## Repository

**GitHub:** https://github.com/yogarasu21/Collaborative-A2A-NIDS

If you find this project useful, please consider giving the repository a star.
