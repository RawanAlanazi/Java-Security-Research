# Java Secure Coding Guidelines – Semgrep Artifact

This repository contains the research artifact for evaluating developer adherence to the Oracle Java Secure Coding Guidelines across 60 open-source Java source files using predefined and custom Semgrep YAML rules.

## Repository Structure
- `rules/` – 11 custom Semgrep (`.yml`) rules corresponding to the 11 security categories.
- `dataset/` – The 60 evaluated Java source files collected from public GitHub repositories.
- `results/` – Aggregated violation counts and verification summaries.

## Environment & Reproduction
- **Static Analysis Tool:** Semgrep CLI (`1.157.0`)
- **Example Command:**
  ```bash
  semgrep --config rules/ dataset/
