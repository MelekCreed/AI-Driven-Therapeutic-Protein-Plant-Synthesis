# Plant DNA Intelligence - Streamlit Demo

Minimal and production-ready repository focused on the final Streamlit application.

## What this project does

- Builds a proxy-expression dataset from UniProt proteins.
- Compares naive vs host-optimized DNA designs.
- Trains and compares ML surrogate regressors on sequence + structure descriptors.
- Evaluates ML with protein-grouped splits to avoid accession leakage between train, validation, and test.
- Keeps target-derived columns out of model training and reports feature roles, constants, baseline comparison, and selection rationale.
- Uses stochastic-but-reproducible codon optimization so optimized CAI improves over naive translation without being forced to 1.0.
- Visualizes results in a single Streamlit application.

## Repository scope

This cleaned repository keeps only what is required to:

- run the Streamlit app,
- run the backend pipeline.

Generated artifacts under `outputs/` (including `outputs/datasets/`) are not tracked in git for this branch. Keep them locally or regenerate them as needed. Other runtime outputs such as logs, caches, temporary folders, and test-run artifacts should be treated as generated files and can be safely regenerated.

## Quick start

```bash
pip install -r requirements.txt
streamlit run app/streamlit_app.py
```

## Optional: regenerate artifacts

```bash
python main.py --keyword receptor --protein-limit 180 --train
```

This writes updated files into outputs/datasets and refreshes latest_run_manifest.json.

## Run checks

```bash
python -m unittest discover -s tests
```

## Main files and folders

- app/streamlit_app.py: Streamlit frontend
- main.py: backend pipeline entry point
- dataset_builder/: dataset, features, structure and training pipeline
- src/codon_analysis.py: codon optimization and codon metrics
- data/codon_tables/codon_data.py: codon usage reference tables
- outputs/datasets/: generated artifacts loaded by the app (local, ignored by git)

## Notes

- The ML target is a simulated proxy score for comparative decision support.
- The model is a surrogate for this proxy score, not a wet-lab expression predictor.
- Current training uses grouped holdout evaluation by protein accession and compares each candidate against a dummy mean baseline.
- Outputs are exploratory and not wet-lab validated biological measurements.
