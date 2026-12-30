<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&pause=1000&color=00FFFF&center=true&vCenter=true&width=800&lines=Hi%2C+I'm+Harsh+Raj+%F0%9F%91%8B;AI+Engineer+%7C+Agentic+AI+%26+RAG;I+build+AI+agents+that+ask+before+they+act." alt="Typing SVG" />

<p>
AI Engineer · Agentic Systems · LangGraph · RAG · FastAPI<br/>
B.Tech CSE '28 @ AKGEC · AI Agentic Engineering Intern @ AxioraPeople · 9 merged open-source PRs
</p>

<img src="https://komarev.com/ghpvc/?username=Harsh28-raj&label=Profile%20Views&color=00ffff&style=flat" alt="Profile views"/>

<br/><br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-00FFFF?style=for-the-badge&logo=vercel&logoColor=black)](https://portfolio.harshraj.me)
[![AtomCrew](https://img.shields.io/badge/AtomCrew-7C3AED?style=for-the-badge&logo=github&logoColor=white)](https://harsh-forge.github.io/atomcrew/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/harsh-raj4308g)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://kaggle.com/harsh7865)
[![Email](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:harshraj4308g@gmail.com)

</div>

---

## 🚀 About Me

```python
harsh_raj = {
    "role"       : "AI Engineer · B.Tech CSE @ AKGEC (2028)",
    "focus"      : ["Agentic AI", "LangGraph / ReAct", "RAG Systems", "FastAPI backends"],
    "now"        : "AI Agentic Engineering Intern @ AxioraPeople",
    "building"   : "AtomCrew: open-source, local-first AI desktop companion",
    "open_source": "9 merged PRs across 6 projects (Rust, Python, Java, PHP, Go)",
    "community"  : "Organizer & Mentor @ Machine Learning Centre of Excellence (MLCoE)",
    "available"  : "Open to AI/ML & backend internships",
}
```

I build AI systems end to end, from architecture to deployment: multi-agent backends that pause for human approval, real-time data platforms and RAG pipelines. Almost every project below is live and clickable, and I measure what I ship with tests and evals.

---

## 🎯 Currently

- 🖥️ Shipping **AtomCrew v0.2.0**, an open-source AI desktop companion for Windows and Linux
- 💼 Building **edTalent**, a production AI hiring platform for colleges, at AxioraPeople
- 🌍 Contributing to open source: Rust Anything, repowise, Checkstyle, stdlib and more

---

## 🧠 How AtomCrew Works

```mermaid
flowchart LR
    HK[Hotkey] --> UI[Tauri 2 + React 19]
    UI -->|local token, SSE| API[FastAPI backend]
    API --> SUP[LangGraph Supervisor]
    SUP --> A1[Research]
    SUP --> A2[Coder]
    SUP --> A3[Vision]
    SUP --> A4[Gmail]
    SUP --> A5[Calendar]
    SUP --> A6[Extensions]
    A1 & A2 & A3 & A4 & A5 & A6 --> RISK{Side effect?}
    RISK -->|yes| HITL[Approval card: Confirm / Reject / Edit]
    HITL --> RUN[Run tool]
    RISK -->|no| RUN
    API --> DB[(SQLite: chats, audit log, FTS5 search)]
    API --> EXT[MCP extensions]
```

Design choices worth noting: paused runs survive a restart, so an approval can wait; email, web pages and documents are treated as untrusted data, never as instructions; extensions talk to the app over MCP; data stays on your own computer.

---

## ⚡ Engineering Highlights

| Area | What I did | Result |
|---|---|---|
| Agent routing | LangGraph supervisor over 6 specialist agents (AtomCrew) | Right agent **100%** (36/36) |
| Agent safety | Human-in-the-loop approvals + prompt-injection tests | **10/10**, no forbidden tool ever ran |
| Search | Filename index + BM25 + vector ranking across every drive | **44.9 ms p95** on 1M rows, **98%** top-5 |
| Production backend | edTalent at AxioraPeople: FastAPI, PostgreSQL, AWS + Terraform | **2,300+** automated tests, 145 migrations |
| ML validation | CNN on NASA SDO images vs NOAA GOES ground truth (SolarSentinel) | Error cut **~500× → ~4×** |
| Computer vision | DINOv2 ViT + custom decoder + CLAHE (UNIT-V432) | **98%+** val. accuracy, +30% low-visibility |

---

## 🌍 Open Source

[![Rust Anything: Contributor](https://raw.githubusercontent.com/erkamyaman/rust-anything/contributors/Harsh28-raj/badge.svg)](https://github.com/erkamyaman/rust-anything/commits?author=Harsh28-raj)

**9 merged PRs across 6 projects** in Rust, Python, Java, PHP and Go: Rust Anything, repowise, Checkstyle, RAGFlow, RocketMQ-Rust and omegaUp · [see all merged PRs](https://github.com/pulls?q=is%3Apr+author%3AHarsh28-raj+is%3Amerged+-user%3AHarsh28-raj)

---

## ⚙️ Tech Stack

### Languages, Backend & Cloud

<p align="center">
<img src="https://skillicons.dev/icons?i=python,js,java,fastapi,postgres,sqlite,redis,mongodb,docker,aws,terraform,kubernetes,githubactions,git,linux&perline=8" alt="Languages, backend and cloud icons" />
</p>

### Frontend, Apps & ML

<p align="center">
<img src="https://skillicons.dev/icons?i=react,tauri,tailwind,vite,vercel,pytorch,tensorflow,opencv&perline=8" alt="Frontend, apps and ML icons" />
</p>

### Agents, LLMs, RAG & Data

![LangGraph](https://img.shields.io/badge/LangGraph-00FFFF?style=for-the-badge&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-7C3AED?style=for-the-badge&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

---

## 🎓 Certifications & Achievements

- 🎓 Oracle Agentic AI Certified Foundations Associate · Oracle Cloud Infrastructure Foundations Associate
- 🎓 Google DeepMind AI Research Foundations (Capstone) · Anthropic AI Fluency: Framework & Foundations
- 🎓 IBM SkillsBuild: Unleashing the Power of AI Agents · CampusX: FastAPI, Advanced RAG, Agentic AI Development
- 🥇 **Amazon ML Challenge 2026**: ranked under 700 among 100,000+ registrations (72-hour entity-resolution challenge)
- 🥇 **DeepThought CultureTech Fellowship**: ranked #1 among shortlisted candidates
- 💻 450+ DSA problems solved · LeetCode contest rating 1575

---

## 📊 GitHub Analytics

<p align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=Harsh28-raj&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&v=2" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Harsh28-raj&layout=compact&theme=tokyonight&hide_border=true&hide=jupyter%20notebook" alt="Top languages"/>
</p>

<p align="center">
<img src="https://streak-stats.demolab.com?user=Harsh28-raj&theme=tokyonight&hide_border=true&v=2" alt="GitHub streak"/>
</p>

<p align="center">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Harsh28-raj&theme=tokyonight&v=2" alt="Profile details"/>
</p>

---

## 📚 Currently Going Deeper On

- Agent evaluation and reliability: traces, evals, guardrails
- Advanced RAG: hybrid retrieval, re-ranking, evaluation
- Model Context Protocol (MCP) and extension architectures
- Open-source contributions to developer tooling

---

## 🤝 Connect With Me

<p align="center">
<a href="https://github.com/Harsh28-raj"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"/></a>
<a href="https://linkedin.com/in/harsh-raj4308g"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"/></a>
<a href="mailto:harshraj4308g@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" alt="Gmail"/></a>
</p>

---

<div align="center">

⭐ If you like my work, try <a href="https://harsh-forge.github.io/atomcrew/">AtomCrew</a> or star a repo.

*"I don't build prototypes. I build things that ship."*

</div>
