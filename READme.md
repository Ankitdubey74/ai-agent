# PDF Summarizer AI Agent

## 📌 Overview
This AI Agent automatically summarizes any uploaded PDF into **exactly 10 concise lines** using the `meta-llama/Llama-3.3-70B-Instruct-Turbo-Free` model from Together AI.  
It runs in a simple Streamlit web app, where the user can upload a PDF and instantly get a structured summary.

## 🚀 Features
- Upload any PDF file through the web interface.
- Generates exactly **10 bullet points** summarizing the content.
- Powered by the LLaMA 3.3-70B model (via Together AI API).
- Works fully in the browser — no manual terminal input needed.

## 🛠 Tech Stack
- **Python**
- **Streamlit** – Web UI
- **Together AI API** – LLM inference
- **pdfplumber** – PDF text extraction
- **dotenv** – Secure API key management

requirements.txt**
```txt
streamlit
together
pdfplumber
python-dotenv
***set your own api key***