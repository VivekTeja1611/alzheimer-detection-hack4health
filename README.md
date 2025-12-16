# Alzheimer Disease Detection
This Project is focused on Detection of Alzheimer's By Training Deep Learning Models

## Overview

I have trained Two Deeplearning models based on different Datasets

1.Dataset Given by Hack4Health Alzheimer's Hacthon MRI scans,
  This only uses MRI scans to train the model achieving 98.83% .

2.oasis  MRI dataset+clinical dataset
  This is a multimodel which combining the clinical features with clinical features
  acheiving a per-slice accuracy of 78.18% with ROC_AUC  0.8506 and a per-patient accuracy 81.13% with ROC_AUC 0.8281

These models are trained inorder to Help who cannot undergo diagnosis under Expensive Specialists  ,
To help in detecting early-stage disease.
Rural areas limited access for apposintment with Specialist neurologists who are mostly present in big cities.


## Datasets

### Competition Dataset
- **Source:** Hack4Health AI for Alzheimer's Challenge
- **Size:** 5,120 MRI brain scans
- **Task:** 4-class classification (disease severity stages)
- **Challenge:** Severe class imbalance (Class 1: only 49 samples)
- **Split:** 85% train, 15% validation 

### OASIS-1 Dataset (Research Extension)
- **Source:** Open Access Series of Imaging Studies
- **Size:** 347 patients with MRI + clinical data
- **Task:** Binary classification (Healthy vs Impaired)
- **Features:** MRI scans + 6 clinical measurements
- **Split:** Patient-level (70/15/15) to prevent data leakage
- **Innovation:** Multimodal fusion of MRI scans and Clinical features

---

## Repository Structure
alzheimer-detection-hack4health/
│
├── README.md                          
├── requirements.txt                   
│
├── notebooks/
│   ├── competition_model.ipynb       
│   └── oasis_multimodal.ipynb        
│
├── results/
│   ├── confusion_matrix_competition.png
│   ├── training_curves_competition.png
│   ├── confusion_matrix_oasis.png
│   └── training_curves_oasis.png
│
└── SUMMARY.pdf               


## Quick Start

## Installation & Setup

### Step 1: Clone the Repository
```bash
# Clone the repository
git clone https://github.com/VivekTeja1611/alzheimer-detection-hack4health.git

# Navigate to project directory
cd alzheimer-detection-hack4health

### Step 2: Create Virtual Environment

**On Linux/Mac:**
```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate
```

**On Windows:**
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
venv\Scripts\activate
```

### Step 3: Install Dependencies
```bash
# Upgrade pip
pip install --upgrade pip

# Install required packages
pip install -r requirements.txt
```
---

## Dataset Setup

### Hack4Health hacthon Dataset
```
Place your data files in the project root or update paths in notebook:
- train.parquet
- test.parquet 
```

### OASIS Dataset
```
I had combined the oasis-1 MRI scans and clinical features into parquet format 
(cannot give the dataset due to data privacy )
Kindly Requested to find the dataset at  https://sites.wustl.edu/oasisbrains/home/oasis-1/
```
---

## Expected Output


**Competition Model:**
- Validation Accuracy:98.7%
- Test Accuracy:98.83%
- Model saved as `best_model.pth`

**OASIS Model:**
- Patient-level test Accuracy: ~81.13%
- Model saved as `best_model_oasis.pth`

---

## Key Findings

### Unimodel

- **Simple Training Performed better**  
  As mentioned earlier, the Hackathon dataset has only **49 samples of class 1**. Due to this class imbalance, class-weighted loss functions were experimented with, but they **reduced the model accuracy** compared to simply training the model without class weighting.

- **Architecture**  
  EfficientNet-B0, with approximately **5M parameters**, performed better than ResNet18, which has more parameters. This highlights that **well-scaled architectures** can outperform larger models when designed efficiently.

- **Performance of Class-1 under data scarcity**  
  The **precision for class 1 reached 100%** despite the limited number of samples, indicating that the model was successful in extracting **meaningful and discriminative features**.

---

### Multimodal Model

- **Dataset characteristics**  
  Data from **347 patients** was available, with **~15 MRI slices per patient**.

- **Multimodal learning**  
  The multimodal model combined **MRI scans and clinical features**, achieving a **per-patient accuracy of 81.13%**.

- **Per-patient evaluation**  
  Per-slice evaluation does not fully capture disease-level patterns. **Aggregating predictions across multiple slices** improves robustness, emphasizing the importance of **per-patient evaluation** over per-slice metrics.

    

## Technical Details

### Dataset
- **Hack4Health:** 5,120 MRI scans, 4 Alzheimer’s stages. Severe class imbalance (Class 1: 49 samples). Split: 85% train / 15% validation.
- **OASIS-1:** 347 patients with MRI scans (~15 slices per patient) and clinical features (Age, MMSE, CDR, nWBV, eTIV). Patient-level split to avoid data leakage.

### Models
- **Unimodal:** EfficientNet-B0 (~5M parameters), MRI-only, 4-class classification.
- **Multimodal:** ResNet18 for MRI + MLP for clinical features, late fusion, binary classification (Healthy vs Impaired), ~11M parameters.

### Training
- Optimizer: Adam  
- Learning rate: 1e-4  
- Weight decay: 1e-4  
- Loss: CrossEntropyLoss  
- Scheduler: ReduceLROnPlateau  
- Batch size: 32  

### Evaluation
- **Unimodal:** Image-level metrics (Accuracy, Precision, Recall, F1).
- **Multimodal:** Per-slice and per-patient evaluation using majority voting across slices.

### Results
- **Hack4Health:** 98.7% validation accuracy.
- **OASIS-1:** 81.13% patient-level accuracy.
.


## Competition

This project was developed for the **Hack4Health AI4Alzheimer’s Hackathon**, which challenged participants to build deep learning models for automated detection and staging of Alzheimer’s disease using brain MRI scans.

## Author

- Name:VivekTeja Sapavath
- GitHub: https://github.com/VivekTeja1611 
- LinkedIn: https://www.linkedin.com/in/vivekteja-sapavath-100019393/
- Email: vivektejasapavath@gmail.com

## Acknowledgments

I would like to Thank the **Hack4Health organizers** for conducting the AI4Alzheimer’s Hackathon and providing the competition dataset . I would like to Thank the creators of the **OASIS-1 dataset** for making high-quality MRI and clinical data publicly available. 