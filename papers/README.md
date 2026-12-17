# Knowledge-base papers

The research PDFs used as the agents' knowledge base are third-party publications and are **not** redistributed in this repository.

To reproduce the runs, download the papers from their publishers / arXiv and place them here using this layout:

```
papers/
├── General Healthcare/
│   ├── Adaptive Reasoning Language Agents.pdf
│   ├── Agents in Clinic.pdf
│   ├── Autonomous Agents 2024 in medicine.pdf
│   ├── LLM Agents in Medicine.pdf
│   ├── MedAide.pdf
│   ├── Multimodal in healthcare.pdf
│   ├── Polaris LLM Constellation.pdf
│   ├── Systematic Review LLM Apps.pdf
│   ├── Transformative impact of LLM in Medicine.pdf
│   └── yang-et-al-2024-application-of-large-language-models-in-disease-diagnosis-and-treatment.pdf
└── Structured EHR/
    ├── CBR-SQL.pdf
    ├── DRUGEHR.pdf
    ├── EHR Paper.pdf
    ├── EHR-2.pdf
    ├── EHR-3.pdf            # EHRSQL 2024 shared task overview (default input in the notebook)
    ├── Pneuma-origin.pdf
    ├── Pneuma-origin-2.pdf
    └── fdata-07-1371680.pdf
```

The notebook reads one paper by default (`pdf_path`); point it at any other PDF in this folder to run the pipeline on a different topic. Total size of the original collection: about 36 MB (18 PDFs).
