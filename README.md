# PointGraph-SLAM (ARIS course-paper release)

This repository is the reproducibility package for **“PointGraph-SLAM: Globally Consistent Dense Monocular SLAM with Learned Matching.”** It contains the English CVPR 2026-format paper, the core implementation overlays, machine-readable experimental results, figures, and the ARIS research artifacts used to turn the undergraduate thesis into a scoped paper.

## Submission files

- Final paper: `PointGraph_SLAM_CVPR2026_Final.pdf`
- Complete code and paper-source archive: `PointGraph-SLAM-ARIS-Code.zip`

## ARIS and template provenance

The research and paper-writing workflow follows [ARIS (Auto-claude-code-research-in-sleep)](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep). The manuscript uses the official [CVPR 2026 author kit](https://github.com/cvpr-org/author-kit/archive/refs/tags/CVPR2026-v1%28latex%29.zip). The final manuscript contains eight body pages, followed by references on page nine.

## Package contents

The ZIP archive contains:

- `paper/`: final PDF, complete CVPR LaTeX source, bibliography, and figures.
- `code/`: SLAM3R model extension and confidence-gated sparse global alignment backend.
- `results/`: source CSV files for trajectory, reconstruction, and throughput results.
- `scripts/`: figure-generation utilities.
- `aris_artifacts/`: narrative report, paper plan, acceptance contract, experiment log, citation audit, and claim audit.

## Reproduction notes

The implementation files are overlays for the upstream [SLAM3R](https://github.com/PKU-VCL-3DV/SLAM3R) and [MASt3R](https://github.com/naver/mast3r) repositories rather than redistributed third-party repositories. Follow their official environment and checkpoint instructions, then place the overlay files at the corresponding model and sparse-alignment locations. Dataset files and pretrained checkpoints are not redistributed.

## License

The CVPR author-kit files retain their original license. The overlay code derives from the upstream SLAM3R/MASt3R ecosystems and must be used under the corresponding upstream licenses. Experimental results and paper text are provided for academic course use.
