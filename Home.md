# Home

Welcome to the yHHS project wiki.

`yHHS` is a Python-based tool designed to analyze LTE (Long-Term Evolution) IQ captures. It processes a raw IQ data file to extract key broadcast parameters from a 10 MHz LTE signal.

## Key Features

- **Parameter Extraction**: The primary function is to detect and decode synchronization signals (PSS/SSS) and the Physical Broadcast Channel (PBCH) to determine parameters like:
  - Physical Cell ID (PCI)
  - Duplex Mode (FDD/TDD)
  - Cyclic Prefix length
  - System Frame Number (SFN)
  - Downlink Bandwidth (`NDLRB`)

- **Dual-Mode Usage**: The project can be used in two ways:
  1.  A command-line script (`scripts/run_analysis.py`) for quick, automated analysis.
  2.  A detailed Jupyter Notebook (`notebooks/LTE_Analiz.ipynb`) for step-by-step visualization and a deeper understanding of the signal processing pipeline.

- **Robust Pipeline**: The analysis pipeline is designed to be robust for short 5 ms IQ captures, implementing 3GPP-compliant algorithms for signal processing and decoding.

- **Educational Focus**: With its extensive visualizations and clear structure, the project serves as an excellent educational tool for learning about the physical layer of LTE.

---

**Next: [Installation](Installation)**
