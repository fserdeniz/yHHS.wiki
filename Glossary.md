# Glossary of Terms

This page defines the common acronyms and technical terms used throughout the `yHHS` project and in LTE literature.

---

- **CFO (Carrier Frequency Offset)**
  - The difference between the carrier frequency of the transmitter and the local oscillator frequency of the receiver. It must be estimated and corrected for successful demodulation.

- **CRS (Cell-Specific Reference Signal)**
  - Known signals embedded in the downlink grid that allow the receiver to estimate the channel response and perform equalization.

- **Cyclic Prefix (CP)**
  - A copy of the end of an OFDM symbol that is prepended to the beginning. It helps mitigate inter-symbol interference caused by multipath delay spread. Can be `Normal` or `Extended`.

- **FDD (Frequency Division Duplex)**
  - A duplexing scheme where uplink and downlink transmissions occur on different frequency bands.

- **IQ Data (In-phase and Quadrature)**
  - A common representation of a complex baseband signal. The I and Q components represent the real and imaginary parts of the signal, respectively.

- **LTE (Long-Term Evolution)**
  - A standard for wireless broadband communication for mobile devices and data terminals, based on the GSM/EDGE and UMTS/HSPA technologies.

- **MIB (Master Information Block)**
  - A small package of the most essential cell parameters that is broadcast on the PBCH. It includes bandwidth, PHICH configuration, and the System Frame Number.

- **NCellID (Physical Cell ID)**
  - See **PCI**.

- **NDLRB (Number of Downlink Resource Blocks)**
  - Defines the downlink channel bandwidth. For example, 50 corresponds to a 10 MHz bandwidth.

- **NID1 / NID2**
  - The two components that make up the Physical Cell ID (PCI). `NID1` is derived from the SSS, and `NID2` is derived from the PSS. `PCI = 3 * NID1 + NID2`.

- **PBCH (Physical Broadcast Channel)**
  - A downlink channel that carries the Master Information Block (MIB). It is transmitted in subframe 0 of every radio frame.

- **PCI (Physical Cell ID)**
  - A unique ID for a cell within a local area, ranging from 0 to 503. It is determined from the PSS and SSS.

- **PSS (Primary Synchronization Signal)**
  - A signal that helps the UE synchronize to the cell's slot timing and determine `NID2`.

- **RE (Resource Element)**
  - The smallest unit of the LTE resource grid, consisting of one OFDM subcarrier during one OFDM symbol.

- **SFN (System Frame Number)**
  - A counter from 0 to 1023 that identifies the radio frame. It is broadcast in the MIB.

- **SSS (Secondary Synchronization Signal)**
  - A signal that helps the UE synchronize to the cell's radio frame timing and determine `NID1` and the duplex mode.

- **TDD (Time Division Duplex)**
  - A duplexing scheme where uplink and downlink transmissions occur in the same frequency band but are separated in time.

---

**Previous: [TDD Analysis Heuristics](TDD-Analysis-Heuristics)** | **Next: [Contributing](Contributing)**
