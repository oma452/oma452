<h1 align="center">Omar Shibl</h1>

<p align="center">
  <b>Information retrieval · Retrieval-augmented generation · LLM evaluation</b><br>
  Computer Systems Engineering student at MSA University (dual degree with the University of Greenwich), Cairo
</p>

<p align="center">
  <a href="https://omar-shibl-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-omar--shibl--portfolio-000000?style=flat&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/omar-shibl-1a9698324/"><img src="https://img.shields.io/badge/LinkedIn-Omar%20Shibl-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:omarshibl.w.2004@gmail.com"><img src="https://img.shields.io/badge/Email-omarshibl.w.2004%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

### About

I work on retrieval and on how retrieval quality shapes what an LLM produces. I completed Prof. Jimmy Lin's onboarding in the Anserini and Pyserini toolkits (University of Waterloo), ran my own sparse, dense and hybrid study on BEIR SciFact, and built the retrieval core of LearNova, a learning platform deployed to about 25,000 students. I care about results that can be reproduced and about stating their limits honestly.

- **Research interests:** retrieval-augmented generation, reproducible evaluation of LLM systems, and retrieval for LLM agents.
- **Now:** seeking a fully funded MSc or PhD in Computer Science for Fall 2027.

---

### Featured projects

| Project | What it is | Link |
|---|---|---|
| **Anserini and Pyserini** | Reproduced BM25 and dense-retrieval baselines on MS MARCO in Prof. Jimmy Lin's toolkits (MRR@10 0.187 for BM25, 0.352 for a BGE dense model with HNSW), with merged contributions to both repositories. | [Anserini](https://github.com/castorini/anserini/pulls?q=is%3Apr+author%3Aoma452) · [Pyserini](https://github.com/castorini/pyserini/pulls?q=is%3Apr+author%3Aoma452) |
| **BEIR SciFact retrieval study** | BM25, dense (MiniLM + FAISS) and reciprocal-rank-fusion hybrid retrieval: nDCG@10 of 0.675, 0.645 and 0.714. The zero-shot dense model did not beat BM25 out of domain. | — |
| **LearNova** | AI learning platform for schools. I built the RAG tutor that answers from the teacher's own lessons (pgvector, LangGraph, MCP). Deployed for about 25,000 students. | [oma452/LearNova](https://github.com/oma452/LearNova) |
| **Do video action models use motion?** | A frame-perturbation probe of two pretrained action-recognition models on UCF101. Shuffling frames barely changed accuracy, evidence of heavy reliance on static appearance. | [oma452/action-motion-probe](https://github.com/oma452/action-motion-probe) |
| **tinyping** | TCP latency and throughput benchmark in C11, with sanitizer-checked tests and GitHub Actions CI. | [oma452/tinyping](https://github.com/oma452/tinyping) |
| **Graph-based workflow modeling for AI-enhanced ERP** | First and corresponding author. Models factory operations as a graph with a natural-language query layer. Manuscript under review. | — |

---

### Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,java,c,fastapi,postgres,redis,docker,githubactions,linux,react,laravel" alt="Python, PyTorch, Java, C, FastAPI, PostgreSQL, Redis, Docker, GitHub Actions, Linux, React, Laravel">
</p>

**Retrieval and LLM tools:** Anserini, Pyserini, BEIR, FAISS, pgvector, Sentence-Transformers, LangGraph, MCP
