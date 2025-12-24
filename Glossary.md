# Glossary of Terms

This page provides detailed definitions for the common acronyms and technical terms used throughout the `yHHS` project and in LTE signal processing.

---

- **CFO (Carrier Frequency Offset)**
  - **Definition**: The mismatch between the transmitter's carrier frequency and the receiver's local oscillator frequency. This offset causes a progressive rotation of the received constellation points.
  - **In `yHHS`**: CFO is estimated in two stages. A coarse estimate is derived from the PSS correlation (`detect_pss_across_slots`), and a fine estimate is calculated by analyzing the phase drift of the cyclic prefix (`estimate_cfo_for_subframe`). This correction is critical for accurate demodulation.

- **CP (Cyclic Prefix)**
  - **Definition**: A copy of the end portion of an OFDM symbol that is prepended to its beginning. Its primary role is to eliminate inter-symbol interference (ISI) caused by multipath channel delays. As long as the delay spread of the channel is shorter than the CP, orthogonality between subcarriers is maintained.
  - **Types**: LTE defines a `Normal` CP and an `Extended` CP (used for very large cells or high delay-spread environments). The MIB indicates which one is in use.

- **CRC (Cyclic Redundancy Check)**
  - **Definition**: An error-detecting code used to confirm the integrity of a data block. The transmitter computes a short checksum based on the data, and the receiver performs the same calculation. If the checksums match, the data is considered error-free.
  - **In `yHHS`**: The 24-bit MIB payload is protected by a 16-bit CRC. The `brute_force_mib_from_pbch` function relies on a successful CRC check to validate a successful MIB decode.

- **CRS (Cell-Specific Reference Signal)**
  - **Definition**: Known pilot signals that are embedded at specific locations within the downlink resource grid. Since the receiver knows the exact values of these signals, it can measure how they were distorted by the channel.
  - **In `yHHS`**: The `pbch_equalize_with_crs` function uses the CRS to perform channel estimation. It calculates the channel's effect (both phase and amplitude) and then applies an inverse correction to the received PBCH symbols.

- **Equalization**
  - **Definition**: The process of reversing the distortion introduced by the radio channel. It corrects for amplitude and phase variations across the signal's bandwidth, effectively "cleaning up" the received signal before demodulation. `yHHS` uses the CRS for this purpose.

- **FDD (Frequency Division Duplex)**
  - **Definition**: A duplexing scheme where uplink (device to tower) and downlink (tower to device) transmissions occur simultaneously but on separate frequency bands.
  - **In `yHHS`**: The duplex mode is determined by the relative positions of the PSS and SSS signals. In FDD, they are in the same subframe; in TDD, they are in different subframes.

- **IQ Data (In-phase and Quadrature)**
  - **Definition**: A standard method of representing a modulated radio signal as a complex number. The 'I' component represents the real part (in-phase with the carrier), and the 'Q' component represents the imaginary part (90 degrees out of phase). This allows any form of amplitude or phase modulation to be captured as a pair of baseband signals.

- **LLR (Log-Likelihood Ratio)**
  - **Definition**: A "soft" measure of a received bit. Instead of making a "hard" decision that a bit is a 0 or a 1, an LLR represents the logarithm of the probability ratio of it being one versus the other. A large positive LLR means "high confidence it's a 0," a large negative LLR means "high confidence it's a 1," and an LLR near zero means "uncertain."
  - **In `yHHS`**: `qpsk_llrs` calculates LLRs from the equalized symbols. Using these soft values significantly improves the performance of the Viterbi decoder compared to using hard decisions.

- **LTE (Long-Term Evolution)**
  - **Definition**: A global standard for 4G wireless communication, offering high-speed data for mobile devices. It is the successor to UMTS/HSPA technologies.

- **MIB (Master Information Block)**
  - **Definition**: The most essential package of system parameters broadcast by a cell. It is required by a device to be able to access the cell.
  - **Contents**:
    - `NDLRB`: Downlink bandwidth.
    - `PHICHDuration` and `Ng`: Configuration for the PHICH.
    - `SFN`: The 8 most significant bits of the System Frame Number.
  - **In `yHHS`**: The MIB is decoded from the PBCH. The decoded parameters are the primary output of the analysis.

- **NCellID (Physical Cell ID)**
  - See **PCI**.

- **NDLRB (Number of Downlink Resource Blocks)**
  - **Definition**: A parameter that specifies the channel bandwidth. One resource block is 180 kHz wide.
  - **Mapping**:
    - `6`: 1.4 MHz
    - `15`: 3 MHz
    - `25`: 5 MHz
    - `50`: 10 MHz
    - `75`: 15 MHz
    - `100`: 20 MHz

