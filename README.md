# NLP Grammar Error Detection and Correction

##  Overview

This project implements a **Natural Language Processing (NLP) system to detect and correct grammatical errors in English sentences** using transformer-based models.

The system takes an incorrect sentence as input and generates:

* Corrected sentence
* Error type
* Highlighted error span

The project experiments with **T5, BART, and FLAN-T5** transformer models for grammar correction.

---

##  Features

* Grammar error detection and correction
* Error type classification
* Error span highlighting
* Evaluation using NLP metrics

---

##  Dataset

The dataset contains pairs of incorrect and corrected sentences with labeled error types.

Example:

| Ungrammatical Sentence | Correct Sentence   | Error Type     |
| ---------------------- | ------------------ | -------------- |
| She go to school       | She goes to school | Verb Agreement |

---

##  Data Processing

The dataset was prepared using:

* Removal of missing and duplicate entries
* Text cleaning and formatting
* Normalization of error categories
* Dataset balancing for training

---

##  Models Used

The project evaluates multiple transformer models:

* **T5** – Text-to-Text transformer for grammar correction
* **BART** – Sequence-to-sequence transformer model
* **FLAN-T5** – Instruction-tuned T5 model for improved performance

---

##  Evaluation Metrics

Model performance is evaluated using:

* **GLEU Score** – Measures grammar correction quality
* **Span F1 Score** – Evaluates accuracy of detected error spans

---

##  Example

**Input**

```
He don't like apples
```

**Output**

```
Correction: He doesn't like apples
Error Type: Subject Verb Agreement
Marked Sentence: He <error>don't</error> like apples
```

---

## ⚙️ Installation

Clone the repository:

```
git clone https://github.com/yourusername/nlp-grammar-error-detection.git
```

Install dependencies:

```
pip install -r requirements.txt
```

---

## 🛠 Technologies

* Python
* HuggingFace Transformers
* PyTorch
* Pandas
* Scikit-learn
* NLTK

---
