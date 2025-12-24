# Theoretical Background

This page covers the fundamental LTE concepts relevant to the `yHHS` project. The process of a mobile device (UE) connecting to an LTE network begins with cell search and synchronization, followed by reading broadcast system information. This project simulates these initial steps.

## 1. Cell Search and Synchronization Algorithm

Before a UE can communicate, it must synchronize with the network. The general algorithm is as follows:

1.  **Acquire Signal**: Capture a segment of the radio spectrum as IQ data.
2.  **PSS Detection**: Correlate the received signal against the three possible PSS sequences. The highest correlation peak reveals:
    *   The Physical Layer Identity, `NID2` (0, 1, or 2).
    *   Coarse timing of the radio frame (to locate the start of a half-frame).
    *   A coarse Carrier Frequency Offset (CFO) estimation.
3.  **SSS Detection**: Using the timing from the PSS, locate the OFDM symbol containing the SSS. Correlate against 168 possible SSS sequences to find:
    *   The Physical Layer Cell Identity Group, `NID1` (0 to 167).
    *   The precise start of the 10 ms radio frame.
4.  **PCI Calculation**: Combine `NID1` and `NID2` to get the full Physical Cell ID (PCI).

---

### Primary Synchronization Signal (PSS)

-   **Purpose**: Provides initial, coarse synchronization.
-   **Structure**: A Zadoff-Chu (ZC) sequence of length 63.
-   **Code Implementation**: The `generate_pss_fd` function in `src/lte_params.py` creates the PSS in the frequency domain.
-   **Visual Detection**: In the `presentation.ipynb` notebook, the PSS correlation metrics help to confirm the detected `NID2`.

### Secondary Synchronization Signal (SSS)

-   **Purpose**: Provides fine-grained timing and the second part of the PCI.
-   **Structure**: It is constructed from two interleaved M-sequences. The exact sequence depends on `NID1`, `NID2`, and whether it's in subframe 0 or 5.
-   **Code Implementation**: The `generate_sss_fd` function in `src/lte_params.py` implements the complex generation logic based on 3GPP TS 36.211.
-   **Visual Detection**: The SSS correlation plots in the notebook show a clear spike at the index corresponding to the correct `NID1`.

### Physical Cell ID (PCI)

The PCI (0-503) uniquely identifies a cell. It's calculated with a simple formula:

**`PCI = (3 * NID1) + NID2`**

---

## 2. System Information Broadcast (PBCH & MIB)

After synchronization, the UE reads the Master Information Block (MIB) to learn the cell's basic configuration. The MIB is carried on the Physical Broadcast Channel (PBCH).

### PBCH Processing Algorithm

The PBCH payload goes through several steps before transmission, including CRC attachment, convolutional coding, rate matching, scrambling, and QPSK modulation. The `yHHS` project implements the reverse of this process to decode the MIB.

### PBCH Resource Grid Mapping

The PBCH is always located in the center 6 Resource Blocks of **subframe 0**. It occupies the first 4 OFDM symbols of the **second slot** (slot 1).

---

## 3. Channel Estimation and Reference Signals

To demodulate the PBCH correctly, the UE must compensate for distortions caused by the radio channel. This is done using Cell-Specific Reference Signals (CRS).

### Channel Estimation Algorithm

1.  **Identify CRS Locations**: The positions of the CRS in the time-frequency grid are determined by the PCI.
2.  **Extract CRS**: Extract the received complex symbols at the known CRS locations.
3.  **Estimate Channel**: Estimate the channel response `H` by dividing the received CRS symbols by the known, originally transmitted CRS symbols.
4.  **Interpolate**: Interpolate the channel estimate `H` from the CRS locations to all other data resource elements.
5.  **Equalize Data**: Correct the received PBCH data symbols by dividing them by the interpolated channel estimate.

### Importance in `yHHS`

The `yHHS` project implements CRS-based equalization in the `pbch_equalize_with_crs` function in `src/pbch.py`. This is a key step for reliable MIB decoding.

-   **Code Implementation**: The `crs_data_mask_for_pbch` function shows how the locations of CRS that collide with the PBCH are calculated.
    ```python
    def crs_data_mask_for_pbch(ncellid: int, cellrefp: int = 1) -> np.ndarray:
        """Return boolean mask of shape (4,72) for PBCH REs, masking CRS REs."""
        v_shift = int(ncellid) % 6
        mask = np.ones((4, 72), dtype=bool)
        idxs = np.arange(72)
        crs_port0 = (idxs % 6) == v_shift
        crs_port1 = (idxs % 6) == ((v_shift + 3) % 6)
        
        # Ports 0/1 are in the first PBCH symbol (l=0)
        mask[0, crs_port0] = False
        if cellrefp >= 2:
            mask[0, crs_port1] = False
            
        # Ports 2/3 are in the second PBCH symbol (l=1)
        if cellrefp >= 4:
            mask[1, crs_port0] = False
            mask[1, crs_port1] = False
            
        return mask
    ```
-   **Visual Representation**: The "PBCH Channel Estimation (CRS)" plot in the `presentation.ipynb` notebook shows the result of this process.

---

**Previous: [Algorithms and Functions](Architecture_Algorithms)** | **Next: [Inspiration from MATLAB LTE Toolbox](MATLAB-LTE-Toolbox-Inspiration)**
