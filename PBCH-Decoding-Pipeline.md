# PBCH Decoding Pipeline

This page provides a detailed, step-by-step breakdown of the Physical Broadcast Channel (PBCH) decoding process as implemented in `src/pbch.py`.

## Overview

The goal of the PBCH pipeline is to recover the 24-bit Master Information Block (MIB) payload from the received IQ data. The process involves equalization, demodulation, descrambling, and error correction.

### The Decoding Algorithm (`try_decode_mib_from_pbch`)

1.  **RE Extraction**: Extract the 4x72 grid of complex symbols corresponding to the PBCH using `extract_pbch_re`.

2.  **Channel Equalization**: This is a critical step to correct for distortions introduced by the radio channel. Two methods are used:
    *   **CRS-based Equalization**: The primary method, `pbch_equalize_with_crs`, uses the Cell Reference Signals (CRS) embedded in the grid to estimate the channel's frequency response and equalize the PBCH symbols. This is similar to the approach used in the MATLAB LTE Toolbox.
    *   **Decision-Directed Equalization**: A simpler, iterative method, `decision_directed_equalize`, is also available.

3.  **Soft Bit Generation (LLRs)**: Convert the equalized QPSK symbols into Log-Likelihood Ratios (LLRs) using `qpsk_llrs`. LLRs are "soft bits" that represent the probability of a bit being a 0 or a 1, which is crucial for a robust Viterbi decoder.

4.  **Descrambling**: The LLRs are descrambled by multiplying them with a Gold sequence derived from the Physical Cell ID (PCI). This is handled by `descramble_llrs`.

5.  **De-Rate Matching**: The PBCH is encoded with a 1/3 rate convolutional code, and the output is repeated to fill a 480-bit buffer. De-rate matching, handled by `deratematch_pbch_llrs`, correctly accumulates the LLRs from this repeated sequence back into the original 120 coded bits.

6.  **Viterbi Decoding**: The 120 soft-coded bits (LLRs) are fed into a tail-biting Viterbi decoder (`viterbi_decode_rate13_k7_tailbiting`). This algorithm finds the most likely original 40-bit sequence (24 MIB + 16 CRC).

7.  **CRC Check**: The decoded 40 bits are split into a 24-bit payload and a 16-bit CRC. A new CRC is calculated on the payload and compared against the received CRC (which is unmasked based on the number of antenna ports). If the CRCs match, the MIB is considered valid.

8.  **MIB Parsing**: If the CRC passes, the 24-bit payload is parsed by `parse_mib_fields` to extract the final system parameters: Downlink Bandwidth, PHICH Configuration, and System Frame Number.

### Brute-Force Mechanism (`brute_force_mib_from_pbch`)

If the initial MIB decoding attempt fails (e.g., due to an incorrect `NCellID`), the `brute_force_mib_from_pbch` function is called. This function iterates through a list of candidate `NCellID` values (which can be restricted by the detected `NID2`) and runs the `try_decode_mib_from_pbch` function for each candidate until a valid MIB is found. This significantly improves the robustness of the MIB decoding process.

---

**Previous: [Inspiration from MATLAB LTE Toolbox](MATLAB-LTE-Toolbox-Inspiration)** | **Next: [TDD Analysis Heuristics](TDD-Analysis-Heuristics)**