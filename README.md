# Dropout vs Mixout under Label Noise across BERT Variants

##  Summary
This project reproduces and extends *Mixout* (Miyato et al., 2020).  
We fine-tuned multiple BERT-family models (**ALBERT, TinyBERT, DistilBERT, MiniLM, MobileBERT, MiniLM-L12, BERT-tiny**)  
on the **SST-2 sentiment classification dataset** with **0%, 10%, and 20% label noise**.  

We compared **Dropout vs Mixout** and analyzed the effect of noise on model robustness.

---

## ⚙ Method
- **Dataset**: SST-2 (from GLUE)  
- **Models**: ALBERT, TinyBERT, DistilBERT, MiniLM, MobileBERT, MiniLM-L12, BERT-tiny  
- **Training**: 2 epochs, AdamW optimizer, learning rate = 5e-5  
- **Regularization**: Dropout (baseline) vs Mixout (extension)  
- **Noise**: 0%, 10%, 20% random label flips  

---

##  Results

Full results: [`all_results.csv`](all_results.csv)

### Per-Model Results
![DistilBERT Results](results_distilbert-base-uncased.png)  
![ALBERT Results](results_albert-base-v2.png)  
![TinyBERT Results](results_huawei-noah_TinyBERT_General_4L_312D.png)  
![MiniLM Results](results_sentence-transformers_all-MiniLM-L6-v2.png)  
![MobileBERT Results](results_google_mobilebert-uncased.png)  
![MiniLM-L12 Results](results_sentence-transformers_all-MiniLM-L12-v2.png)  
![BERT-tiny Results](results_prajjwal1_bert-tiny.png)  

### Comparison Across Models
![Comparison Clean](comparison_Clean.png)  
![Comparison 10% Noise](comparison_10pct_Noise.png)  
![Comparison 20% Noise](comparison_20pct_Noise.png)  

---

##  How to Run
```bash
git clone https://github.com/sohamgupta779-art/mixout-noise-experiment.git
cd mixout-noise-experiment
pip install -r requirement.txt
python mixout-noise-experiment.py
 Citation
Adapted from:
Miyato et al., Fine-tuning Pretrained Language Models with Mixout, 2020.
https://arxiv.org/abs/1909.11299

Author: Soham Gupta
