<div align="center">

  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=3200&pause=900&color=2F81F7&center=true&vCenter=true&width=620&lines=AI+Evaluation+%26+Python+Backend+Engineer;OCR+%E2%86%92+Extraction+%E2%86%92+LLM+Review+%E2%86%92+Human+Validation;I+break+model+outputs+for+a+living." alt="typing intro" />

# Shouken Lopez-Itomura

**AI evaluation & Python backend · document intelligence · OCR**

I build systems that turn messy carrier PDFs into structured, validated data — and I break model outputs for a living. The interesting part of the job is deciding when *not* to trust a model.

[shouken.dev](https://www.shouken.dev) · [ovrscope.com](https://ovrscope.com) · [LinkedIn](https://www.linkedin.com/in/shouken/) · [email](mailto:lopez.shouken@icloud.com)

<sub>Denver, CO · Remote (UTC−7) · EN native · JP proficient · ES conversational</sub>

</div>

---

## What I do

- **Document intelligence in production.** OCR pipelines for insurance Statements of Loss, validated across thousands of carrier PDFs in 5+ formats, flagging missed and underpaid line items against a proprietary building-code database.
- **LLM & vision-model evaluation.** Rubric-based scoring for correctness, completeness, instruction-following, hallucination risk, and format compliance. Documented failure modes become better prompts, schemas, and validation logic.
- **Human-in-the-loop systems.** Confidence scoring that routes low-trust extractions to human review instead of pretending models are always right.
- **Reproducible eval environments.** Dockerized, pinned, pytest-verified. "Passes" means the same thing on every machine.

> My favorite class of bug: output that *looks* right. High OCR confidence on a
> transposed digit. A hallucinated line item that matches the document's pattern.
> Code that imports an API that never existed. Catching those is the whole job.

---

## Featured work

| Project | What it proves | Stack |
|---|---|---|
| [python-evaluation-sandbox](https://github.com/showtimedev/python-evaluation-sandbox) | Reproducible Dockerized test environments, plus a documented broken-dependency exercise (`make break`, then fix it) | Python · Docker · pytest · Hypothesis |
| [ocr-statement-extraction](https://github.com/showtimedev/ocr-statement-extraction) | Full pipeline: synthetic PDF → parse → validate → confidence-score → human review queue. Min-not-mean scoring, arithmetic reconciliation | Python · pdfplumber · Pydantic |
| [llm-output-evaluation-samples](https://github.com/showtimedev/llm-output-evaluation-samples) | Six hand-written model-output evaluations against a 6-criterion rubric, with a failure taxonomy | Rubric design · Model comparison |
| [llm-comparison-dashboard](https://llm-comparison-dashboard-shouken.netlify.app) *(live)* | Side-by-side model comparison with a scoring matrix and JSON export. Works with zero API keys via demo mode | JavaScript · Netlify |
| [Ovrscope](https://ovrscope.com) *(live)* | The production platform: end-to-end insurance supplement generation with LLM-assisted review and human-in-the-loop validation | FastAPI · OCR · AWS · Vercel |
| [SHO](https://sho-sigma.vercel.app) *(live)* | Interactive e-commerce concept shipped solo, concept to deploy. Frontend execution and product judgment | JavaScript · AI video · Vercel |

---

## Stack

<img src="https://skillicons.dev/icons?i=python,javascript,typescript,fastapi,flask,docker,postgres,sqlite,git&perline=9" alt="core stack" />

<img src="https://skillicons.dev/icons?i=aws,vercel,netlify,nodejs,github,vscode&perline=9" alt="infra and tools" />

**AI tooling:** Claude Code · Cursor · Windsurf · Kiro · Antigravity. I use these daily to move faster; every generated line still gets reviewed, tested, and owned.

---

## Interests

- LLM output evaluation and benchmark design
- OCR, document understanding, and data extraction
- Failure-mode analysis — the taxonomy of plausible-but-wrong
- Backend systems that admit what they don't know

---

<div align="center">
<sub>

Most of my production work lives in private repos. The pinned projects are public, runnable proofs of the same patterns.

**Open to:** AI evaluation · LLM training · Python backend · document-intelligence contracts

</sub>
</div>
