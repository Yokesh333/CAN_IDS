# CAN Bus Intrusion Detection System (CAN-IDS)

A machine learning and rule-based Intrusion Detection System (IDS) for Controller Area Network (CAN) bus systems. This project detects network anomalies, denial-of-service (DoS) attacks, fuzzy attacks, and gear spoofing attacks using a combination of feature engineering, rule-based thresholds, and machine learning models (Random Forest & Isolation Forest).

---

## 🚀 Features

- **Feature Engineering**: Extract frequency, sliding-window Shannon entropy, and payload analysis from raw CAN frames.
- **Rule-Based Detection**: Quick filtering of suspicious CAN IDs, abnormal message frequencies, and unusual Data Length Codes (DLC).
- **Machine Learning Classifiers**:
  - **Random Forest**: Supervised classifier for detecting specific attack signatures (DoS, Fuzzy, Gear Spoofing).
  - **Isolation Forest**: Unsupervised anomaly detection for novel/unknown network behavior.
- **Gradio Interactive Interface**: Run a localized GUI to upload CAN log files, run detection models, and visualize anomalies/performance metrics.

---

## 📁 Repository Structure

```text
├── CAN_IDS_Final.ipynb   # Main Jupyter Notebook containing the training & UI code
├── .gitignore            # Git exclusion rules (ignores heavy dataset files)
└── README.md             # Project documentation (this file)
```

---

## 🛠️ Prerequisites & Installation

### 1. Clone the Repository
```bash
git clone <your-repository-url>
cd CAN_IDS_P
```

### 2. Install Dependencies
Run the initial setup cell inside the Jupyter notebook, or install the packages manually using `pip`:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn joblib tqdm scipy gradio
```

### 3. Obtain the Datasets
To train and test the models, download the CAN IDS dataset files and place them inside a `CAN_dataset/` directory:
- `DoS_dataset.csv`
- `Fuzzy_dataset.csv`
- `gear_dataset.csv`
- `normal_run_data.txt`

*(Note: These dataset files are excluded from git tracking as they exceed the GitHub file size limits.)*

---

## 💻 How to Run

1. Open `CAN_IDS_Final.ipynb` in your Jupyter environment or Google Colab.
2. Run the cells sequentially to preprocess the raw data, extract statistical features, and train the classifiers.
3. Launch the **Gradio app** at the end of the notebook to interact with the model in your web browser.
