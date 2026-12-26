<div align="center">

# URL RAG Chatbot

**Paste a link. Ask questions. Get answers from that page, with the source passages.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-6E56CF?style=for-the-badge) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)

</div>

## The problem
Long articles and documentation take time to search, and a general chatbot may answer from memory instead of from your page.

## Highlights
- **End-to-end RAG pipeline:** scrape, clean, chunk, embed, retrieve, generate
- **Grounded answers:** the prompt tells the model to use only the retrieved text
- **Verifiable:** the retrieved passages are shown under each answer
- **Runs locally:** no paid model API; page data is kept in memory only

## How it works
```mermaid
flowchart LR
  U["Web page URL"] --> E["Extract text"] --> C["Chunks of 900 characters<br/>150 overlap"] --> V["MiniLM embeddings"] --> D[("ChromaDB")]
  Q["Question"] --> D
  D -- "top 5 chunks" --> L["Gemma 2B via Ollama"] --> A["Answer and sources"]
```

## Run it
```powershell
ollama pull gemma2:2b
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
streamlit run app.py
```

## Limitations and next steps
- One page at a time; some sites block automated reading
- Next: measure answer quality with a test question set

---

[Back to all projects](../../README.md) · Built by [Asmita Mukherjee](https://github.com/AsmitaM17) · [LinkedIn](https://linkedin.com/in/asmita-mukherjee-job)
