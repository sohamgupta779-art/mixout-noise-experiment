# Dropout vs Mixout under Label Noise across BERT Variants

This project reproduces and extends the paper:  
[*Fine-tuning Pretrained Language Models with Mixout* (Miyato et al., 2020)](https://arxiv.org/abs/1909.11299).

We fine-tuned multiple lightweight BERT-family models  
(**ALBERT, TinyBERT, DistilBERT, MiniLM, MobileBERT, MiniLM-L12, BERT-tiny**)  
on the **SST-2 sentiment classification dataset** under three conditions:  
- Clean data (0% noise)  
- 10% noisy labels  
- 20% noisy labels  

We compared **Dropout** vs **Mixout** as regularization techniques.

---

##  Results (Per Model)

### DistilBERT
![DistilBERT Results](results_distilbert-base-uncased.png)

### ALBERT
![ALBERT Results](results_albert-base-v2.png)

### TinyBERT
![TinyBERT Results](results_huawei-noah_TinyBERT_General_4L_312D.png)

### MiniLM-L6
![MiniLM Results](results_sentence-transformers_all-MiniLM-L6-v2.png)

### MobileBERT
![MobileBERT Results](results_google_mobilebert-uncased.png)

### MiniLM-L12
![MiniLM-L12 Results](results_sentence-transformers_all-MiniLM-L12-v2.png)

### BERT-tiny
![BERT-tiny Results](results_prajjwal1_bert-tiny.png)

---

##  Comparison Across Models

### Clean Data
![Comparison Clean](comparison_Clean.png)

### 10% Noise
![Comparison 10% Noise](comparison_10pct_Noise.png)

### 20% Noise
![Comparison 20% Noise](comparison_20pct_Noise.png)

---

##  Full Results Table
The complete results are available in [`all_results.csv`](all_results.csv).

---

##  How to Run

1. Clone the repo:
   ```bash
   git clone https://github.com/sohamgupta779-art/mixout-noise-experiment.git
   cd mixout-noise-experiment
Install requirements:

bash
Copy code
pip install -r requirement.txt
Run experiment:

bash
Copy code
python mixout-noise-experiment.py
 Citation
Adapted from:
Miyato et al., Fine-tuning Pretrained Language Models with Mixout, 2020.
https://arxiv.org/abs/1909.11299

Author: Soham Gupta
