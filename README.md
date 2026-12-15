## Hi, I'm Yiğit 👋

Computer Engineering student at Ege University, İzmir. I build full-stack products with AI inside them: LLM features that are safe to run on real data, recommendation with embeddings, and the database and backend underneath.

* 🧠 Focus: LLM applications (RAG, text-to-SQL, embeddings), machine learning, databases, backend
* 🔬 Currently: building Monetrix and VibeCheck in public and contributing to open source
* 🇹🇷 / 🇬🇧 Turkish & English

### Projects

**[Monetrix](https://github.com/ygtknglc/monetrix)**
Finance dashboard for small businesses. Upload a bank statement, see where the money goes and forecast the next 90 days. Ask questions in plain language: the Claude API writes SQL, which passes a SQL validator and runs under PostgreSQL row-level security, so it can never touch anyone else's data. RAG document search over PDF invoices and contracts with pgvector, with answers that cite their sources. Embeddings are computed locally with fastembed; forecasting and anomaly detection are statistical, and the README says exactly what is AI and what is not. 260 backend tests in CI.
`Python` `FastAPI` `PostgreSQL` `pgvector` `Claude API` `React` `TypeScript` `Docker` `GitHub Actions`

**[VibeCheck](https://github.com/ygtknglc/vibecheck)**
Social app for planning things with friends: swipe through ideas, vote as a group and lock in a time everyone is free. Suggestions are ranked by a multilingual sentence-embedding model (multilingual-e5-small), fine-tuned on Turkish and English activity descriptions and served locally, by semantic similarity to each user's swipe history. Fine-tuning raised Recall@5 on 848 held-out queries from 53.7% to 64.6%.
`TypeScript` `React 19` `Express` `SQLite` `Transformers.js` `Sentence embeddings` `Docker`

**[DeskMate](https://github.com/ygtknglc/deskmate)**
Offline macOS study tracker for students: courses, deadlines, a menu-bar study timer, attendance and statistics. No account needed, in English and Turkish.
`Swift` `HTML/CSS/JS` `macOS`

### Open source

**[MTEB](https://github.com/embeddings-benchmark/mteb)** (embedding model benchmark), contributor
* Checked the data of the Turkish benchmark and reported parsing and labelling errors, which led to fixes in three tasks ([#6265](https://github.com/embeddings-benchmark/mteb/pull/6265))
* Filled in missing task descriptions ([#6320](https://github.com/embeddings-benchmark/mteb/pull/6320))

### Tech

**Languages:** Python · SQL · TypeScript · JavaScript · Java
**AI / ML:** PyTorch · TensorFlow · scikit-learn · OpenCV · Hugging Face · LLM APIs · RAG · embeddings · prompt engineering
**Data:** pandas · NumPy · Matplotlib
**Databases:** PostgreSQL · SQLite · pgvector · row-level security · data modeling
**Backend & infra:** FastAPI · Express · Docker · AWS · GitHub Actions

### Contact

[LinkedIn](https://www.linkedin.com/in/yigitkangalci) · ✉️ [ygtknglc@gmail.com](mailto:ygtknglc@gmail.com)
