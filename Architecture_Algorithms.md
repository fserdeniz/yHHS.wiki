# Algorithms and Functions

This document provides a detailed description of the core algorithms and functions used in the `yHHS` project for LTE signal analysis. The primary logic is contained within `src/lte_params.py` and `src/pbch.py`.

## Main Analysis Driver (`src/lte_params.py`)

This module contains the high-level analysis pipeline and functions for synchronization and parameter estimation.

### `analyze_lte_iq()`

This is the main entry point and orchestrator of the entire analysis flow.

**Algorithm**:
1.  **Automatic Bandwidth Detection**: If no specific configuration is provided, the function cycles through standard LTE bandwidths (1.4 to 20 MHz) and runs a PSS detection for each. The bandwidth yielding the highest PSS correlation metric is selected.
2.  **Configuration Setup**: An `LTEConfig` object is instantiated with the numerology (`fs`, `nfft`, etc.) corresponding to the detected bandwidth.
3.  **PSS Detection**: `detect_pss_across_slots()` is called to find the Primary Synchronization Signal (PSS). This step yields `NID2`, a coarse carrier frequency offset (CFO), and the precise subframe timing.
4.  **SSS Detection**: Using the timing information from the PSS, `sss_detect_in_symbol()` is called to find the Secondary Synchronization Signal (SSS). This step determines `NID1`, the duplex mode (FDD/TDD), and the radio frame timing.
5.  **PCI Calculation**: The full Physical Cell ID is computed as `PCI = (3 * NID1) + NID2`.
6.  **PBCH Decoding**: The process of decoding the Master Information Block (MIB) from the Physical Broadcast Channel (PBCH) is initiated by calling `try_decode_mib_from_pbch()`.
7.  **Brute-Force Fallback**: If the initial MIB decoding fails, a brute-force search (`brute_force_mib_from_pbch()`) is attempted over likely `NCellID` candidates to find a valid MIB.
8.  **Return Results**: All discovered parameters are collected into a dictionary and returned.

### `load_iq_auto_with_meta()`

Handles the loading of IQ data from `.raw`, `.iq`, or `.mat` files. It automatically handles interleaved float32 data and can extract IQ data from specified variables in MATLAB files.

### `detect_pss_across_slots()`

This function searches for the PSS sequence within the IQ data. It correlates the signal against the three possible PSS sequences (corresponding to `NID2` = 0, 1, or 2) and finds the peak correlation, which gives the PSS location and `NID2`.

### `sss_detect_in_symbol()`

After PSS detection provides timing, this function correlates the SSS symbol with 168 possible SSS sequences to determine `NID1`. The combination of the PSS and SSS locations also reveals the duplex mode (FDD or TDD).

### `estimate_cfo_for_subframe()`

Calculates the carrier frequency offset by analyzing the phase shift of the cyclic prefix in the OFDM symbols. This is crucial for correcting frequency errors before demodulation.

## PBCH Decoding Pipeline (`src/pbch.py`)

This module is dedicated to the complex process of extracting and decoding the MIB from the PBCH.

### `extract_pbch_re()`

This function maps and extracts the 72 resource elements (REs) corresponding to the PBCH from the central 6 resource blocks of the OFDM grid for the first subframe of a radio frame.

### `pbch_equalize_with_crs()`

Performs channel equalization using the Cell-Specific Reference Signals (CRS). It estimates the channel response based on the known CRS symbols and applies this estimation to correct the received PBCH symbols, mitigating the effects of fading and phase noise.

### `qpsk_llrs()`

Converts the equalized QPSK (Quadrature Phase-Shift Keying) symbols into soft-bit Log-Likelihood Ratios (LLRs). LLRs provide a measure of confidence for each bit, which is more effective for the subsequent Viterbi decoder than hard-bit decisions (0 or 1).

### `deratematch_pbch_llrs()`

This function reverses the rate matching process applied to the MIB bits at the transmitter. The PBCH payload is repeated and scrambled, and this function reconstructs the original coded bitstream from the received LLRs.

### `viterbi_decode_rate13_k7_tailbiting()`

A Viterbi decoder specifically designed for the tail-biting convolutional code (rate 1/3, constraint length 7) used for the PBCH. It takes the LLRs from the de-rate matching step and produces the most likely 24-bit MIB payload. Tail-biting means the encoder starts and ends in the same state, which requires a special Viterbi implementation.

### `try_decode_mib_from_pbch()`

This function orchestrates the PBCH decoding for a *single* `NCellID` candidate. It calls the sequence of functions for equalization, LLR calculation, de-rate matching, and Viterbi decoding.

### `brute_force_mib_from_pbch()`

If the initial MIB decoding attempt fails (often due to an incorrect `NCellID` from PSS/SSS), this function provides a robust fallback. It iterates through a list of possible `NCellID` values, running the full PBCH decoding pipeline for each one until a valid MIB with a correct CRC (Cyclic Redundancy Check) is found.

---

**Previous: [Architecture](Architecture)** | **Next: [Theoretical Background](Theoretical-Background)**