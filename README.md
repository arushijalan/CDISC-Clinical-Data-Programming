# Clinical Programming Portfolio

> Building practical clinical programming skills through hands-on projects using R, SAS, Pharmaverse, and CDISC concepts.

## About

This repository contains practical clinical programming projects developed as part of my learning journey toward statistical and clinical programming roles in the pharmaceutical industry.

Each project focuses on solving real-world problems using reproducible workflows, clear documentation, and industry-relevant concepts.

## Tech Stack

- R
- SAS (Learning)
- Python
- SQL
- Pharmaverse
- Git & GitHub

## Roadmap

- [x] Clinical Trial Analytics *(see the separate [oncology-trial-analytics](https://github.com/Mann2206/oncology-trial-analytics) repo)*
- [ ] Clinical Data Validation
- [x] CDISC (SDTM & ADaM) *(partial - see [`reports/sdtm_adam_ae_summary`](reports/sdtm_adam_ae_summary))*
- [ ] Pharmaverse Workflows *(next step: rebuild the ADSL/ADAE derivation using the `{admiral}` package)*
- [x] Tables, Listings & Figures (TLFs) *(partial - one AE summary table + chart so far)*
- [ ] End-to-End Clinical Programming Project

## Projects

### SDTM → ADaM → AE Summary Table
A small, complete pipeline from raw SDTM domains (DM, EX, AE - real CDISC
Pilot 01 data) to a derived ADSL/ADAE to one clinical-trial-style summary
table and chart. Built to be fully explainable end to end, not just run.
See [`reports/sdtm_adam_ae_summary/README.md`](reports/sdtm_adam_ae_summary/README.md)
for the write-up, and [`scripts/sdtm_adam_ae_summary/`](scripts/sdtm_adam_ae_summary)
for the three R scripts.

## Repository Structure

```text
projects/
datasets/
scripts/
notebooks/
reports/
resources/
```

---

New projects will be added as my clinical programming skills continue to grow.
