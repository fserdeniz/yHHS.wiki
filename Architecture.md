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

## Main Analysis Flow (`analyze_lte_iq`)

The high-level logic is orchestrated by the `analyze_lte_iq` function in `src/lte_params.py`. The algorithm is as follows:

1.  **Detect PSS**: Search across all slots in the IQ data to find the Primary Synchronization Signal.
    -   **Output**: `NID2`, a coarse Carrier Frequency Offset (CFO), and the slot timing.
    -   If PSS is not found, the analysis stops.
2.  **Detect SSS**: Using the timing information from the PSS, locate the SSS symbol.
    -   Perform a brute-force correlation against all 168 possible SSS sequences.
    -   **Output**: `NID1`, the radio frame timing, and the duplex mode (FDD/TDD).
3.  **Calculate PCI**: Compute the full Physical Cell ID using the formula:
    -   `PCI = (3 * NID1) + NID2`
4.  **Attempt PBCH/MIB Decode**: With the PCI and timing now known, the process attempts to decode the Master Information Block.
    -   Extract the PBCH resource elements from the grid.
    -   Perform basic equalization (phase/amplitude correction).
    -   Attempt to decode the MIB using the determined `NCellID`.
    -   If this fails, fall back to a **brute-force search** over a range of possible `NCellID` values to find a valid MIB.
5.  **Return Results**: Collate all found parameters (PCI, Duplex Mode, MIB fields, etc.) into a dictionary and return it.

## Core Modules (`src`)

### `src/lte_params.py`

This module contains the initial stages of the physical layer analysis. It is responsible for synchronization and top-level control.

-   **Key Functions**:
    -   `analyze_lte_iq()`: The main orchestrator of the analysis pipeline.
    -   `detect_pss_across_slots()`: Finds the PSS and provides coarse sync.
    -   `sss_detect_in_symbol()`: Finds the SSS and provides fine-grained sync.
    -   `generate_pss_fd()`, `generate_sss_fd()`: Functions that create the reference synchronization signals. **Note**: The SSS generation now strictly follows the 3GPP TS 36.211 § 6.11.2 specification for higher accuracy.
-   **Further Reading**: The signal structures and algorithms are described in more detail in the [Theoretical Background](Theoretical-Background.md).

### `src/pbch.py`

This module focuses on decoding the Physical Broadcast Channel (PBCH) to extract the Master Information Block (MIB).

-   **Current Status**: The module implements the 3GPP-specified Gold descrambler, sub-block interleaver, and Viterbi decoder. However, it is still **pending the implementation of CRS-based channel equalisation**. This step is critical for reliable MIB decoding on real-world captures, so MIB-derived fields are not yet guaranteed.
-   **Key Functions**:
    -   `extract_pbch_re()`: Locates and extracts the REs corresponding to the PBCH from the OFDM grid.
    -   `try_decode_mib_from_pbch()`: Attempts to decode the MIB for a given `NCellID` by performing descrambling, de-rate matching, and Viterbi decoding.
    -   `brute_force_mib_from_pbch()`: Iterates through multiple `NCellID` candidates to find a valid MIB if the initial attempt fails.
    -   `viterbi_decode_rate13_k7_tailbiting()`: A software implementation of the Viterbi algorithm for decoding the convolutionally encoded PBCH payload.
-   **Further Reading**: The PBCH processing chain is explained in the [PBCH Decoding Pipeline](PBCH-Decoding-Pipeline.md).

---

**Previous: [Data Format](Data-Format)** | **Next: [Theoretical Background](Theoretical-Background)**
