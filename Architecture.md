# Architecture

The `yHHS` project is structured to separate the core signal processing logic from the execution scripts and notebooks. The main components are located in the `src` directory.

## Project Structure

```
/yHHS
├── src/
│   ├── lte_params.py   # PSS/SSS detection, CFO estimation, high-level analysis
│   └── pbch.py         # PBCH extraction, decoding, and MIB parsing
├── scripts/
│   └── run_analysis.py # Command-line entry point
├── notebooks/
│   └── LTE_Analiz.ipynb  # Interactive analysis and visualization
├── LTEIQ.raw           # Input IQ data file (not in git)
└── requirements.txt    # Python dependencies
```

## Core Modules (`src`)

### `src/lte_params.py`

This module contains the initial stages of the physical layer analysis:

-   **Configuration**: Defines the `LTEConfig` dataclass with parameters for a 10 MHz LTE signal (e.g., sampling rate, FFT size).
-   **Synchronization**: Implements functions to generate the Primary Synchronization Signal (PSS) and Secondary Synchronization Signal (SSS) according to 3GPP specifications.
-   **Detection**: Includes logic to detect the PSS to find the cell identity group (`NID2`) and perform a coarse timing and frequency offset (CFO) estimation.
-   **SSS Detection**: Performs a brute-force search over all possible `NID1` values to find the full Physical Cell ID (`NCellID`).
-   **Main Pipeline**: The `analyze_lte_iq` function orchestrates the high-level analysis flow.

### `src/pbch.py`

This module focuses on decoding the Physical Broadcast Channel (PBCH) to extract the Master Information Block (MIB).

-   **Resource Element (RE) Extraction**: Locates and extracts the REs corresponding to the PBCH from the OFDM grid.
-   **Channel Equalization**: Includes placeholder logic for channel equalization. A full implementation requires Cell-Specific Reference Signal (CRS) based estimation, which is noted as a work-in-progress.
-   **Demodulation & Decoding**: Implements the QPSK demodulator, descrambler, de-rate matching, and a Viterbi decoder for the convolutional code used on the PBCH.
-   **MIB Parsing**: Once the PBCH payload is successfully decoded and the CRC check passes, this logic parses the 24-bit MIB payload to extract fields like downlink bandwidth, PHICH configuration, and the System Frame Number (SFN).
-   **Brute-Force Search**: Contains a fallback mechanism to search for the `NCellID` if the initial MIB decode fails, increasing robustness on noisy or short captures.
