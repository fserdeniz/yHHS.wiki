# Architecture

The `yHHS` project is structured to separate the core signal processing logic from the execution scripts and notebooks. The main components are located in the `src` directory.

## Project Structure

```
/yHHS
├── src/
│   ├── __init__.py
│   ├── lte_params.py   # PSS/SSS detection, CFO estimation, high-level analysis driver
│   └── pbch.py         # PBCH extraction, equalization, decoding, and MIB parsing
├── scripts/
│   ├── run_analysis.py # Command-line entry point
│   └── mat_to_raw.py   # Converts .mat files to .raw
├── notebooks/
│   └── presentation.ipynb # Interactive analysis and visualization
├── docs/
│   ├── code.md         # Detailed code architecture
│   └── paper.md        # Scientific summary
├── yHHS.wiki/          # Wiki documentation
├── LTEIQ.raw           # Example input IQ data file (not in git)
└── requirements.txt    # Python dependencies
```

## Main Analysis Flow (`analyze_lte_iq`)

The high-level logic is orchestrated by the `analyze_lte_iq` function in `src/lte_params.py`. The algorithm is as follows:

1.  **Auto-Bandwidth Detection**: If no configuration is provided, the function automatically selects the LTE bandwidth (1.4/3/5/10/15/20 MHz) by finding the best PSS metric across different numerologies. An `fs_hint` from a `.mat` file can bias this selection.
2.  **Configuration (`LTEConfig`)**: An `LTEConfig` object is created to hold the numerology for the selected bandwidth (e.g., `fs`, `nfft`, `ndlrb`).
3.  **Detect PSS**: Search across all slots in the IQ data to find the Primary Synchronization Signal.
    -   **Output**: `NID2`, a coarse Carrier Frequency Offset (CFO), and the slot timing.
4.  **Detect SSS**: Using the timing from PSS, locate the SSS symbol and brute-force correlate against all 168 possible SSS sequences.
    -   **Output**: `NID1`, radio frame timing, and duplex mode (FDD/TDD).
5.  **Calculate PCI**: Compute the full Physical Cell ID: `PCI = (3 * NID1) + NID2`.
6.  **PBCH/MIB Decode**: With the PCI and timing known, decode the Master Information Block.
    -   Extract the PBCH resource elements from the grid.
    -   Perform channel equalization (either simple phase-only or more advanced CRS-based).
    -   Attempt to decode the MIB using the determined `NCellID`.
    -   If this fails, fall back to a **brute-force search** over `NCellID` candidates to find a valid MIB.
7.  **Return Results**: Collate all found parameters into a dictionary and return it.

## Core Modules (`src`)

### `src/lte_params.py`

This module contains the initial stages of the physical layer analysis and the high-level driver.

-   **Key Functions**:
    -   `analyze_lte_iq()`: The main orchestrator of the analysis pipeline.
    -   `load_iq_auto_with_meta()`: Loads IQ data from `.raw`, `.iq`, or `.mat` files.
    -   `detect_pss_across_slots()`, `sss_detect_in_symbol()`: Find PSS/SSS for synchronization.
    -   `estimate_cfo_for_subframe()`: Estimates the Carrier Frequency Offset.
    -   `pretty_print_results()`: Formats the analysis results for display.

### `src/pbch.py`

This module focuses on the complex process of decoding the PBCH to extract the MIB.

-   **Key Functions**:
    -   `extract_pbch_re()`: Extracts the PBCH resource elements from the OFDM grid.
    -   `pbch_equalize_with_crs()`: Performs channel equalization using the Cell Reference Signals (CRS), similar to the MATLAB LTE Toolbox.
    -   `qpsk_llrs()`: Computes soft-bit Log-Likelihood Ratios (LLRs) from the QPSK symbols.
    -   `deratematch_pbch_llrs()`: Inverts the PBCH rate matching.
    -   `viterbi_decode_rate13_k7_tailbiting()`: A tail-biting Viterbi decoder for the convolutionally encoded PBCH payload.
    -   `try_decode_mib_from_pbch()`: Attempts to decode the MIB for a given `NCellID`.
    -   `brute_force_mib_from_pbch()`: Iterates through multiple `NCellID` candidates to find a valid MIB if the initial attempt fails.

## High-Level Driver, CLI, and Notebook

-   **High-Level Driver**: The `analyze_lte_iq` function in `src/lte_params.py` is the main entry point for the analysis. It takes the IQ data and an optional configuration and returns a dictionary of results.
-   **CLI**: The `scripts/run_analysis.py` script provides a command-line interface to the `analyze_lte_iq` function, with options to specify the input file, MATLAB variable key, and control the brute-force search.
-   **Notebook**: The `notebooks/presentation.ipynb` notebook provides a rich, interactive environment for running the analysis and visualizing the results with detailed plots and explanations.

---

**Previous: [Jupyter Notebooks](Jupyter-Notebooks)** | **Next: [Algorithms and Functions](Architecture_Algorithms)**
