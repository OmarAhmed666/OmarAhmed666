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
