<div align="center">

# Suyash N Sonawane

**Pre-Final Year AI & Data Science Student · Building Reliable, Fail-Closed AI Systems**

Pune, India · Open to Software & AI/ML Engineering Internships

[![LinkedIn](https://img.shields.io/badge/LinkedIn-suyash--sonawane07-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/suyash-sonawane07/)
[![Email](https://img.shields.io/badge/Email-suyashsonawane65%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:suyashsonawane65@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-suyash--sonawane07-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/suyash-sonawane07)
[![Status](https://img.shields.io/badge/Focus-AI%20Safety%20%7C%20Backend%20%7C%20Applied%20ML-238636?style=flat-square)](#what-i-actually-optimize-for)

</div>

---

### Most people ask *"can the model do this?"* I start with *"what breaks when the model is wrong?"*

I'm a 3rd-year B.E. student in **Artificial Intelligence & Data Science** in Pune. Across my projects, there's a recurring theme I care about deeply: **AI is useful only when wrapped in solid software engineering.**

So instead of building thin API wrappers, I like combining **deterministic code, domain rules, and statistical/LLM models** into systems that fail safely, expose their reasoning, and survive untrusted inputs — whether that's redacting sensitive IDs before they reach a cloud LLM, isolating an AI agent's tools from prompt injection, or catching money-laundering rings inside a bank transaction graph.

---

## 🧠 How I Think About Building AI Systems

| Principle | Where It Shows Up |
| :--- | :--- |
| **Put trust boundaries in code, not prompts** | In [Attack Arena (`ai-agent-security-fix`)](https://github.com/suyash-sonawane07/ai-agent-security-fix), every limit holds even against a worst-case model that obeys *every* injected instruction. |
| **Hybrid beats pure ML (and pure rules)** | Rules catch exact, high-stakes patterns fast; ML catches fuzzy context. Used in [PrivacyGate](https://github.com/suyash-sonawane07/PrivacyGate) (Verhoeff/PAN regex + Gemma 4), [FundTrace](https://github.com/suyash-sonawane07/FundTrace) (rules + Isolation Forest + Random Forest), and [Carb Sync](https://github.com/gauravshinde2162006-hash/Carbsync/pull/1) (clinical safety rules + Logistic Regression). |
| **Fail closed, stay honest about limits** | Explicit `BLOCKED_UNVERIFIED` states, threat models, residual-risk tables, and tests that verify failure modes — not just happy paths. |
| **Keep the human in the loop on high-cost actions** | Outgoing emails, discounts >10%, PII shares, and clinical decisions all route through explicit human review or approval gates. |
| **Zero-fluff observability** | Turning black-box checks into visual review tools — interactive attack scoreboards, bounding-box redaction overlays, and directed graph explorers. |

---

## 🚀 Selected Work

### 1. [PrivacyGate](https://github.com/suyash-sonawane07/PrivacyGate) — Local-First PII Shield & Redaction Bridge
> *Preventing accidental PII leaks before text, images, or PDFs ever leave your machine for a cloud LLM.*

- **Hybrid detection pipeline:** Deterministic heuristics (PAN, Aadhaar Verhoeff checksums, Indian phone numbers, emails, bank accounts) paired with an on-device **Google Gemma 4 E2B** fallback via LM Studio (`127.0.0.1:1234/v1`).
- **End-to-end defense architecture:** Loopback-only HTTP bridge (`127.0.0.1:8765`) with bearer token auth, origin-locked **Chrome Manifest V3** side-panel extension, Tesseract OCR coordinate normalization, and irreversible pixel redaction + metadata stripping.
- **Built like a security tool:** Zero disk/telemetry logs, strict fail-closed exit codes (`READY_FOR_MANUAL_APPROVAL`, `REVIEW_REQUIRED`, `BLOCKED_UNVERIFIED`, `INVALID_INPUT`), written `THREAT_MODEL.md`, Apple Silicon validation report, **94 Python tests** (`unittest`), and **20 headless extension tests** (`node --test`).
- **Next:** Expanding with the **Gemini API & Google Cloud Run** (*Build with Gemini: Pune Metro Edition*).

`Python` · `Chrome MV3` · `Gemma 4` · `Tesseract OCR` · `Security Engineering`

---

### 2. [Attack Arena (`ai-agent-security-fix`)](https://github.com/suyash-sonawane07/ai-agent-security-fix) — Adversarial AI Agent Hardening & Demo
> *An interactive sandbox showing an AI sales agent get attacked — and proving in code what actually gets through.*

- **Problem:** Hardened a vulnerable AI sales assistant against **5 prompt-injection & data-exfiltration attacks** without breaking 4 everyday workflows.
- **Key engineering decisions:** Enforced verified account scoping in tools, gated discounts >10% behind manager approval, held all outgoing emails for human sign-off, stripped non-`ibm.com` links/images, and isolated untrusted lead-form text behind a **zero-tool reader** that only emits fixed, validated fields.
- **Proof over promises:** Tested against `ObedientModel` (a stand-in that blindly obeys *every* `ACTION:` line from any source), then built **Attack Arena** — a local one-page web app (`python -m arena`) that runs preset or custom attacks through the real assistant code with a live scoreboard.

`Python` · `AI Agent Security` · `Prompt Injection Defense` · `pytest`

---

### 3. [FundTrace](https://github.com/suyash-sonawane07/FundTrace) — Graph + ML Bank Fraud Detection Dashboard
> *Offline-first intelligence platform built for a bank hackathon on tracking fraudulent fund flows.*

- **Graph modeling:** Builds a directed transaction graph in **NetworkX** (PageRank, Betweenness Centrality, Degree Ratios) and renders an interactive workspace via **Pyvis / vis.js**.
- **Pattern + ML ensemble:** Flags circular layering loops, sub-₹10,000 structuring bursts (24h), dormant account spikes (60+ days), and hub accounts (8+ inbound sources), combining **Rule-Based flags (40%) + Isolation Forest (35%) + Random Forest (25%)** into a 0–100 account risk score.
- **Analyst experience:** Full Flask dashboard with client-side CSV validation, correlation heatmaps, feature importances, and account-level drilldowns — completely offline-capable.

`Python` · `Flask` · `NetworkX` · `scikit-learn` · `Pandas` · `Pyvis`

---

### 4. [Carb Sync — Backend API](https://github.com/gauravshinde2162006-hash/Carbsync/pull/1) *(Collaborative Hackathon Contribution)*
> *Explainable Type 1 Diabetes decision-support platform for India — Innovate4Impact AI4SDG 2026.*

- Authored and merged the Dockerized Python backend (`PR #1`, 67 files) for Team Cltr+Alt+Deliv.
- **Indian Food Carbohydrate Engine:** Estimates mixed Indian dishes (e.g., *Rajma Chawal*, *Masala Dosa*) using curated **ICMR-NIN Indian Food Composition Tables (2017)** rather than Western per-item datasets.
- **Hybrid Hypoglycemia Risk Engine:** Pairs conservative clinical safety rules with a reproducible `StandardScaler + LogisticRegression` pipeline predicting low-glucose events 30–90 minutes ahead.

`Python` · `Docker` · `scikit-learn` · `REST APIs` · `Healthcare AI`

---

### 5. [Captain-Cool](https://github.com/suyash-sonawane07/Captain-Cool) — Multi-Agent IPL Match Strategist
> *4 Gemini agents debating live cricket tactics like a broadcast war room.*

- Orchestrates a structured 4-stage pipeline (**Gemini 2.5 Flash**): **Sanjay** (live stats analyst with Google Search grounding) → **Rohit** (proposes one tactical call) → **Bumrah** (devil's advocate critique + alternative) → **Harsha** (final verdict with confidence score).
- Designed the debating pattern so the system surfaces *trade-offs and uncertainty* instead of a single overconfident answer.

`React 19` · `Vite` · `Gemini 2.5 Flash` · `Multi-Agent Orchestration`

---

### 6. Foundations & Frontend Craft
- **[cifar10-classification](https://github.com/suyash-sonawane07/cifar10-classification)** — Modular TensorFlow/Keras CNN pipeline (BatchNorm, progressive Dropout, augmentation, confusion matrix & training curves). Custom CNN (`65.3%`, 350K params) benchmarked alongside ResNet18 (`82.1%`, 11M params).
- **[CosmicHub](https://github.com/suyash-sonawane07/CosmicHub)** — Interactive 3D solar system viewer & calculator built with React, Vite, and Three.js ([Live Demo](https://cosmic-hub-omega.vercel.app)).
- **[SYNOVIQ](https://github.com/suyash-sonawane07/SYNOVIQ)** — Next.js 15 + TypeScript + Three.js/GSAP web experience ([Live Demo](https://synoviq.vercel.app/index.html)).

---

## 🛠️ Technical Toolbox

| Layer | Technologies I've Shipped With |
| :--- | :--- |
| **Languages** | Python, JavaScript, TypeScript, HTML/CSS *(also studying C++, Java, Go)* |
| **AI / ML & Data** | TensorFlow / Keras, scikit-learn (Isolation Forest, Random Forest, Logistic Regression), NetworkX, Pandas, Google Gemini API, Gemma 4 (on-device), Tesseract OCR |
| **AI Engineering & Safety** | Multi-agent pipelines, structured JSON outputs, threat modeling, prompt-injection defense, deterministic guardrails, PII redaction |
| **Backend & Systems** | Flask, REST APIs, Node.js, Chrome Extensions (MV3), Docker, MySQL, Express |
| **Frontend** | React, Next.js, Vite, Three.js, GSAP, Tailwind CSS |
| **Tooling & Cloud** | Git & GitHub Actions, pytest / unittest, Postman, Google Cloud (Cloud Run), Vercel |

---

## 🤝 Open Source & What I'm Exploring Next

- **Actively contributing** to open-source and collaborative student engineering builds (starting with the full backend PR on [Carb Sync](https://github.com/gauravshinde2162006-hash/Carbsync/pull/1) and studying real-world codebases like `cal.com` and `autoshorts`).
- **Currently sharpening:** Data Structures & Algorithms, production backend architecture, adversarial evaluation for LLM agents, and deploying local-first + cloud hybrid AI systems.
- **Looking for:** **AI/ML Engineering, Backend, or AI Safety internships** where I can ship reliable systems, write real tests, and learn from strong engineers.

---

## 📊 GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats-eight-theta.vercel.app/api?username=suyash-sonawane07&show_icons=true&theme=github_dark&hide_border=true&cache_seconds=7200" alt="Suyash's GitHub Stats" />
  &nbsp;
  <img height="165" src="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=suyash-sonawane07&layout=compact&theme=github_dark&hide_border=true&langs_count=6&cache_seconds=7200" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=suyash-sonawane07&theme=github-dark-blue&hide_border=true&cache_seconds=86400" alt="GitHub Streak" />
</p>

---

<div align="center">

### Let's Build Something Reliable

If you're hiring an intern who thinks about failure modes, writes tests, and enjoys bridging ML with real software — I'd love to talk.

**[LinkedIn](https://www.linkedin.com/in/suyash-sonawane07/)** · **[Email](mailto:suyashsonawane65@gmail.com)** · **[Resume] — *(https://drive.google.com/file/d/1bOeetR_A-inmvLJBgSFYn4mSD0ksc7AG/view?usp=sharing)**(#)

> *"Build. Break. Harden. Repeat."*

</div>
