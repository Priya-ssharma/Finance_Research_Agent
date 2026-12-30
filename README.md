# Finance Research Agent

### Evidence-Grounded Company Research | Python · Pandas · NumPy · PDF Extraction

A portfolio project that explores a reproducible financial-research workflow using public company disclosures. The current case study focuses on **Reliance Industries Limited (RIL)** and its **Integrated Annual Report FY 2025–26**.

The notebook extracts report text, retrieves passages relevant to financial questions, preserves PDF page references, validates selected financial metrics, and returns a structured answer or a manual-review status when the evidence is insufficient.

> **Current scope:** This is a working research prototype, not yet a fully autonomous AI agent. Its current retrieval and answer pipeline is primarily keyword- and rule-based. LLM integration and a Streamlit interface are planned, not implemented.

## Project Objective

Build a research assistant that can:

- Accept a company-related financial research question.
- Search a source document for relevant passages.
- Preserve source URL, reporting period, and PDF page references.
- Extract and validate selected financial metrics.
- Explain selected reported movements using evidence from the report.
- Flag unsupported questions for manual review instead of inventing an answer.

## Research Case

| Field | Detail |
|---|---|
| Company | Reliance Industries Limited |
| Report | Integrated Annual Report FY 2025–26 |
| Reporting period | 1 April 2025 – 31 March 2026 |
| Primary source | [Official RIL annual report](https://www.ril.com/ar2025-26/index.html) |
| Development environment | Google Colab |

The workflow also records the official [RIL financial reporting page](https://www.ril.com/investors/financial-reporting) as a source for quarterly and full-year disclosures.

## Current Workflow

1. **Load the source report.** The notebook expects the PDF to be available in the Colab runtime as `/content/RIL-Integrated-Annual-Report-2025-26.pdf`.
2. **Extract PDF text.** `pypdf` is used to extract page-level text and retain PDF page numbers.
3. **Build the searchable corpus.** Extracted pages are saved as JSON records with company, reporting period, source file, source URL, PDF page, and text.
4. **Retrieve relevant evidence.** Keyword-based search locates pages and passages related to selected financial metrics and research questions.
5. **Validate selected metrics.** Metric-specific extraction and checks are used to reduce unrelated evidence and identify values that need manual review.
6. **Generate a research response.** The current rule-based research function returns an answer with supporting evidence or a `needs_review` status when it cannot confirm the requested metric.
7. **Prepare report outputs.** The notebook creates evidence, validation, audit, and draft/final report files in the Colab runtime.

## Implemented and Tested

The saved notebook contains executed outputs for the following work:

- Extracted text from all **147 pages** of the supplied annual-report PDF.
- Created a page-level searchable JSON research dataset.
- Built keyword and metric-specific evidence retrieval.
- Created financial-ratio evidence and validation tables.
- Added year-over-year ratio comparison and manual-audit outputs.
- Prepared draft and final RIL research report files.
- Added a research function that returns source-linked answers for selected questions.

The notebook's final saved regression test records:

| Test question | Recorded result |
|---|---|
| Current Ratio, FY 2025–26 | `EVIDENCE_FOUND` |
| Debt-Equity Ratio, FY 2025–26 | `EVIDENCE_FOUND` |
| Net Profit Margin, FY 2025–26 | `EVIDENCE_FOUND` |
| Consolidated revenue, FY 2025–26 | `EVIDENCE_FOUND` |
| Future outlook | `NEEDS_REVIEW` |

These are the results saved in the notebook at the time it was committed. Re-run the notebook to reproduce them in a fresh runtime.

## Run the Project

### 1. Open the Colab notebook

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Priya-ssharma/Finance_Research_Agent/blob/main/Finance_Research_Agent.ipynb)

### 2. Install dependencies

In a local Python environment:

```bash
pip install -r requirements.txt
```

The notebook also installs `pypdf` in its PDF extraction section.

### 3. Provide the annual report PDF

Upload the official RIL FY 2025–26 annual-report PDF to the Colab session and make sure its filename is:

```text
RIL-Integrated-Annual-Report-2025-26.pdf
```

The notebook currently reads it from `/content/`. The PDF and generated `finance_research_output` files are not stored in this repository; they are created or supplied in the Colab runtime.

### 4. Run the notebook from top to bottom

Run the cells in order so the extracted page corpus and research functions are initialized before the tests and report-generation cells.

## Repository Structure

```text
Finance_Research_Agent/
├── Finance_Research_Agent.ipynb
├── README.md
├── requirements.txt
└── docs/
    ├── source_register.md
    └── financial research report template.
```

## Evidence and Research Controls

- Prefer official company disclosures.
- Record reporting periods, units, source URLs, and PDF page references.
- Keep reported facts separate from analytical interpretation.
- Distinguish standalone and consolidated figures; they are not interchangeable.
- Do not treat a keyword match alone as proof that a passage supports an answer.
- Flag missing, conflicting, or unverified evidence.
- Do not present historical annual-report data as live market data.
- Review important figures against the original source before using them.

## Known Limitations and Next Development Steps

- The PDF must currently be uploaded manually to the Colab runtime.
- Search and answer generation are primarily keyword- and rule-based; there is no completed LLM-based agent orchestration yet.
- Some metric mappings and answer rules are defined in the notebook and need to be consolidated into reusable modules.
- The notebook contains development and diagnostic iterations; a cleaner modular Python package and automated tests are future improvements.
- Generated reports and evidence files are not automatically committed back to GitHub.
- Broader source coverage, peer comparisons, valuation analysis, and market-data freshness checks remain future work.
- A Streamlit interface and optional LLM integration are planned.

## Responsible Use

This project is for educational, research, and portfolio purposes. Extracted information and generated summaries may contain errors. Verify important claims against the original company disclosures. This project does not provide personalized investment advice or guarantee investment outcomes.
