<div align="center">

  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=3200&pause=900&color=2F81F7&center=true&vCenter=true&width=620&lines=AI+Evaluation+%26+Python+Backend+Engineer;OCR+%E2%86%92+Extraction+%E2%86%92+LLM+Review+%E2%86%92+Human+Validation;I+break+model+outputs+for+a+living." alt="typing intro" />

# Shouken Lopez-Itomura

**AI evaluation & Python backend · document intelligence · OCR**

I turn messy carrier PDFs into structured, validated data. I also spend a lot of time checking model output and deciding when not to trust it. That second part is most of the job.

[shouken.dev](https://www.shouken.dev) · [ovrscope.com](https://ovrscope.com) · [LinkedIn](https://www.linkedin.com/in/shouken/) · [email](mailto:lopez.shouken@icloud.com)

<sub>Denver, CO · Remote (UTC−7) · EN native · JP proficient · ES conversational</sub>

</div>

---

## What I do

- **Document intelligence in production.** OCR pipelines for insurance Statements of Loss. Tested on thousands of carrier PDFs across 5+ formats. They flag missed and underpaid line items against a building-code database.
- **LLM & vision-model evaluation.** I score model output on correctness, completeness, instruction-following, hallucination risk, and format. When something fails, that failure turns into a better prompt, schema, or validation rule.
- **Human-in-the-loop systems.** Low-confidence extractions get routed to a person. The model doesn't get the final say when it isn't sure.
- **Reproducible eval environments.** Docker, pinned deps, pytest. "Passes" means the same thing on every machine.

> My favorite bugs are the ones that look right. High OCR confidence on a
> transposed digit. A hallucinated line item that fits the document's pattern.
> Code that imports an API that never existed. Catching those is the whole job.

---

## Featured work

| Project | What it proves | Stack |
|---|---|---|
| [python-evaluation-sandbox](https://github.com/showtimedev/python-evaluation-sandbox) | Reproducible Dockerized test environments, plus a broken-dependency exercise (`make break`, then fix it) | Python · Docker · pytest · Hypothesis |
| [ocr-statement-extraction](https://github.com/showtimedev/ocr-statement-extraction) | Full pipeline. Synthetic PDF in, parsed, validated, confidence-scored, low rows sent to a review queue. Min-not-mean scoring, arithmetic reconciliation | Python · pdfplumber · Pydantic |
| [llm-output-evaluation-samples](https://github.com/showtimedev/llm-output-evaluation-samples) | Six hand-written model-output evaluations against a 6-criterion rubric, with a failure taxonomy | Rubric design · Model comparison |
| [llm-comparison-dashboard](https://llm-comparison-dashboard-shouken.netlify.app) *(live)* | Side-by-side model comparison with a scoring matrix and JSON export. Runs with zero API keys in demo mode | JavaScript · Netlify |
| [Ovrscope](https://ovrscope.com) *(live)* | The production platform. End-to-end insurance supplement generation with LLM-assisted review and human-in-the-loop validation | FastAPI · OCR · AWS · Vercel |
| [SHO](https://sho-sigma.vercel.app) *(live)* | Interactive e-commerce concept, shipped solo from idea to deploy. Frontend and product judgment | JavaScript · AI video · Vercel |

---

## Stack

<img src="https://skillicons.dev/icons?i=python,javascript,typescript,fastapi,flask,docker,postgres,sqlite,git&perline=9" alt="core stack" />

<img src="https://skillicons.dev/icons?i=aws,vercel,netlify,nodejs,github,vscode&perline=9" alt="infra and tools" />

**AI tooling:** Claude Code · Cursor · Windsurf · Kiro · Antigravity. I use these every day to move faster. Every line still gets reviewed, tested, and owned.

---

## Interests

- LLM output evaluation and benchmark design
- OCR, document understanding, and data extraction
- Failure-mode analysis. The taxonomy of plausible-but-wrong
- Backend systems that admit what they don't know

---

<div align="center">
<sub>

Most of my production work lives in private repos. The pinned projects are public, runnable proofs of the same patterns.

**Open to:** AI evaluation · LLM training · Python backend · document-intelligence contracts

</sub>
</div>
