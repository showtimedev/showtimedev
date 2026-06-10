<div align="center">

  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=3200&pause=900&color=2F81F7&center=true&vCenter=true&width=620&lines=AI+Evaluation+%26+Python+Backend+Engineer;OCR+%E2%86%92+Extraction+%E2%86%92+LLM+Review+%E2%86%92+Human+Validation;I+break+model+outputs+for+a+living." alt="typing intro" />

  # Hey, I'm Shouken 👋

  **I build document-intelligence systems — and evaluate the AI inside them, daily.**

  Founder of an insurance-tech platform that turns messy carrier PDFs into structured, validated data. The interesting part of my job: deciding when *not* to trust a model.

  [![Portfolio](https://img.shields.io/badge/Portfolio-shouken.dev-1f6feb?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.shouken.dev)
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-shouken-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shouken/)
  [![Ovrscope](https://img.shields.io/badge/Ovrscope-live-2ea043?style=for-the-badge&logo=fastapi&logoColor=white)](https://ovrscope.com)

  <sub>📍 Denver, CO · Remote (UTC−7) · EN native · JP proficient · ES conversational</sub>

</div>

---

## 🔬 What I do

- **Document intelligence in production** — OCR pipelines for insurance Statements of Loss, validated across thousands of carrier PDFs in 5+ formats, flagging missed and underpaid line items against a proprietary building-code database
- **LLM & vision-model evaluation** — rubric-based scoring for correctness, completeness, instruction-following, hallucination risk, and format compliance; documented failure modes get converted into better prompts, schemas, and validation logic
- **Human-in-the-loop systems** — confidence scoring that routes low-trust extractions to human review instead of pretending models are always right
- **Reproducible eval environments** — Dockerized, pinned, pytest-verified; "passes" means the same thing on every machine

> My favorite class of bug: output that *looks* right. High OCR confidence on a transposed digit.
> A hallucinated line item that matches the document's pattern. Code that imports an API that never existed.
> Catching those is the whole job.

---

## 🛠 Featured work

| Project | What it proves | Stack |
|---|---|---|
| **[python-evaluation-sandbox](https://github.com/showtimedev/python-evaluation-sandbox)** | Reproducible Dockerized test environments + a documented broken-dependency debugging exercise (`make break` → fix it) | Python · Docker · pytest · Hypothesis |
| **[ocr-statement-extraction](https://github.com/showtimedev/ocr-statement-extraction)** | Full pipeline: synthetic PDF → parse → validate → confidence-score → human review queue. Min-not-mean scoring, arithmetic reconciliation | Python · pdfplumber · Pydantic |
| **[llm-output-evaluation-samples](https://github.com/showtimedev/llm-output-evaluation-samples)** | Six hand-written model-output evaluations against a 6-criterion rubric, with a failure taxonomy | Rubric design · Model comparison |
| **[llm-comparison-dashboard](https://llm-comparison-dashboard-shouken.netlify.app)** 🔗 *live* | Side-by-side model comparison with a scoring matrix + JSON export — works with zero API keys (demo mode) | JavaScript · Netlify |
| **[Ovrscope](https://ovrscope.com)** 🔗 *live* | The production platform: end-to-end insurance supplement generation with LLM-assisted review + human-in-the-loop validation | FastAPI · OCR · AWS · Vercel |
| **[SHO](https://sho-sigma.vercel.app)** 🔗 *live* | Interactive e-commerce concept site shipped solo, concept to deploy — frontend execution + product/UX judgment | JavaScript · AI video · Vercel |

---

## ⚙️ Stack

**Daily drivers**

<img src="https://skillicons.dev/icons?i=python,javascript,typescript,fastapi,flask,docker,postgres,sqlite,git&perline=9" alt="core stack" />

**Ship & run**

<img src="https://skillicons.dev/icons?i=aws,vercel,netlify,nodejs,github,vscode&perline=9" alt="infra and tools" />

**AI tooling** — Claude Code · Cursor · Windsurf — *AI-accelerated, human-verified. Every generated line gets reviewed, tested, and owned.*

---

## 🧭 Areas of interest

- LLM output evaluation & benchmark design
- OCR / document understanding & data extraction
- Failure-mode analysis (the taxonomy of plausible-but-wrong)
- Backend systems that admit what they don't know

---

## 🎓 Background

CS coursework at the University of Colorado Boulder · Harvard CS50 (2023) · Building production AI systems solo since early 2025 — architecture, backend, evaluation, and QA all owned end to end.

---

<div align="center">

*Most of my production work lives in private repos — the pinned projects below are public, runnable proofs of the same patterns.*

**Open to:** AI evaluation · LLM training · Python backend · document-intelligence contracts

</div>
