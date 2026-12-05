# Problem Formulation & Data Curation Notes

> **Status:** Working draft (Phase 1 — Data Curation & Problem Formulation)

## 1. Objective

Build a reproducible, end-to-end virtual unwrapping pipeline for the [Vesuvius Challenge](https://scrollprize.org/) that takes 3D X-ray micro-CT scroll volumes as input and outputs:

1. **Accurate 3D papyrus sheet reconstructions** (minimizing sheet-jumping, tears, and missed wraps), and
2. **High-signal 2D ink probability maps** sampled across the reconstructed papyrus surfaces.

## 2. Data Curation Plan

### 2.1 Data Sources
- Official Vesuvius Challenge public scroll CT volumes (e.g., synchrotron X-ray micro-CT scans in Zarr / TIFF formats).
- Annotated surface segments (meshes / volumetric sheet masks) for 3D segmentation supervision.
- Labeled ink masks from fragments and unwrapped scroll segments for ink detection supervision.

### 2.2 Curation & Quality Checks
- **Resolution & Normalization:** Standardize voxel spacing metadata across beamlines/scans and record per-volume intensity distributions (16-bit / 8-bit scaling, outlier clipping).
- **Storage & I/O:** Use chunked Zarr arrays for random 3D patch extraction during training and tiled inference.
- **Label Verification:** Visually audit alignment between CT sub-volumes, surface normals, and ink ground-truth masks before training.
- **Leakage Prevention:** Enforce spatially disjoint train/validation/test splits (by scroll, fragment, or non-overlapping physical sub-regions with buffer margins) so overlapping 3D patches never leak across splits.

## 3. Modeling Formulation

### Stage A: 3D Surface Segmentation & Sheet Reconstruction
- **Input:** Local 3D CT sub-volume $V \in \mathbb{R}^{D \times H \times W}$.
- **Targets:** Papyrus sheet occupancy, sheet boundary/surface distance, and local surface normal / orientation fields to discourage jumping between adjacent tightly-packed wraps.
- **Post-processing:** Manifold tracing / mesh extraction and UV flattening into 2D surface coordinate grids.

### Stage B: Ink Detection on Reconstructed Surfaces
- **Input:** Surface-aligned 3D sub-volume (stack of slices offset along the local surface normal around the reconstructed sheet).
- **Target:** Pixel-wise ink probability map $P(\text{ink} \mid x, y)$.
- **Key Challenge:** Robustness to small surface-tracking errors ($\pm$ several voxels along the normal), papyrus fiber orientation, and scan-to-scan domain shift.

### End-to-End Coupling
- Evaluate how surface segmentation error propagates into ink detection recall.
- Explore normal-jitter augmentation during ink training and ink-aware refinement of local surface offsets.

## 4. Evaluation Metrics (Planned)

- **Segmentation:** Volumetric Dice / IoU, surface distance (Chamfer / Hausdorff), and topological continuity (sheet-jump rate).
- **Ink Detection:** $F_{0.5}$ score, PR-AUC / ROC-AUC, and qualitative character legibility on held-out scroll regions.
