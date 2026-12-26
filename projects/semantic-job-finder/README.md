<div align="center">

# Semantic Job Finder

**One local search box for job portals and company career pages.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-6E56CF?style=for-the-badge)

</div>

## The problem
Job seekers repeat the same search on many sites and lose track of what they have seen.

## Highlights
- **10 source connectors:** LinkedIn, Naukri, Indeed, Glassdoor, RemoteOK, WeWorkRemotely, Python.org, Greenhouse, Lever and generic career pages
- **Graceful fallback:** when LinkedIn, Naukri, Indeed or Glassdoor block a request, you get a search link to open
- **Vector ranking:** a small hashing embedder keeps it light on low-memory laptops
- **Local storage:** results are cached in SQLite
- **Optional local LLM:** fit notes through Ollama

## How it works
```mermaid
flowchart LR
  Q["Role and location"] --> S["Source connectors"] --> DB[("SQLite cache")] --> R["ChromaDB ranking"] --> UI["Results in Streamlit"]
  S -- "blocked" --> F["Fallback search link"] --> UI
```

## Run it
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
streamlit run app.py
```

## Limitations and next steps
- Site layouts change, so some connectors may return only the fallback link
- Ranking matches shared words rather than meaning
- Next: a learned embedding model, and tests for each connector

Check each site's terms before automating searches.

---

[Back to all projects](../../README.md) · Built by [Asmita Mukherjee](https://github.com/AsmitaM17) · [LinkedIn](https://linkedin.com/in/asmita-mukherjee-job)
