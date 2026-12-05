# scrollprize-build

**Status:** Ongoing Competition Build — **Phase 1: Data Curation & Problem Formulation**  
**Competition:** [Vesuvius Challenge](https://scrollprize.org/)  
**Focus:** End-to-end virtual unwrapping (3D surface segmentation + ink detection)

## Overview

`scrollprize-build` is an open, work-in-progress research and engineering repository for the [Vesuvius Challenge](https://scrollprize.org/) — the international machine learning and computer vision competition dedicated to virtually unrolling and reading the carbonized Herculaneum papyrus scrolls from high-resolution 3D X-ray micro-CT scans.

This repository is currently in the **data curation and problem formulation** phase. We are assembling reproducible data pipelines, defining spatial train/validation splits to prevent volumetric leakage, and formalizing the modeling objectives for end-to-end virtual unwrapping before scaling into baseline training and competition submissions.

> **Update Cadence (Note for Reviewers):** Because the Vesuvius Challenge is an active, ongoing competition, **code and experimental weights are not pushed in real time**. Active exploration and iteration happen privately between checkpoints; this repository is updated at each completed milestone below (and alongside open-source Progress Prize / competition releases).

## Problem Formulation

Virtually reading an unopened Herculaneum scroll from 3D synchrotron CT volumes breaks down into two tightly coupled stages that we aim to unify end-to-end:

1. **3D Surface Segmentation & Flattening**
   - Identify tightly wound, cracked, and fused papyrus sheets inside dense 3D X-ray volumes.
   - Reconstruct continuous, non-self-intersecting 2D sheet manifolds (meshes / UV surfaces) from 3D volumetric predictions without sheet-jumping across adjacent layers.
2. **Ink Detection & Character Recovery**
   - Extract subtle carbon-based ink signals from thin sub-volumes sampled along the reconstructed papyrus surfaces (capturing fiber-level texture, crackle patterns, and low-contrast density variations).
   - Produce readable 2D ink probability maps and support downstream character/column recovery.

See [docs/problem-formulation.md](docs/problem-formulation.md) for the working design notes on data curation, split strategy, and evaluation criteria.

## Competition Milestone Timeline

Updates to this repository are synced at the following milestone checkpoints, aligned with the Vesuvius Challenge's ongoing monthly Progress Prizes and scroll-unwrapping tracks:

| Milestone | Target Window | Scope & Public Repo Deliverable | Status |
| :--- | :--- | :--- | :--- |
| **M0 — Initialization** | Dec 2026 | Repository setup, architecture outline, and problem formulation notes | Complete |
| **M1 — Data Curation & Validation Harness** | Dec 2026 – Jan 2027 | Public scroll volume catalog, chunked Zarr/TIFF data loaders, QA scripts, and leakage-free spatial train/val splits | **In Progress** |
| **M2 — 3D Surface Segmentation Baseline** | Jan – Feb 2027 | Reproducible 3D sheet-segmentation baseline, mesh/UV flattening scripts, and volumetric/topological benchmark metrics | Planned |
| **M3 — Ink Detection Baseline** | Feb – Mar 2027 | Surface-aligned 2.5D/3D ink detection baseline, $F_{0.5}$ / PR-AUC evaluation harness, and qualitative readability checks | Planned |
| **M4 — End-to-End Virtual Unwrapping** | Mar – Apr 2027 | Coupled segmentation-to-ink pipeline, normal-jitter robustness, and scalable tiled inference across full scroll sub-volumes | Planned |
| **M5 — Competition & Progress Prize Release** | Apr 2027+ | Cleaned inference pipelines, reproducible configs, and open-source write-ups aligned with Vesuvius Challenge submissions | Planned |

*Each milestone will be tagged and documented in this repository upon completion.*

## Planned Repository Structure

```text
scrollprize-build/
├── configs/                # Experiment, dataset, and pipeline configurations
├── data/                   # Local data directory (gitignored; raw/processed volumes)
├── docs/                   # Problem formulation, data notes, and experiment logs
├── notebooks/              # Exploratory data analysis and volumetric QA notebooks
├── src/
│   └── scrollprize_build/  # Core data loading, segmentation, and ink detection modules
├── pyproject.toml          # Python package and dependency metadata
└── README.md
```

## References

- Official Competition Portal: [https://scrollprize.org/](https://scrollprize.org/)

## License

MIT — see [LICENSE](LICENSE).
