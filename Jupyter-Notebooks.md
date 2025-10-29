# Jupyter Notebooks

This project includes several Jupyter Notebooks for detailed analysis and exploration of the LTE signal data. Each notebook focuses on a specific aspect of the signal processing chain.

## 1. `LTE_Analiz.ipynb`

This is the main analysis notebook, providing a comprehensive, end-to-end walkthrough of the LTE signal processing pipeline.

**Purpose**:
- To visualize the entire signal processing chain, from raw IQ data to decoded broadcast parameters.
- To serve as an educational tool for understanding the steps involved in LTE cell search and MIB decoding.

**Key Features**:
- **Signal Visualization**: Time-domain waveform, spectrum, and spectrogram plots.
- **Synchronization**: PSS and SSS correlation plots to confirm cell identity (PCI).
- **Channel & Equalization**: Approximate channel frequency response and constellation diagrams (raw vs. equalized).
- **PBCH/MIB Decoding**: Visualization of the PBCH resource grid, EVM, and bit-error distribution.

## 2. `PBCH_Insight.ipynb`

This notebook provides a deeper look into the Physical Broadcast Channel (PBCH) and the Master Information Block (MIB) it carries.

**Purpose**:
- To isolate and analyze the PBCH resource elements (REs).
- To evaluate the quality of the PBCH signal and attempt to decode the MIB.

**Key Features**:
- **Constellation Analysis**: Displays raw and equalized QPSK constellation diagrams for the PBCH, along with EVM metrics.
- **MIB Decoding**: Attempts to decode the MIB, showing the decoded payload and derived parameters like `NDLRB` and `NFrame`.
- **Reliability Metrics**: Shows LLR (Log-Likelihood Ratio) distributions and per-symbol energy to gauge decoding readiness.

## 3. `PSS_SSS_Exploration.ipynb`

This notebook focuses on the Primary and Secondary Synchronization Signals (PSS/SSS), which are crucial for cell search and synchronization.

**Purpose**:
- To verify the detection of the Physical Cell ID (PCI).
- To visualize the matched-filter and correlation metrics used in synchronization.

**Key Features**:
- **Matched-Filter Visualization**: Plots the matched-filter output, showing a clear peak at the detected PSS timing.
- **Correlation Plots**: Displays correlation scores for all PSS (`NID2`) and SSS (`NID1`) hypotheses, confirming the correct cell identity group.
- **CFO Estimation**: Shows the per-symbol Carrier Frequency Offset (CFO) estimate, which is critical for correct demodulation.

---

**Next: [Architecture](Architecture)**
