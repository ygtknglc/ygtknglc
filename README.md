## Hi, I'm Yiğit 👋

Computer Engineering student at Ege University, İzmir. I build full-stack products with AI inside them: LLM features that are safe to run on real data, recommendation with embeddings, and the database and backend underneath.

* 🧠 Focus: LLM applications (RAG, text-to-SQL, embeddings), machine learning, databases, backend
* 🔬 Currently: building Monetrix and VibeCheck in public and contributing to open source
* 🇹🇷 / 🇬🇧 Turkish & English

### Projects

<table>
  <tr>
    <td width="45%" valign="top"><a href="https://github.com/ygtknglc/monetrix"><img src="assets/monetrix.jpg" alt="Monetrix dashboard"></a></td>
    <td valign="top">
      <h4><a href="https://github.com/ygtknglc/monetrix">Monetrix</a></h4>
      <b>Shows a small business where its money goes.</b><br>
      Finance dashboard for small businesses. Upload a bank statement, see where the money goes and forecast the next 90 days. Ask questions in plain language: the Claude API writes SQL, which passes a SQL validator and runs under PostgreSQL row-level security, so it can never touch anyone else's data. RAG document search over PDF invoices and contracts with pgvector, with answers that cite their sources. Embeddings are computed locally with fastembed; forecasting and anomaly detection are statistical, and the README says exactly what is AI and what is not. 260 backend tests in CI.<br><br>
      <code>Python</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>pgvector</code> <code>Claude API</code> <code>React</code> <code>TypeScript</code> <code>Docker</code> <code>GitHub Actions</code>
    </td>
  </tr>
  <tr>
    <td width="45%" valign="top"><a href="https://github.com/ygtknglc/vibecheck"><img src="assets/vibecheck.jpg" alt="Three VibeCheck screens"></a></td>
    <td valign="top">
      <h4><a href="https://github.com/ygtknglc/vibecheck">VibeCheck</a></h4>
      <b>Ends the "so, what should we do?" chat.</b><br>
      Social app for planning things with friends: swipe through ideas, vote as a group and lock in a time everyone is free. Suggestions are ranked by a multilingual sentence-embedding model (multilingual-e5-small) running on the app's own server, using semantic similarity to each user's swipe history. I fine-tuned it on Turkish and English activity descriptions: Recall@5 on 848 held-out queries went from 53.7% to 64.6% (63.6% for the 8-bit version the server loads). The fine-tuned weights are not published yet, so a fresh install uses the base model.<br><br>
      <code>TypeScript</code> <code>React 19</code> <code>Express</code> <code>SQLite</code> <code>Transformers.js</code> <code>Sentence embeddings</code> <code>Docker</code>
    </td>
  </tr>
  <tr>
    <td width="45%" valign="top"><a href="https://github.com/ygtknglc/deskmate"><img src="assets/deskmate.jpg" alt="DeskMate home screen"></a></td>
    <td valign="top">
      <h4><a href="https://github.com/ygtknglc/deskmate">DeskMate</a></h4>
      <b>A study desk for students, on the Mac.</b><br>
      Offline macOS study tracker for students: courses, deadlines, a menu-bar study timer, attendance and statistics. No account needed, in English and Turkish.<br><br>
      <code>Swift</code> <code>HTML/CSS/JS</code> <code>macOS</code>
    </td>
  </tr>
  <tr>
    <td width="45%" valign="top"><a href="https://github.com/ygtknglc/zero-trust-siem-vault"><img src="assets/zero-trust-siem-vault.jpg" alt="Illustration: an edited record breaks the chain and raises an alert"></a></td>
    <td valign="top">
      <h4><a href="https://github.com/ygtknglc/zero-trust-siem-vault">Zero Trust SIEM Vault</a></h4>
      <b>A digital safe that notices tampering.</b><br>
      Multi-tenant vault for passwords and keys. Secrets are encrypted in the application with AES-256-GCM envelope encryption, so even a database administrator sees only ciphertext. Every access goes into an audit log protected by a SHA-256 hash chain, Ed25519 signatures and external anchoring, and a live monitor raises an alert when the log is altered. 13 simulated attack scenarios and 107 tests.<br><br>
      <code>Python</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>PL/pgSQL</code> <code>Cryptography</code> <code>Docker</code>
    </td>
  </tr>
</table>

<sub>App screenshots use sample data. The Zero Trust SIEM Vault image is an illustration.</sub>

### Open source

**[MTEB](https://github.com/embeddings-benchmark/mteb)** (embedding model benchmark), contributor
* Checked the data of the Turkish benchmark and reported parsing and labelling errors, which led to fixes in three tasks ([#6265](https://github.com/embeddings-benchmark/mteb/pull/6265))
* Filled in missing task descriptions ([#6320](https://github.com/embeddings-benchmark/mteb/pull/6320))

### Tech

**Languages:** Python · SQL · TypeScript · JavaScript · Swift · Java<br>
**AI / ML:** PyTorch · TensorFlow · scikit-learn · OpenCV · Hugging Face · LLM APIs · RAG · embeddings · prompt engineering<br>
**Data:** pandas · NumPy · Matplotlib<br>
**Databases:** PostgreSQL · SQLite · pgvector · row-level security · data modeling<br>
**Backend & infra:** FastAPI · Express · Docker · AWS · GitHub Actions

### Contact

[LinkedIn](https://www.linkedin.com/in/yigitkangalci) · ✉️ [ygtknglc@gmail.com](mailto:ygtknglc@gmail.com)