- **NID1 / NID2**
  - **Definition**: The two components that form the Physical Cell ID (PCI). `NID2` (0-2) is determined by which of the three PSS sequences is found. `NID1` (0-167) is determined by which of the 168 SSS sequences is found. The final PCI is calculated as `PCI = 3 * NID1 + NID2`.

- **Numerology**
  - **Definition**: A set of key parameters defining the structure of the OFDM signal. This includes the FFT size (`NFFT`), sampling rate (`fs`), subcarrier spacing, and cyclic prefix length. Each LTE bandwidth (`NDLRB`) has a specific, standard numerology associated with it.

- **OFDM (Orthogonal Frequency-Division Multiplexing)**
  - **Definition**: The modulation technique used in the LTE downlink. It splits a high-rate data stream into thousands of slower, parallel streams, each transmitted on a closely spaced, orthogonal subcarrier. This makes the signal highly resilient to multipath fading.

- **PBCH (Physical Broadcast Channel)**
  - **Definition**: The specific transport channel that carries the MIB.
  - **Location**: It is always located in the central 72 subcarriers (6 resource blocks) of the frequency band, within the second slot (subframe 0) of every radio frame (every 10 ms). This fixed location allows a device to find it without prior knowledge of the system bandwidth.

- **PCI (Physical Cell ID)**
  - **Definition**: A unique identifier for a cell, ranging from 0 to 503. It is not globally unique but is unique within a given geographical area to prevent interference between neighboring cells. It is determined from the PSS and SSS.

- **PHICH (Physical Hybrid-ARQ Indicator Channel)**
  - **Definition**: A downlink control channel used to send ACK/NACK (acknowledgement/negative acknowledgement) feedback for data sent on the uplink. Its configuration is broadcast in the MIB.

- **PSS (Primary Synchronization Signal)**
  - **Definition**: A signal used by the UE for initial time and frequency synchronization. It allows the device to align with the 10 ms radio frame timing and determines `NID2`. It is based on a Zadoff-Chu sequence.

- **QPSK (Quadrature Phase-Shift Keying)**
  - **Definition**: A digital modulation scheme where data is encoded in the phase of the carrier signal. The phase can take one of four possible values (e.g., 45, 135, 225, 315 degrees), with each phase value representing two bits of data (00, 01, 10, or 11). It is used for the PBCH.

- **Rate Matching**
  - **Definition**: The process of adjusting the size of a coded data block to match the available transmission resources. For the PBCH, the convolutionally coded MIB bits are repeated and interleaved to create a 1920-bit sequence, which is then mapped to the available PBCH resource elements. **De-rate Matching** is the inverse process performed by the receiver.

- **RE (Resource Element)**
  - **Definition**: The smallest unit of the LTE resource grid, spanning one OFDM subcarrier in frequency and one OFDM symbol in time.

- **Resource Grid**
  - **Definition**: The conceptual 2D grid that represents an LTE frame. The vertical axis is frequency (subcarriers), and the horizontal axis is time (OFDM symbols). All data and control channels are mapped to specific resource elements within this grid.

- **Scrambling**
  - **Definition**: A process where the transmitted bits are XORed with a cell-specific pseudo-random sequence. This ensures the signal has good statistical properties (e.g., avoiding long runs of identical bits) and reduces interference between cells. The scrambling sequence for the PBCH is initialized based on the PCI.

- **SFN (System Frame Number)**
  - **Definition**: A counter (0-1023) that identifies each 10 ms radio frame. The 8 most significant bits are included in the MIB, allowing a device to achieve full frame synchronization.

- **SSS (Secondary Synchronization Signal)**
  - **Definition**: A signal used by the UE to achieve full frame synchronization and determine `NID1`. It consists of two interleaved binary sequences that are scrambled based on `NID2`.

- **Subcarrier**
  - **Definition**: One of the many individual, closely-spaced carrier frequencies that make up an OFDM signal. In LTE, subcarriers are spaced 15 kHz apart.

- **TDD (Time Division Duplex)**
  - **Definition**: A duplexing scheme where uplink and downlink transmissions are separated in time, occurring in different subframes within the same frequency band.
  - **In `yHHS`**: Detected based on the PSS/SSS timing. In TDD, the SSS appears in a different subframe from the PSS.

- **Viterbi Algorithm**
  - **Definition**: A dynamic programming algorithm for finding the most likely sequence of hidden states—the path—that results in a sequence of observed events.
  - **In `yHHS`**: It is used to decode the convolutionally encoded MIB. The `yHHS` implementation is specifically for a "tail-biting" code, where the encoder's start and end states are the same, requiring a more complex decoding process than a standard zero-terminated code.

---

**Previous: [TDD Analysis Heuristics](TDD-Analysis-Heuristics)** | **Next: [Contributing](Contributing)**