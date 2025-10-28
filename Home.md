# Welcome to the yHHS Project Wiki!

`yHHS` is a Python-based tool designed to analyze 10 MHz LTE (Long-Term Evolution) IQ captures. It processes a raw IQ data file to robustly extract key physical layer broadcast parameters, even from short 5 ms captures.

This project is ideal for engineers, students, and enthusiasts who want to understand the inner workings of the LTE physical layer or need a tool for quick analysis of LTE signals.

## What Can It Do?

- **Synchronization**: Automatically detects the Primary and Secondary Synchronization Signals (PSS/SSS) to determine the Physical Cell ID (PCI) and establish frame timing.
- **PBCH Decoding**: Decodes the Physical Broadcast Channel (PBCH) to extract the Master Information Block (MIB).
- **Parameter Reporting**: Reports essential cell parameters like `NCellID` (PCI), `DuplexMode` (FDD/TDD), `CyclicPrefix`, and `NDLRB` (bandwidth).
- **Interactive Analysis**: Includes a comprehensive Jupyter Notebook that visualizes every step of the process, from PSS/SSS correlation to PBCH constellation diagrams.

## Where to Start?

To get started with the project, follow these steps:

1.  **[Installation](Installation)**: Set up your Python environment and install the necessary dependencies.
2.  **[Data Format](Data-Format)**: Understand the required `LTEIQ.raw` input file format.
3.  **[Usage](Usage)**: Run the analysis using either the command-line script or the interactive Jupyter Notebook.

For a deeper understanding of the project's structure and the theory behind it, see the **[Architecture](Architecture)** and **[Theoretical Background](Theoretical-Background)** pages.

If you encounter any unfamiliar acronyms, check the **[Glossary](Glossary)**.

---

**Next: [Installation](Installation)**