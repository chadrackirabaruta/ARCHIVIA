# ARCHIVIA | Beyond Digitization

**Evidence-aware AI for archival access, verification and discovery**

**Status:** Research proposal and interactive design prototype; implementation pending academic review.

ARCHIVIA explores how digital archives can move beyond scanned documents and basic search. The proposed system preserves archival context, helps researchers discover accessible information, links AI answers to source evidence and supports archivists in investigating potential gaps in collections.

## Proposed workflow

```mermaid
flowchart TD
  A[Permitted document upload] --> B[Archival description and provenance]
  B --> C[OCR and reviewed text]
  C --> D[Search and authorized retrieval]
  D --> E[Evidence-cited AI answer]
  D --> F[Possible gap investigation]
  E --> G[Inspect original source]
  F --> H[Archivist review]
```

## Interactive prototype

[View the demo source](demo/index.html) · [Download the HTML demo](https://raw.githubusercontent.com/chadrackirabaruta/ARCHIVIA/main/demo/index.html)

Download and open `demo/index.html` in a browser. It is a standalone HTML/CSS/JavaScript walkthrough using synthetic records, simulated OCR, evidence answers and role-based workflows. No installation, API key, database or live AI service is required. The simulation demonstrates intended behavior, not backend functionality or evaluated AI accuracy.

## Planned capabilities

- **Ingestion and preservation:** register permitted files, retain originals, compute checksums and preserve collection hierarchy.
- **OCR and search:** extract page-linked text, keep corrected versions and search metadata and OCR.
- **Evidence assistant:** retrieve accessible passages, generate source-cited answers and abstain when evidence is insufficient.
- **Gap review:** flag discontinuities against a documented expected sequence for human investigation; never invent missing records.
- **Governance:** scoped access controls, review decisions and provenance history.

## Proposed technical stack

| Layer | Planned technology |
| --- | --- |
| Web application | Laravel/PHP, Blade and JavaScript; React is an option |
| Relational data | MySQL, archival hierarchy and provenance model |
| Text extraction | Python, Tesseract OCR and background processing |
| Discovery | Metadata and full-text search, optional semantic retrieval |
| AI | Retrieval-augmented generation (RAG), with source citations and uncertainty handling |
| Preservation | Private file storage, SHA-256 integrity checks and audit events |

## Development roadmap

- [x] Research question and project blueprint
- [x] Draft software requirements specification
- [x] Database design and relationships
- [x] Interactive UI prototype using synthetic records
- [ ] Academic review and data-access confirmation
- [ ] Build ingestion, archival hierarchy and search
- [ ] Integrate OCR and evidence-based AI assistance
- [ ] Implement possible-gap review, authorization and audit trails
- [ ] Evaluate retrieval, OCR, evidence quality and usability against a baseline

No production system or live archival data is included in this repository. The design prototype and research outputs are preliminary, and implementation technology and evaluation criteria may change after academic review. Actual archive material will only be used with appropriate authorization.

## Author

[Chadrack Irabaruta](https://github.com/chadrackirabaruta) — Full-stack software developer and Master's student in Archival Science and AI, University of Tuscia.

[Connect on LinkedIn](https://www.linkedin.com/in/irabaruta-chadrack-375999208/)
