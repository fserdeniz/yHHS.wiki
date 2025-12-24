# Welcome to the yHHS Project Wiki!

`yHHS` is a Python-based tool designed to analyze LTE (Long-Term Evolution) IQ captures. It processes raw IQ data files (`.raw`, `.iq`, `.mat`) to robustly extract key physical layer broadcast parameters, even from short captures.

This project is ideal for engineers, students, and enthusiasts who want to understand the inner workings of the LTE physical layer or need a tool for quick analysis of LTE signals. The tools are localized in **Turkish**.

## What Can It Do?

- **Automatic Bandwidth Detection**: Automatically determines the LTE signal bandwidth (1.4/3/5/10/15/20 MHz) by analyzing PSS metrics.
- **Synchronization**: Automatically detects the Primary and Secondary Synchronization Signals (PSS/SSS) to determine the Physical Cell ID (PCI) and establish frame timing.
- **PBCH Decoding**: Decodes the Physical Broadcast Channel (PBCH) to extract the Master Information Block (MIB), with a brute-force option for improved robustness.
- **Parameter Reporting**: Reports essential cell parameters like `NCellID` (PCI), `DuplexMode` (FDD/TDD), `CyclicPrefix`, `NDLRB` (bandwidth), and more.
- **TDD Heuristics**: Provides energy-based estimates for TDD special subframe and UL/DL configuration.
- **Interactive Analysis**: Includes a comprehensive Jupyter Notebook (`presentation.ipynb`) that visualizes every step of the process, from PSS/SSS correlation to PBCH constellation diagrams and channel estimation plots.

## Where to Start?

To get started with the project, follow these steps:

1.  **[Installation](Installation)**: Set up your Python environment and install the necessary dependencies.
2.  **[Data Format](Data-Format)**: Understand the supported input file formats (`.raw`, `.iq`, `.mat`).
3.  **[Usage](Usage)**: Run the analysis using either the command-line script or the interactive Jupyter Notebook.

For a deeper understanding of the project's structure and the theory behind it, see the **[Architecture](Architecture)** and **[Theoretical Background](Theoretical-Background)** pages.

If you encounter any unfamiliar acronyms, check the **[Glossary](Glossary)**.

---

**Next: [Installation](Installation)**