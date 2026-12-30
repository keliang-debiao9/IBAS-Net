IBAS-Net
Identifiability-Guided Adaptive Band Selection for Multispectral Thermometry

This anonymous repository contains the Python implementation of IBAS-Net, a physics-constrained framework for temperature–emissivity identifiability-guided adaptive spectral band selection. The package includes model components, spectral data processing utilities, experimental configurations, evaluation scripts, comparison methods, and unit tests.
Repository Structure
.
├── config/
│   └── study.json
├── logs/
│   ├── SYNTHETIC_trace.jsonl
│   ├── archive_data_audit.json
│   └── unit_tests.txt
├── scripts/
│   ├── analyze_model.py
│   ├── prepare_data.py
│   ├── run_controls.py
│   ├── run_study.py
│   └── summarize_results.py
├── src/
│   └── ibasnet/
│       ├── __init__.py
│       ├── archives.py
│       ├── controls.py
│       ├── data.py
│       ├── model.py
│       ├── neural_controls.py
│       ├── physics.py
│       └── training.py
├── tests/
│   └── test_contracts.py
├── .gitignore
├── requirements.txt
└── README.md
Core Implementation
File	Description
src/ibasnet/__init__.py	Package initialization.
src/ibasnet/archives.py	Data archive acquisition, checksum verification, and safe extraction utilities.
src/ibasnet/data.py	Spectral data loading, virtual channel construction, spectral grouping, and fold allocation.
src/ibasnet/model.py	IBAS-Net architecture, adaptive band selection, temperature and emissivity estimation, and stopping mechanisms.
src/ibasnet/physics.py	Planck radiance calculations, physical forward modeling, Jacobian computation, and Fisher information-based identifiability analysis.
src/ibasnet/training.py	Model training, loss computation, fold-specific preprocessing, prediction, and uncertainty calibration utilities.
src/ibasnet/controls.py	Conventional regression, numerical inversion, and static information-based band selection methods.
src/ibasnet/neural_controls.py	Neural network comparison architectures and their training and prediction utilities.
Experimental Scripts
File	Description
scripts/prepare_data.py	Data acquisition, archive auditing, preprocessing, and spectral harmonization.
scripts/run_study.py	Experimental entry points for grouped cross-validation, external evaluation, configuration search, and ablation settings.
scripts/run_controls.py	Execution of baseline and comparison methods.
scripts/summarize_results.py	Metric aggregation and paired statistical analysis utilities.
scripts/analyze_model.py	Model analysis and checkpoint-based diagnostic utilities.
Configuration, Testing, and Supporting Files
File or directory	Description
config/study.json	Study configuration, spectral channel settings, and experimental parameters.
tests/test_contracts.py	Unit tests for spectral response normalization, data grouping, and safe archive extraction.
logs/archive_data_audit.json	Public data archive audit record.
logs/unit_tests.txt	Unit-test log.
logs/SYNTHETIC_trace.jsonl	Synthetic logging trace for documenting the intended execution workflow; not an empirical training log.
requirements.txt	Python dependency specifications.
.gitignore	Version-control exclusion rules.
README.md	Repository overview and file descriptions.
The repository contains source code, configuration files, scripts, tests, and supporting records. Raw datasets and trained model checkpoints are not bundled in the archive.
