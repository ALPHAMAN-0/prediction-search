# Predictry docs

Predictry (package name `prediction-search`) is one search bar across prediction markets. It searches Polymarket, Kalshi and Manifold Markets and shows prices side by side. This folder holds the project documentation. It is written from the code as it is on 2026-12-05.

## What is here

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/](adr/README.md) | Architecture decision records (ADRs) in Nygard style, plus a blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirement, design, code, tests, status |

Start with the arc42 index for the big picture. Read the ADR index for the reasons behind the main choices.

## Docs as code

These rules apply to every change in this repository.

- Docs live in the repo next to the code. They are plain Markdown, with Mermaid diagrams for pictures.
- A change to behaviour, structure, configuration or deployment changes the matching doc in the same pull request as the code.
- A new architectural decision gets a new ADR in [adr/](adr/README.md). Use [adr/template.md](adr/template.md).
- An accepted ADR is never rewritten. To change a decision, write a new ADR that supersedes it, and mark the old one as superseded.
- Every new requirement gets a row in the [RTM](requirements/traceability-matrix.md). The row links to its design, its code and its tests.
- Docs must match the code. If the README and the code disagree, the code is the source of truth, and the README should be fixed in the same change.
