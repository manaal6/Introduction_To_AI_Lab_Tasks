# Introduction to Artificial Intelligence Lab Tasks

Labs for **Introduction to Artificial Intelligence (AI-101L)**.

| Lab | Open in Colab | Notebook | Notes |
|-----|---------------|----------|-------|
| Lab 01 — Environment Setup | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manaal6/Introduction_To_AI_Lab_Tasks/blob/main/lab01/Lab_01_Environment_Setup.ipynb) | `lab01/Lab_01_Environment_Setup.ipynb` | `lab01/Lab_01_Environment_Setup.pdf` |
| Lab 02 — Web Scraping and EDA | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manaal6/Introduction_To_AI_Lab_Tasks/blob/main/lab02/Lab_02_Web_Scraping_and_EDA.ipynb) | `lab02/Lab_02_Web_Scraping_and_EDA.ipynb` | `lab02/Lab_02_Web_Scraping_and_EDA.pdf` |
| Lab 03 — Text and Image Features | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manaal6/Introduction_To_AI_Lab_Tasks/blob/main/lab03/Lab_03_Text_and_Image_Features.ipynb) | `lab03/Lab_03_Text_and_Image_Features.ipynb` | `lab03/Lab_03_Text_and_Image_Features.pdf` |
| Lab 04 — Simple Linear Regression | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manaal6/Introduction_To_AI_Lab_Tasks/blob/main/lab04/Simple_Linear_Regression.ipynb) | `lab04/Simple_Linear_Regression.ipynb` | `lab04/Simple_Linear_Regression.pdf` |
| Lab 05 — Diabetes & Logistic Regression | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manaal6/Introduction_To_AI_Lab_Tasks/blob/main/lab05/Lab_05_Diabetes_Logistic_Regression.ipynb) | `lab05/Lab_05_Diabetes_Logistic_Regression.ipynb` | `lab05/Lab_05_Diabetes_Logistic_Regression.pdf` |
| Lab 06 — Diabetes Dashboard (FastAPI) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manaal6/Introduction_To_AI_Lab_Tasks/blob/main/lab06/Lab_06_Diabetes_Deployment.ipynb) | `lab06/Lab_06_Diabetes_Deployment.ipynb` | `lab06/Lab_06_Diabetes_Deployment.pdf` |
| Lab 08 — Digits Recognition (CNN) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manaal6/Introduction_To_AI_Lab_Tasks/blob/main/lab08/Lab_08_Digits_Recognition.ipynb) | `lab08/Lab_08_Digits_Recognition.ipynb` | `lab08/Lab_08_Digits_Recognition.pdf` |
| Lab 09 — Abstractive Text Summarisation (Seq2Seq + Attention) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manaal6/Introduction_To_AI_Lab_Tasks/blob/main/lab09/summarization.ipynb) | `lab09/summarization.ipynb` | `lab09/report.md` · `lab09/generated_summaries.csv` |
| Lab 10 – Agentic AI with CrewAI | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manaal6/Introduction_To_AI_Lab_Tasks/blob/main/lab10/Lab10_CrewAI_Multi_Agent.ipynb) | `lab10/Lab10_CrewAI_Multi_Agent.ipynb` | `lab10/report.md` · `lab10/frontend/` |

## Contents
- `lab01/` — environment setup, Titanic EDA
- `lab02/` — web scraping + spaCy/TextBlob features + TF-IDF (`articles_raw.csv` cached fallback)
- `lab03/` — Bag-of-Words + image grayscale/flatten
- `lab04/` — Simple Linear Regression (`Salary_dataset.csv`, `housing.csv`, `house_price_regression_dataset.csv`)
- `lab05/` — Diabetes exploration + Logistic Regression (`diabetes.csv`)
- `lab06/` — Diabetes prediction dashboard: FastAPI backend (`main.py`) + frontend (`index.html`).
- `lab08/` — Digits Recognition with a CNN (TensorFlow/Keras).
- `lab09/` — Abstractive Text Summarisation with Seq2Seq LSTMs and Bahdanau Additive Attention:
  - `summarization.ipynb`: Full executed notebook with training and evaluation outputs.
  - `report.md`: Complete laboratory report including In-Lab Exercises 1–4 and Home Assignment.
  - `generated_summaries.csv`: 200 review / reference / prediction triples comparing Greedy Decoding, Beam Search (w=3), and Beam Search (w=5).
  - `figures/`: Training loss curve (`loss_curve.png`) and length distributions (`length_distribution.png`).
  - `x_tokenizer.pkl`, `y_tokenizer.pkl`: Fitted source and target tokenizers.

- `lab10/` – Agentic AI with CrewAI: Researcher → Writer → Fact-Check Editor, executed on Groq, with temperature/no-tool comparisons, a report, and a small Express frontend.
