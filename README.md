# Sperm Whale Click Detection (Practical Exam Part A)

Detect, extract and analyse sperm-whale clicks from hydrophone recordings
(HYDRO7.wav, HYDRO8.wav).

## Project layout

```
.
├── sperm_whale.py          # reusable module (all functions)
├── analysis.ipynb          # Jupyter/Colab notebook (4 classes)
├── make_notebook.py        # regenerates analysis.ipynb
├── make_report.py          # regenerates rapport.docx
├── tests/                  # pytest unit tests
├── outputs/                # generated figures and reports
├── pyproject.toml
├── requirements.txt
└── LICENSE
```

## Install

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run

```bash
python sperm_whale.py
```

Or open `analysis.ipynb` in Jupyter/Colab and run all cells.

## Test

```bash
pytest
```

## Requirements

numpy, scipy, matplotlib, scikit-learn, jupyter
