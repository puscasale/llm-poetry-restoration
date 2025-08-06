# LLM Poetry Restoration

## 📌 Description
Python project for restoring missing lines in poems using **Large Language Models (LLMs)** such as GPT-2 and GPT-2 Medium.  
The goal is to evaluate the quality of generated verses using different model parameters and tokenizers, and to compare performance with BLEU score.

Features:
- Generate poem completions using pre-trained GPT-2 and GPT-2 Medium
- Parameter analysis: temperature, top-k, top-p, max length
- Tokenizer analysis for English and Romanian text
- BLEU score evaluation of generated text vs reference

---

## 🛠️ Technologies
Python 3.x, Hugging Face Transformers, NLTK

---

## 📂 Structure
llm-poetry-restoration/  
├── poetry_generator.py       # Functions for text generation with GPT-2  
├── parameter_analysis.py     # Script for testing parameter influence  
├── tokenizer_analysis.py     # Tokenizer behavior analysis  
├── bleu_evaluation.py        # BLEU score calculation  
└── README.md                 # Documentation  

---
