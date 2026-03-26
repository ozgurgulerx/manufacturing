# Manufacturing

Workshop-ready GitHub Pages documentation for industrial and manufacturing AI traction, centered on OYAK's heavy manufacturing context.

## Overview

This repository packages a customer-facing narrative into a static documentation site. It combines:

- OYAK traction signals already visible in public and internal research notes
- Benchmark patterns from steel, mining, and metallurgy peers
- A Microsoft-oriented architecture and positioning layer
- An ideation canvas for workshop prioritization

## Local Development

### Prerequisites

- Python 3.11 or newer
- `pip`

### Install

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Run

```bash
mkdocs serve
```

### Build

```bash
mkdocs build
```

## Structure

```text
manufacturing/
├── docs/                    # MkDocs content
├── .github/workflows/       # GitHub Pages deployment
├── mkdocs.yml               # Site configuration
├── requirements.txt         # Documentation dependencies
└── README.md
```

## Notes

- The site is documentation-only in v1.
- Raw PDFs and PowerPoint files stay outside the repo; this repo contains curated markdown only.
- The implementation mirrors the deployment pattern used in the sibling `treasury` project, but replaces finance-specific structure with manufacturing-specific content classes and workshop artifacts.
