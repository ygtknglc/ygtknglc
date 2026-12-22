<h1 align="center">Hi, I'm Yiğit 👋</h1>

<p align="center">
  Computer Engineering student at Ege University, İzmir.<br>
  I build apps that put AI to practical use, and I care about keeping people's data safe.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yigitkangalci">LinkedIn</a> ·
  <a href="mailto:ygtknglc@gmail.com">Email</a> ·
  🇹🇷 Turkish · 🇬🇧 English
</p>

## What I've built

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ygtknglc/monetrix"><img src="assets/monetrix.jpg" alt="Monetrix dashboard showing income, expenses and balance over time"></a>
      <h3><a href="https://github.com/ygtknglc/monetrix">Monetrix</a></h3>
      <b>Shows a small business where its money goes.</b><br>
      Upload a bank statement to see your spending, a 90-day estimate of your balance, and payments that look unusual. You can also ask questions in everyday language.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ygtknglc/vibecheck"><img src="assets/vibecheck.jpg" alt="Three VibeCheck screens: chats, an activity idea card and a confirmed group plan"></a>
      <h3><a href="https://github.com/ygtknglc/vibecheck">VibeCheck</a></h3>
      <b>Ends the "so, what should we do?" chat.</b><br>
      Swipe through activity ideas, vote with your friends, and settle on a time that works for everyone. Suggestions adapt to what you like.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ygtknglc/deskmate"><img src="assets/deskmate.jpg" alt="DeskMate home screen with weekly study time, classes and deadlines"></a>
      <h3><a href="https://github.com/ygtknglc/deskmate">DeskMate</a></h3>
      <b>A study desk for students, on the Mac.</b><br>
      Keeps courses, exams, deadlines and study time in one place. Works without internet or an account, and your records stay on your computer.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ygtknglc/zero-trust-siem-vault"><img src="assets/zerovault.jpg" alt="Illustration of linked records where an edited record breaks the chain and raises an alert"></a>
      <h3><a href="https://github.com/ygtknglc/zero-trust-siem-vault">ZeroVault</a></h3>
      <b>A digital safe that notices tampering.</b><br>
      Stores passwords and keys in encrypted form and logs every access. If someone alters the log, even a database administrator, it raises an alarm.
    </td>
  </tr>
</table>

<sub>App screenshots use sample data. The ZeroVault image is an illustration.</sub>

## Open source

I contribute to **[MTEB](https://github.com/embeddings-benchmark/mteb)**, a widely used test suite for comparing how well AI models understand text.

- Checked its Turkish test data and reported errors, which led to fixes in three tasks ([#6265](https://github.com/embeddings-benchmark/mteb/pull/6265))
- Wrote missing task descriptions ([#6320](https://github.com/embeddings-benchmark/mteb/pull/6320))

## For developers

<details>
<summary><b>Monetrix</b>: text-to-SQL behind row-level security, RAG on pgvector</summary>
<br>

- The Claude API writes SQL, which passes a syntax-tree allowlist and runs as a read-only role under PostgreSQL row-level security
- RAG over PDF invoices and contracts with pgvector; embeddings are computed locally and answers cite their sources
- Forecasting and anomaly detection are statistical; no AI model is involved
- 260 backend tests in CI

`Python` `FastAPI` `PostgreSQL` `pgvector` `Claude API` `React` `TypeScript` `Docker`
</details>

<details>
<summary><b>VibeCheck</b>: fine-tuned multilingual embedding model for recommendations</summary>
<br>

- Ranks ideas with `multilingual-e5-small`, fine-tuned on Turkish and English activity descriptions and served locally
- Fine-tuning raised Recall@5 on 848 held-out queries from 53.7% to 64.6%
- Combines semantic similarity to swipe history with context such as season, time of day and company

`TypeScript` `React 19` `Express` `SQLite` `Transformers.js` `PyTorch` `Docker`
</details>

<details>
<summary><b>DeskMate</b>: offline macOS app</summary>
<br>

- Web interface inside a native Swift shell, with a menu bar timer
- Records are stored in a local JSON file, with backup and restore

`Swift` `HTML/CSS/JS` `macOS`
</details>

<details>
<summary><b>ZeroVault</b>: envelope encryption and a tamper-evident audit chain</summary>
<br>

- AES-256-GCM envelope encryption in the application layer, so a database superuser sees only ciphertext
- SHA-256 audit hash chain with Ed25519 row signatures and external anchoring
- Live monitoring over PostgreSQL `LISTEN/NOTIFY`; 13 simulated attack scenarios and 107 tests

`Python` `FastAPI` `PostgreSQL` `PL/pgSQL` `Docker`
</details>

<details>
<summary><b>All tools I work with</b></summary>
<br>

**Languages:** Python · SQL · TypeScript · JavaScript · Swift · Java<br>
**AI / ML:** PyTorch · Hugging Face · LLM APIs · RAG · embeddings · scikit-learn · OpenCV · TensorFlow<br>
**Data:** PostgreSQL · SQLite · pgvector · pandas · NumPy · Matplotlib<br>
**Backend and infrastructure:** FastAPI · Express · Docker · GitHub Actions · AWS
</details>
