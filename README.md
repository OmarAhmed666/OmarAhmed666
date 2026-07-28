# Omar Ahmed Fouad
 
Final-year CS student (El-Shorouk Academy, Class of 2027) focused on applied AI/ML — agentic systems, RAG,NLP and computer vision. Currently in the ITI Level 2 AI track. Oracle Certified Foundations Associate – Agentic AI.
 
I build pipelines that ship, not just notebooks. Below are the projects with actual numbers behind them.
 
## Projects

**License Plate Detection (YOLOv8)**
Object detection model, mAP50 = 0.931. Shipped with a Gradio UI under a same-day deadline.
 
**Sentiment Analysis: TF-IDF vs. spaCy Word Vectors**
Compared feature representations on ~40K app store reviews. TF-IDF outperformed spaCy vectors (62.8% vs. 60.4% accuracy) — result driven by short, lexically explicit review text favoring specific word signals over dense embeddings. Handled multilingual content, spam rows, and post-lemmatization casing bugs in cleaning.
 
**Hotel Recommendation RAG Pipeline**
A retrieval-augmented generation system that recommends hotels based on [user query type — e.g. natural language preferences, budget, location]. Built a scraper to collect hotel data from [source], then a RAG pipeline using [vector DB — e.g. FAISS/Chroma/Pinecone] for retrieval and [LLM/API — e.g. Groq, OpenAI] for generation.

Reduced LLM API calls by ~50% by [what you actually did — e.g. caching embeddings, batching queries, filtering candidates before the LLM call, adding a retrieval step to cut down on redundant generation].

Key challenges: [e.g. scraping reliability/rate limits, deduplicating listings, chunking strategy for retrieval, prompt design for grounded recommendations].

Stack: [scraping tool] + [vector DB] + [LLM provider] + [framework — LangChain/LangGraph?]
 
**LangGraph Multi-Agent Projects**
Multi-agent architectures built on LangGraph, including a six-agent marketing automation design (graduation project direction) with tiered LLM cost routing.

## Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)

**AI & Data Science**
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)

**Visualization**
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)

**Databases**
![MS SQL Server](https://img.shields.io/badge/MS_SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**Backend**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
 
## Currently
 
- Leading a 5-person team for the Digitopia competition (project direction under evaluation — leaning agriculture / informal-economy fintech)
- Going deeper into multi-agent system design — architecture patterns, agent coordination, and tool orchestration
- Staying deliberately in AI/ML — FastAPI is a deployment tool for me, not a pivot to backend
## Stack
 
`Python` `LangChain` `LangGraph` `Groq` `PyTorch` `YOLOv8` `spaCy` `pandas` `FastAPI` `Streamlit` `Oracle SQL`
 
## Certifications
 
- Oracle Certified Foundations Associate – Agentic AI
- ALX - Data Analytics
- DEPI - Machine Learning
---
📫 Reach me on [LinkedIn](https://www.linkedin.com/in/omar--ahmed-/) · Open to AI/ML internship and entry-level roles
