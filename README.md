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

  Lightweight baseline check (`results/baseline_overlap_summary.csv`): Ready Semgrep rules (110 violations across 22 files) are included solely as an overlap reference alongside the custom rules (161 violations across 19 files; 17 overlapping files).  
