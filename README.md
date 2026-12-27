# ORBITGUARD

**An experimental AI research framework for satellite telemetry analysis and infrastructure resilience.**

ORBITGUARD is an early-stage research project exploring machine learning for unusual-pattern analysis in satellite-style telemetry. Its research direction includes uncertainty-aware assessment, cross-system generalisation, explainable evidence and infrastructure-resilience analysis.

## Project status

**Version:** 0.1 — experimental prototype  
**Current stage:** Synthetic-data baseline

## Current capabilities

- Generates illustrative synthetic telemetry.
- Visualises telemetry channels.
- Creates rolling-window statistical features.
- Trains an Isolation Forest baseline.
- Compares model flags with synthetic labels.
- Provides a review-priority view.

## Important limitations

This version uses synthetic data, not real spacecraft telemetry. It is not operational satellite software. An anomaly flag does not establish a hardware fault, cyber incident, cause or threat. Model scores are not calibrated probabilities.

Do not connect this research prototype to live satellite control systems.

## Getting started

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `ORBITGUARD_v0_1.ipynb`.
3. Run the notebook from top to bottom.
4. Review the plots and evaluation output.

## Roadmap

- [x] v0.1: Synthetic telemetry pipeline and Isolation Forest baseline
- [ ] v0.2: Public satellite dataset ingestion
- [ ] v0.3: Time-aware evaluation
- [ ] v0.4: Uncertainty estimation and abstention experiments
- [ ] v0.5: Evidence-based explanations
- [ ] v0.6: Cross-mission generalisation experiments
- [ ] v0.7: Resilience analytics and integrated dashboard

These are research goals, not completed capabilities.

## Repository structure

```text
orbitguard/
├── ORBITGUARD_v0_1.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Next milestone

Use a documented public satellite telemetry dataset, follow its licence and citation requirements, and reproduce a baseline before claiming improvements.

Starting points:
- [ESA Anomaly Dataset](https://github.com/esa/anomaly-dataset)
- [ESA-ADB benchmark](https://github.com/kplabs-pl/ESA-ADB)

## Research principles

Reproducibility, honest reporting, clear separation of synthetic and real data, human review for ambiguous results, and use of authorised datasets.
