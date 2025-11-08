# Glossary of Terms

This page defines the common acronyms and technical terms used throughout the `yHHS` project and in LTE literature.

---

- **CFO (Carrier Frequency Offset)**
  - The difference between the carrier frequency of the transmitter and the local oscillator frequency of the receiver. It must be estimated and corrected for successful demodulation.

- **CRC (Cyclic Redundancy Check)**
  - An error-detecting code used to verify the integrity of a block of data. In LTE, the MIB payload is protected by a 16-bit CRC.

- **CRS (Cell-Specific Reference Signal)**
  - Known signals embedded in the downlink grid that allow the receiver to estimate the channel response and perform equalization.

- **Cyclic Prefix (CP)**
  - A copy of the end of an OFDM symbol that is prepended to the beginning. It helps mitigate inter-symbol interference caused by multipath delay spread. Can be `Normal` or `Extended`.

- **FDD (Frequency Division Duplex)**
  - A duplexing scheme where uplink and downlink transmissions occur on different frequency bands.

- **IQ Data (In-phase and Quadrature)**
  - A common representation of a complex baseband signal. The I and Q components represent the real and imaginary parts of the signal, respectively.

- **LLR (Log-Likelihood Ratio)**
  - A "soft" representation of a received bit, indicating the probability of it being a 0 or a 1. LLRs provide more information to the channel decoder (like the Viterbi algorithm) than "hard" 0/1 decisions, improving decoding performance.

- **LTE (Long-Term Evolution)**
  - A standard for wireless broadband communication for mobile devices and data terminals, based on the GSM/EDGE and UMTS/HSPA technologies.

- **MIB (Master Information Block)**
  - A small package of the most essential cell parameters that is broadcast on the PBCH. It includes bandwidth, PHICH configuration, and the System Frame Number.

- **NCellID (Physical Cell ID)**
  - See **PCI**.

- **NDLRB (Number of Downlink Resource Blocks)**
  - Defines the downlink channel bandwidth. For example, 50 corresponds to a 10 MHz bandwidth.

- **Ng (H-ARQ Indicator Channel Group)**
  - A parameter broadcast in the MIB that configures the amount of resources allocated to the PHICH. It can be `1/6`, `1/2`, `1`, or `2`.

- **NID1 / NID2**
  - The two components that make up the Physical Cell ID (PCI). `NID1` is derived from the SSS, and `NID2` is derived from the PSS. `PCI = 3 * NID1 + NID2`.

- **OFDM (Orthogonal Frequency-Division Multiplexing)**
  - The core modulation scheme for LTE downlink. It divides a high-rate data stream into many lower-rate streams that are transmitted simultaneously on different, closely spaced orthogonal subcarriers.

- **PBCH (Physical Broadcast Channel)**
  - A downlink channel that carries the Master Information Block (MIB). It is transmitted in subframe 0 of every radio frame.

- **PCI (Physical Cell ID)**
  - A unique ID for a cell within a local area, ranging from 0 to 503. It is determined from the PSS and SSS.

- **PHICH (Physical Hybrid-ARQ Indicator Channel)**
  - A downlink channel that carries ACK/NACK feedback for uplink data transmissions. Its configuration (`PHICHDuration` and `Ng`) is broadcast in the MIB.

- **PSS (Primary Synchronization Signal)**
  - A signal that helps the UE synchronize to the cell's slot timing and determine `NID2`.

- **QPSK (Quadrature Phase-Shift Keying)**
  - A digital modulation scheme where the phase of the carrier can take one of four possible values. It is used to modulate the PBCH data.

- **Rate Matching**
  - The process of adapting the size of a block of coded bits to fit a specific number of available transmission resources. The inverse process, **De-rate Matching**, is performed at the receiver to reconstruct the original coded block.

- **RE (Resource Element)**
  - The smallest unit of the LTE resource grid, consisting of one OFDM subcarrier during one OFDM symbol.

- **Resource Grid**
  - The fundamental structure of an LTE downlink frame, represented as a two-dimensional grid of Resource Elements, with time on one axis (OFDM symbols) and frequency on the other (subcarriers).

- **Scrambling**
  - A process where the data bits are XORed with a pseudo-random sequence before modulation. This is done to randomize the transmitted signal, ensuring it has good statistical properties (like avoiding long runs of zeros or ones). The receiver performs **descrambling** with the same sequence to recover the data.

- **SFN (System Frame Number)**
  - A counter from 0 to 1023 that identifies the radio frame. It is broadcast in the MIB.

- **SSS (Secondary Synchronization Signal)**
  - A signal that helps the UE synchronize to the cell's radio frame timing and determine `NID1` and the duplex mode.

- **TDD (Time Division Duplex)**
  - A duplexing scheme where uplink and downlink transmissions occur in the same frequency band but are separated in time.

- **Viterbi Algorithm**
  - A decoding algorithm for convolutional codes (the type of code used to protect the MIB). It finds the most likely sequence of original information bits that could have produced the received (and potentially noisy) coded bits.

---

**Previous: [TDD Analysis Heuristics](TDD-Analysis-Heuristics)** | **Next: [Contributing](Contributing)**