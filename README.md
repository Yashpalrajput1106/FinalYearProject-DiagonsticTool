#  Smart Diagnostic Tool 

A deep learning–based **medical image analysis system** designed to assist in the detection of **Multiple Myeloma and Leukemia** from medical image data.

This project focuses on building a **practical ML pipeline** — from data preprocessing to model evaluation — rather than claiming clinical deployment readiness.

---

##  What This System Does

- Processes medical image datasets for blood cancer detection
- Applies deep learning (CNN-based) models for classification
- Evaluates model performance using standard ML metrics
- Generates interpretable outputs to support diagnostic analysis

Built as a **research and learning-oriented prototype**.

---

##  System Flow

Medical Image Dataset
->
Image Preprocessing
->
CNN Model Training
->
Model Evaluation
->
Prediction & Analysis


---

##  Key Features

-  **Disease Classification**  
  Uses a CNN-based deep learning model to classify medical images related to blood cancer conditions.

-  **Data Preprocessing Pipeline**  
  Applies normalization and noise reduction techniques to improve input data quality.

-  **Model Evaluation**  
  Evaluates performance using ROC curves, F1-scores, and confusion matrices.

-  **Result Analysis**  
  Enables comparison of predictions across disease categories to assess reliability.

---

##  Tech Stack

- **Language:** Python  
- **Deep Learning:** TensorFlow, Scikit-learn  
- **Computer Vision:** CNNs, image preprocessing techniques  
- **Data Handling:** Pandas, NumPy  
- **Evaluation Metrics:** ROC Curve, F1-score, Confusion Matrix  

---

##  Running the Project

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Vedhasri-K-P /smart-diagnostic-tool.git
cd smart-diagnostic-tool

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Prepare the Dataset

Place the medical image dataset inside the project directory

Ensure images are organized into class-based folders (as expected by the training script)

4️⃣ Run Model Training / Evaluation
python app.py

```

---
## Limitations

- This system is a research prototype, not a clinical diagnostic tool.

- Performance depends heavily on dataset quality and class balance.

- Model predictions should not be used for real-world medical decisions.

---

## Planned Improvements

- Improve generalization with data augmentation and hyperparameter tuning

- Add explainability techniques (e.g., heatmaps / Grad-CAM)

- Optimize inference speed for real-time use

- Integrate a simple web interface for result visualization

---

## Recognition

- Best Paper Presenter Award — Springer International Conference (SWSIoT-2025)

- Research paper: “Smart Diagnostic Tool for Multiple Myeloma and Leukemia Detection”
