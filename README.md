# Intelligent Resume Matching System

## Project Overview

This project is an **AI-powered resume matching system** designed to automate and improve the process of shortlisting candidates for a job based on their resumes. It compares resumes against a given **Job Description (JD)** and computes a **similarity score** using **TF-IDF vectorization** and **cosine similarity**.  

Unlike traditional keyword matching, this system can handle **text-based PDFs** as well as **image-based (scanned) PDFs** using OCR, making it robust for real-world HR scenarios.

---

## Features

- Extracts text from resumes (PDFs), including scanned image PDFs using **OCR (pytesseract)**.
- Preprocesses text by:
  - Converting to lowercase
  - Removing special characters
  - Removing stopwords
  - Lemmatizing words
- Computes **TF-IDF vectors** for the job description and all resumes.
- Calculates **cosine similarity** between job description and each resume.
- Returns a **sorted list of resumes** with similarity scores for easy ranking.
- Fully compatible with Kaggle or local Python environments.

---

## Tech Stack / Libraries

- **Python 3**
- `pdfplumber` – for extracting text from PDFs
- `pytesseract` – OCR for image-based PDFs
- `Pillow` – image processing for OCR
- `scikit-learn` – TF-IDF vectorization & cosine similarity
- `nltk` – text preprocessing (stopwords & lemmatization)
- `pandas` – handling results and creating tables

---

## Installation

1. Clone the repository or download the project files.
2. Install required libraries:

```bash
pip install pdfplumber pytesseract pillow scikit-learn nltk pandas
```
##Dataset
Use IT resumes from IT folder in:
**https://www.kaggle.com/datasets/hadikp/resume-data-pdf/versions/1**



