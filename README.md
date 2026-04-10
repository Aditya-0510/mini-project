# Multilingual Educational Question Generation using Large Language Models

This project focuses on generating educational questions from English text and producing multilingual outputs (Hindi and Telugu) using a fine-tuned Transformer-based model.

---

## 🚀 Overview

Automatic Question Generation (QG) plays a key role in building scalable educational systems. This project develops a multilingual QG pipeline using:

- General dataset: SQuAD
- Domain dataset: NCERT Biology (Class 11)
- Model: mT5 (Multilingual T5)
- Translation: NLLB (No Language Left Behind)

---

## 🧠 Methodology

### Pipeline

1. Input English context  
2. Generate/Use English question  
3. Translate into Hindi & Telugu  
4. Train multilingual model:  
   Context → Question (Target Language)


---

## ⚙️ Setup Instructions

### 1. Clone Repository

git clone https://github.com/Aditya-0510/mini-project.git  
cd mini-project  

---

## ▶️ Replication Steps

### Step 1: Prepare Dataset

- Use dataset from `/datasets` folder:
  - SQuAD dataset  
  - NCERT Biology dataset  

- Preprocess:
  - One question per context  
  - Trim context (~400 characters)  
  - Remove noisy samples  

---

### Step 2: Multilingual Data Creation

Use NLLB model:

facebook/nllb-200-distilled-600M  

Process:
- English → Hindi  
- English → Telugu  

Save combined multilingual dataset.

---

### Step 3: Train the Model

Run:
mini_project.ipynb  

And load the dataset in the notebook.
Change the runtime type to GPU , since it uses some heavy computations.

Training config:
- Model: mT5-small  
- Optimizer: AdamW  
- Learning Rate: 1e-5  
- Epochs: ~15  
- Gradient Clipping: Enabled  

---

### Step 4: Evaluate Outputs

Evaluation is qualitative:
- Grammar  
- Fluency  
- Context relevance  

---

## 📊 Results

- Stable training convergence  
- Grammatically correct outputs  
- Multilingual generation achieved  

### Limitations:
- Context drift (hallucination)  
- Slight fluency issues in Telugu  
- Semantic mismatch in some outputs  

---

## 📌 Example

Input:
The basilica is located behind the main building  

Hindi Output:
बेसिलिका कहाँ स्थित है?  

Telugu Output:
బసిలికా ఎక్కడ ఉంది?  

---

## 👨‍💻 Authors

- KLN Sai Aditya  
- Yuvansh Chauhan  
- Ayushmaan Kumar  
- Hammad Malik  
