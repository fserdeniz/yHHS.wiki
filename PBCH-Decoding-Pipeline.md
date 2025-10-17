# PBCH Decoding Pipeline

This page provides a detailed, step-by-step breakdown of the Physical Broadcast Channel (PBCH) decoding process as implemented in `src/pbch.py`. This is an advanced topic that follows the initial synchronization steps.

## Overview

The goal of the PBCH pipeline is to recover the 24-bit Master Information Block (MIB) payload from the received IQ data. The process involves equalization, demodulation, descrambling, and error correction.

### The Decoding Algorithm

1.  **RE Extraction & Equalization**: Extract the 4x72 grid of complex symbols corresponding to the PBCH. Perform a simple equalization by correcting for the common phase and normalizing the amplitude.
2.  **Soft Bit Generation (LLRs)**: Convert the equalized QPSK symbols into Log-Likelihood Ratios (LLRs). LLRs are "soft bits" that represent the probability of a bit being a 0 or a 1. This is done by the `qpsk_llrs` function.
3.  **Descrambling**: The LLRs are descrambled by multiplying them with a sequence derived from the Physical Cell ID (PCI). This reverses the scrambling process applied by the transmitter. The function `descramble_llrs` handles this.
4.  **De-Rate Matching**: The PBCH is encoded with a 1/3 rate convolutional code, but the output is repeated to fill a 480-bit buffer for transmission in a 10ms frame. De-rate matching is the process of correctly accumulating the LLRs from this repeated sequence back into the original 120 coded bits. This crucial step is handled by `deratematch_pbch_llrs`.
    ```python
    def deratematch_pbch_llrs(llrs480: np.ndarray, i_mod4: int) -> Optional[np.ndarray]:
        """Invert PBCH rate matching (TS 36.212 5.1.4.2) to recover 120 soft bits."""
        if llrs480.size < 480:
            return None
        mapping = _pbch_rate_match_map(i_mod4) # Gets the standard sub-block interleaving and circular buffer mapping
        acc = np.zeros((3, 40), dtype=float)
        for llr, (stream, bit_idx) in zip(llrs480[:480], mapping):
            acc[stream, bit_idx] += float(llr) # Accumulate LLRs for each coded bit
        
        out = np.empty(120, dtype=float)
        idx = 0
        for bit_idx in range(40):
            for stream in range(3):
                out[idx] = acc[stream, bit_idx]
                idx += 1
        return out
    ```
5.  **Viterbi Decoding**: The 120 soft-coded bits (LLRs) are fed into a Viterbi decoder. This algorithm finds the most likely original 40-bit sequence (24 MIB + 16 CRC) that could have produced the received coded bits. The project uses a tail-biting implementation, which is suitable for unterminated block codes like the PBCH.
    ```python
    def viterbi_decode_rate13_k7_tailbiting(llrs: np.ndarray) -> np.ndarray:
        """Tail-biting Viterbi decoding for rate-1/3, K=7 convolutional code."""
        # ... complex trellis-based path metric calculation ...
        # Find the starting state that results in the same ending state with the lowest path metric
        final_metrics = pm[np.arange(n_states), np.arange(n_states)]
        best_start = int(np.argmin(final_metrics))
        
        # Traceback from the best path to recover the information bits
        bits = np.zeros(n_sym, dtype=np.uint8)
        state = best_start
        for t in range(n_sym - 1, -1, -1):
            b = prev_input[t, best_start, state]
            bits[t] = b
            state = prev_state[t, best_start, state]
        return bits
    ```
6.  **CRC Check**: The decoded 40 bits are split into a 24-bit payload and a 16-bit CRC. A new CRC is calculated on the 24-bit payload and compared against the received CRC. The received CRC must first be unmasked, as the transmitter XORs it with a mask related to the number of antennas.
    ```python
    def crc16_ccitt_bits(bits: np.ndarray, init: int = 0xFFFF) -> int:
        """Calculate CRC-16-CCITT.
        poly = 0x1021
        crc = init
        for b in bits.astype(int):
            crc ^= (b & 1) << 15
            for _ in range(8):
                if crc & 0x8000:
                    crc = ((crc << 1) & 0xFFFF) ^ poly
                else:
                    crc = (crc << 1) & 0xFFFF
        return crc & 0xFFFF

    # In the main logic:
    # ...
    payload = decoded[:24]
    crc_bits = decoded[24:40]
    calculated_crc = crc16_ccitt_bits(payload)
    received_crc = bits_to_uint(crc_bits)
    
    # Check against antenna port masks
    if (received_crc ^ antenna_mask) == calculated_crc:
        # CRC PASS!
    ```
7.  **MIB Parsing**: If the CRC passes, the 24-bit payload is parsed by `parse_mib_fields` to extract the final system parameters: Downlink Bandwidth, PHICH Configuration, and System Frame Number.

---

**Previous: [Theoretical Background](Theoretical-Background)** | **Next: [TDD Analysis Heuristics](TDD-Analysis-Heuristics)**